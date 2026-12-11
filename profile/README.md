# Iterum

*Iterum* — Latin for "once more".

We rewrite essential command-line tools in Rust, from scratch, as drop-in
replacements. AI-assisted, and verified in public.

## Why

The tools every build and every system depends on are decades-old C.
Rewriting them in a memory-safe language is worth doing, but a rewrite is
only useful if you can trust it behaves exactly like the original. So the
point of Iterum is not just the code: it is the proof.

## How we work

Every Iterum project follows the same rules, visible in its repository:

- **Measured compatibility.** The upstream test suite runs on every commit,
  and the pass rate is published on a dashboard. No claim without a number.
- **Differential testing.** The same inputs go through the original tool and
  ours; outputs are compared byte for byte.
- **Fuzzing.** Inputs are generated continuously to find crashes and
  divergences before users do.
- **Clean-room development.** We work from documentation, specifications and
  black-box behaviour. Upstream source code is never read, and never placed in
  an AI model's context.
- **Open about AI.** We use AI tools and say so. Each change states what was
  generated and how it was verified. A human reviews and signs every commit.

## Scope

Iterum focuses on tools outside the scope of
[uutils](https://github.com/uutils), whose work we admire and do not want to
duplicate. We start with the build toolchain.

| Project | Replaces | Status |
|---------|----------|--------|
| `make`  | GNU make | Starting |

## License

MIT, like the rest of the Rust ecosystem.
