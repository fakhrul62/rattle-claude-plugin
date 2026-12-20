---
name: rattle-workspace
description: Find, or set up, the Rattle checkout that the rattle and antt skills work in. Use before writing Rattle (.rt) or AnTT (.antt) code when the current folder is not inside a clone of anthropics/rattle, or when the compiler (rattle/build/rattle) or antt has not been built.
license: Apache-2.0
---

# The Rattle workspace

The `rattle` and `antt` skills name paths from the root of a clone of https://github.com/anthropics/rattle, which holds `rattle/`, `antt/`, `x86-model/` and `skills/`. Find that root before you use them.

## Find the root

1. Walk up from the current folder to one that holds both `rattle/bootstrap.sh` and `antt/Cargo.toml`.
2. Otherwise try `$RATTLE_HOME`, then `~/src/rattle`, the folder that rattle-dev's `rattle-bootstrap` uses.
3. A Bazel module of the user's own names Rattle in `MODULE.bazel`, in a `local_path_override` for `rattle`. That path is the `rattle/` folder, so the root is its parent.

Say which root you found. If there is none, ask the user before cloning: the repository is about 1 GB.

## Check what is built

| Path, from the root | What it is | If missing |
|---|---|---|
| `rattle/build/rattle` | the compiler | building takes 4 to 6 hours on 12 cores with 32 GiB of memory (`rattle/README.md#building-from-source`); don't start it without asking. If https://github.com/fakhrul62/rattle-dev/releases has a `rattle-` release, `install-rattle.sh` there puts a prebuilt one in place; it is unofficial, so say so. |
| `antt` on `PATH`, `antt/target/release/antt` or `rattle/build/cargo/release/antt` | the proof checker | `cargo build --release -p antt` in `antt/` takes about 15 minutes and 9 GiB. A prebuilt, unofficial one installs in seconds with `curl -fsSL https://raw.githubusercontent.com/fakhrul62/rattle-dev/main/install-antt.sh \| sh`. Ask which the user prefers. |

Without the compiler you can still read and write Rattle code and specs, and check AnTT files with `antt check --allow-holes FILE`. Say plainly that a Rattle proof has not been checked until a build passes: don't present contracts or proofs as verified otherwise.

## Rules that hold everywhere

- Rattle supports only x86-64 Linux with AVX2. On macOS or Windows, work in a Linux VM, WSL or a container. On Windows, keep the clone off Windows drives: paths such as `con.rs` are reserved names there.
- Rattle is a research preview, not security audited. Its tests run unverified programs, so run them in a sandbox.
- A passing proved build prints nothing about proofs except axioms. Go by Bazel's exit status, not by whether an output file exists, since a failed build can leave the last good one in place.
