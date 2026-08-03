# Rust Deductive Verifier

`cargo dv` is a thin project-specific wrapper around `cargo-verus`. 
Verification and build commands are delegated to `cargo-verus verify`, 
`cargo-verus focus`, and `cargo-verus build`, 
while `cargo dv` keeps a few repository conveniences on top, 
such as bootstrapping the Verus toolchain, formatting Verus/Rust sources, 
generating docs, and running pre-commit checks.

## Deployment

1. Put this repository as a directory `dv` in the root of your Rust project.

```bash
git clone [this-repo] dv
```

2. Add/modify the Cargo configuration file `.cargo/config.toml` in the root of your Rust project:

```toml
[alias]
dv = "run --manifest-path dv/Cargo.toml --bin dv --"
pre-commit = "run --manifest-path dv/Cargo.toml --bin pre_commit --"
```

3. Now, you can use the provided commands with `cargo dv`:

```bash
cargo dv verify --targets <target1> <target2> ...
```

## Optional: weak-memory Verus

To build the Verus toolchain with the weak-memory `vstd` (as an optional
feature), pass `--weak-memory` to `cargo dv bootstrap` or
`cargo dv bootstrap --upgrade`. Combined with `--branch` and/or
`--upstream-verus`, this can pull a Verus branch that supports
`vargo build --vstd-weak-memory` (e.g. `verus-lang/verus`'s `irc11` branch) and
build it with weak-memory enabled:

```bash
cargo dv bootstrap --upgrade --upstream-verus --branch irc11 --weak-memory
```

Without `--weak-memory`, the default sequential-consistency (SC) atomic
specifications are built as before.

Optionally, if you want to use the pre-commit hook, you can add the rusty-hook to your project:

```bash
cargo install rusty-hook
```

Then, add the following to your `.rusty-hook.toml` file:

```bash
[hooks]
pre-commit = "cargo pre-commit"

[logging]
verbose = true
```
