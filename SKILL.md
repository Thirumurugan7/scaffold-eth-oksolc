---
name: scaffold-eth-oksolc
description: Scaffold a Scaffold-ETH 2 app with Foundry and compile its contracts with oksolc, the Solidity compiler written in Zig. Use when the user wants a Scaffold-ETH 2 project built with oksolc, or wants to switch an existing Scaffold-ETH 2 Foundry project from solc to oksolc.
---

# Scaffold-ETH 2 with oksolc

This skill sets up a Scaffold-ETH 2 app and makes `forge` compile its contracts with oksolc instead of solc. Scaffold-ETH 2 itself is not modified. The only changes are two lines in `packages/foundry/foundry.toml` and one optional file next to it.

Tested with oksolc 0.2.5 and `create-eth` 2.1.0 on Linux (Foundry 1.5.1, 4 Dec 2026) and on macOS 26.6 with Apple M3 (Foundry 1.8.6, 7 Dec 2026).

## What you need to know first

- oksolc supports one compilation path: optimized, via-IR. A build without `via_ir = true` fails.
- oksolc 0.2.5 targets Solidity 0.8.36 to 0.8.39 and reports itself to Foundry as 0.8.39. A contract whose pragma excludes 0.8.39 (for example `pragma solidity 0.8.20;`) will not compile. The contracts Scaffold-ETH 2 ships use ranges such as `>=0.8.0 <0.9.0` and compile as they are.
- This skill covers the Foundry flavor only. Do not use it with `-s hardhat`.

## Step 1: Scaffold the app

Skip this step if the user already has a Scaffold-ETH 2 Foundry project.

Read https://docs.scaffoldeth.io/SKILL.md and follow it, choosing Foundry:

```sh
npx -y create-eth@latest -s foundry <project-name>
```

`forge` must be on `PATH` before this runs, or `create-eth` stops with "Could not parse foundry version". The dependency install inside this command can take around 10 minutes on a slow connection and may sit at Yarn's resolution step for several minutes with no output. Let it finish.

After scaffolding, read `AGENTS.md` in the project root as that file tells you to.

## Step 2: Make sure oksolc is installed

```sh
oksolc version
```

Expected output: `oksolc 0.2.5 (Solidity 0.8.39)` or a newer oksolc version.

If the command is not found, or it prints an older version, build oksolc from source. It needs Zig 0.17.1 exactly, plus libc and a C toolchain.

Check https://github.com/okcontract/oksolc/tags first. If there is a tag newer than v0.2.5, use it, and replace `0.2.5` with that version everywhere below.

Install into its own versioned folder. Do not build into a prefix that already holds an `oksolc`: other projects on the machine may be pinned to that older version, and overwriting it breaks them.

```sh
zig version    # must print 0.17.1
git clone --depth 1 --branch v0.2.5 https://github.com/okcontract/oksolc
cd oksolc
zig build -Doptimize=ReleaseFast --prefix "$HOME/.local/oksolc-0.2.5"
```

The executable is then at `$HOME/.local/oksolc-0.2.5/bin/oksolc`. The first build downloads its dependencies and takes several minutes (about 3 minutes on an Apple M3, 5 to 8 minutes on a 2-core Linux machine). Tell the user before you start it.

If Zig 0.17.1 is missing, get it from https://ziglang.org/download/. If the user would rather not install Zig system-wide, `pip install ziglang==0.17.1` provides the same compiler as `python3 -m ziglang`.

Get the absolute path, which Step 3 needs:

```sh
realpath "$HOME/.local/oksolc-0.2.5/bin/oksolc"
```

If a suitable `oksolc` was already on `PATH`, use `realpath "$(command -v oksolc)"` instead.

## Step 3: Point Foundry at oksolc

Edit `packages/foundry/foundry.toml`. In `[profile.default]`, add `solc` and `via_ir`. Leave the optimizer lines that Scaffold-ETH 2 already has.

```toml
[profile.default]
# ...existing lines stay...
optimizer = true
optimizer_runs = 200
solc = "/absolute/path/to/oksolc"
via_ir = true
```

Use the path printed in Step 2. It must be absolute.

Optional, for parallel compilation: create `packages/foundry/oksolc.toml` and set `jobs` to the number of CPU cores to use.

```toml
parallel = true
jobs = 4
```

Do not put the path in `packages/foundry/.env` as `FOUNDRY_SOLC`. Forge does not read it from there, and the build silently falls back to solc.

## Step 4: Build and check

Run from `packages/foundry`:

```sh
forge clean
forge build
forge test
```

All three must hold before you continue:

1. The build output says `Compiling <N> files with Solc 0.8.39`. Any other version means Forge is not using oksolc. Recheck the `solc` line.
2. The build prints `Compiler run successful` (warnings are fine).
3. The tests pass.

Then use the project the normal Scaffold-ETH 2 way from the project root: `yarn chain`, `yarn deploy`, `yarn start`. Nothing else changes.

## Step 5: Tell the user what changed

Report these points, in plain words:

- Which oksolc version is in use and where the binary is.
- That `via_ir = true` is now set, so the contracts compile through the via-IR pipeline. Scaffold-ETH 2 does not enable it by default.
- That the `solc` path in `foundry.toml` is specific to this machine. Anyone else who clones the project needs oksolc installed and their own path in that line.

## If something fails

| What you see | Cause | What to do |
|---|---|---|
| `Solidity EVM output requires "settings.viaIR": true; the legacy direct-codegen pipeline is unsupported.` | `via_ir = true` is missing | Add it to `[profile.default]` |
| `Compiling ... with Solc 0.8.33` (or any version other than 0.8.39) | Forge is using solc | Fix the `solc` path in `foundry.toml` |
| `Encountered invalid solc version in <file>: No solc version exists that matches the version requirement` | A contract pins a Solidity version outside 0.8.36 to 0.8.39 | Stop and tell the user which file. Do not edit the pragma without asking |
| `Could not parse foundry version` during scaffolding | `forge` is not on `PATH` | Install Foundry, then rerun Step 1 |
| Stale artifacts after switching compilers | Output from the previous compiler | Run `forge clean`, then build again |

If oksolc rejects code that solc accepts, do not work around it. Show the user the exact error and point them to https://github.com/okcontract/oksolc/issues.
