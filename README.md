## From Isabelle/HOL to Rust

I work with [OpenSourceVerif](https://github.com/OpenSourceVerif) on **[Isabelle2Rust](https://github.com/OpenSourceVerif/Isabelle2Rust)**, which translates executable Isabelle/HOL specifications into safe Rust.

- **Code generation** — [Fixed variable shadowing](https://github.com/OpenSourceVerif/Isabelle2Rust/pull/2) and added six regression tests for name binding and pattern matching.
- **Optimization** — Extended [borrow analysis across modules](https://github.com/OpenSourceVerif/Isabelle2Rust/commit/10563c03bfcccff353828fe1fa2fc4878a0c2d65) to find function parameters that can be passed by reference.
- **Validation** — Built [differential test drivers](https://github.com/OpenSourceVerif/Isabelle2Rust/commit/fddde3c18f1b99c1dd446056ea24c83051ba9544). The baseline and optimized Rust implementations each passed [1 million sBPF](https://github.com/OpenSourceVerif/Isabelle2Rust/blob/8a0722a91265fe9e8ba12a80850b773f1e51b565/evaluation/results/rq2/sbpf/instruction.csv) and [1 million x86-64](https://github.com/OpenSourceVerif/Isabelle2Rust/blob/8a0722a91265fe9e8ba12a80850b773f1e51b565/evaluation/results/rq2/x64/instruction.csv) instruction tests.

### Related contributions

- **[RustLightAST](https://github.com/OpenSourceVerif/RustLightAST)** — [Extended the syntax tree and printer](https://github.com/OpenSourceVerif/RustLightAST/pull/3) to preserve generic type aliases and explicit types on closure parameters.
- **[Solana-x64-Semantics](https://github.com/OpenSourceVerif/Solana-x64-Semantics)** — Corrected [load and store semantics](https://github.com/OpenSourceVerif/Solana-x64-Semantics/commit/249b433262343df9a1347f4c14bc2b0e7111b628) and updated [instruction decoding proofs](https://github.com/OpenSourceVerif/Solana-x64-Semantics/commit/f8d94fe344bafa02a5fbb789495c0f712f749bf1) in Isabelle/HOL.
