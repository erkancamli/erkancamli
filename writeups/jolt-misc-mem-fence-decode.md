# One opcode nobody checked: MISC-MEM decoding in Jolt's tracer and program image

*a16z/jolt [#1902](https://github.com/a16z/jolt/pull/1902), merged September 2026.*

The short version: RISC-V's MISC-MEM opcode carries several instructions, told apart by the `funct3` field, and Jolt supports exactly one of them, `FENCE`. Both of Jolt's decoders mapped the whole opcode to `FENCE` without looking at `funct3`. In the tracer that meant a public `Result`-returning `decode` panicked in debug builds on `fence.i` and on reserved encodings, and silently treated them as a no-op `FENCE` in release builds. In the program image decoder it meant reserved words were admitted into the committed image as no-op rows. Every other opcode in both decoders already rejected out-of-profile encodings with a typed error; this was the one arm that did not.

## Background: one opcode, several instructions

RISC-V packs related instructions under one 7-bit opcode and separates them with the 3-bit `funct3` field. For MISC-MEM (`0b0001111`):

| `funct3` | Instruction | In Jolt's `RV64IMAC` profile? |
|---|---|---|
| `000` | `FENCE` (including `fence.tso` and `pause`) | yes |
| `001` | `FENCE.I` (Zifencei) | no |
| `010` | `cbo.*` (Zicbom / Zicboz) | no |
| `011` to `111` | reserved | no |

Jolt decodes guest code in two places. `jolt-program`'s image decoder turns an ELF's `.text` into the program image that prover and verifier both commit to. The `tracer` decodes each fetched word again while it executes the guest and records the trace. Both are `match` statements over the opcode, and both were careful almost everywhere: `decode_op_imm`, `decode_amo`, `decode_system`, the branch, load and store tables, even the floating point opcodes that the compressed-instruction expander can emit, all returned a typed error for anything outside the profile. The tracer's CSR code even states the contract in a comment: decode must reject unsupported encodings with an error rather than panic.

## Where the check was missing

The MISC-MEM arm in the tracer was a single line:

```rust
0b0001111 => {
    // FENCE: I-type; the immediate encodes "pred" and "succ" flags.
    Ok(FENCE::new(instr, address, true, compressed).into())
}
```

It handed every MISC-MEM word to `FENCE::new` with validation on. But `FENCE` is declared through a macro with `MASK = 0x0000707f` and `MATCH = 0x0000000f`, which includes the `funct3` bits and requires them to be zero. The validation is a `debug_assert_eq!`. So the same input took two different paths depending on the build:

- **Debug build:** `fence.i` (`0x0000100f`) or any reserved `funct3` fails the mask check, the assertion fires, and `Instruction::decode`, whose signature promises a `Result`, panics instead of returning `Err`.
- **Release build:** the assertion is compiled out and the word quietly becomes a plain `FENCE`, a no-op.

The image decoder had the matching gap, without the assertion:

```rust
0b0001111 => SourceInstructionKind::FENCE,
```

so `decode_text_section` admitted reserved MISC-MEM words into the committed image as no-op `FENCE` rows.

This is reachable without anything exotic. The tracer's `Cpu::decode_and_cache` calls `Instruction::decode` on every fetch, and `fence.i` turns up in real code: a hand-written `asm!("fence.i")`, an instruction cache sync helper, or a `__builtin___clear_cache` lowering. A guest containing one aborted inside `FENCE::new` instead of surfacing a decode error.

## Showing it, not arguing it

Two tests, one per decoder. In the tracer, every non-zero `funct3` must come back as an error, not a panic, and the real `fence` must still decode:

```rust
#[test]
fn decode_rejects_misc_mem_funct3_other_than_fence() {
    for funct3 in 1..8 {
        let word = (funct3 << 12) | 0x0000_000f;
        let error = Instruction::decode(word, 0x1000, false).expect_err(
            "decode must reject a non-FENCE MISC-MEM encoding with an Err, not panic",
        );
        assert!(error.contains("MISC-MEM"), "funct3={funct3:03b}: {error}");
    }
}
```

On the image side, the seven rejected encodings became rows in the decoder's existing table test, `rejects_invalid_encodings_with_exact_messages`, next to the invalid atomics and custom instructions it already listed. Both tests failed before the fix and failed again when only the fix was reverted.

## The fix

Both arms now match on `funct3` and reject everything except `FENCE`:

```rust
0b0001111 => match funct3(word) {
    0b000 => SourceInstructionKind::FENCE,
    _ => return invalid("invalid MISC-MEM funct3"),
},
```

and in the tracer:

```rust
match (instr >> 12) & 0x7 {
    0b000 => Ok(FENCE::new(instr, address, true, compressed).into()),
    _ => Err("Invalid MISC-MEM funct3"),
}
```

No out-of-profile word reaches `FENCE::new` any more, and both decoders now fail the same way, in the same place, in every build profile.

## Scoping it honestly

This was not a soundness bug, and the PR said so up front. Prover and verifier share one program image and one decoder, so the permissive decode never let the two sides disagree about what a word meant. What it tightened are two robustness properties: the program image is the boundary that decides which `.text` byte patterns are legal for Jolt, and it was letting reserved encodings through as no-ops; and `Instruction::decode` is a public API that could abort through an internal assertion.

It is also a behavioral change, which the PR listed as one: an ELF containing `fence.i` now fails image decoding instead of becoming a silent no-op. Zifencei is outside the supported profile and no RISC-V ELF in the tree contained such a word, but the PR offered the alternative anyway: if the maintainers preferred to keep accepting `fence.i` as an architectural no-op, mapping `funct3 = 001` to `FENCE` explicitly would be a one-line change, while the reserved values should be rejected either way.

Review made the change more precise than my first version. I had called `funct3 = 010` reserved; the review pointed out it is the Zicbom/Zicboz cache-block instructions, which are simply unsupported, and that only `011` to `111` are reserved. It also noted that `0x0ff0_000f` is the bare `fence` (`fence iorw, iorw`), not `fence rw, rw`, and asked for the rejection cases to live in the existing table test. All three went in before the approval and merge.

## What I take from it

* **Look for the one arm that is different.** Every opcode in both decoders validated its sub-fields except one. When a codebase is consistent, the inconsistency is where the bug is.
* **A debug assertion is not validation.** `debug_assert_eq!` turned a decode error into a panic in one build and into silent acceptance in the other. The same input should fail the same way in every profile.
* **Fix every decoder, not the one you found.** The tracer's panic was the visible symptom; the image decoder had the quieter version of the same gap and is the one that decides what goes into the committed program.
* **State the non-impact and the breaking change.** Saying "no soundness change" and "this now rejects `fence.i`, here is the one-line alternative" up front let the review focus on the code instead of on what the change might break.
