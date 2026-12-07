---
name: scaffold-eth-oksolc
description: Scaffold a Scaffold-ETH 2 app with Foundry and compile its contracts with oksolc, the Solidity compiler written in Zig. Use when the user wants a Scaffold-ETH 2 project built with oksolc, or wants to switch an existing Scaffold-ETH 2 Foundry project from solc to oksolc.
---

# Scaffold-ETH 2 with oksolc

This skill sets up a Scaffold-ETH 2 app and makes `forge` compile its contracts with oksolc instead of solc. Scaffold-ETH 2 itself is not modified. The only changes are two lines in `packages/foundry/foundry.toml` and one optional file next to it.

Always use the latest release of each tool: the newest oksolc tag, the latest stable Foundry, and `create-eth@latest`. The commands below look the versions up instead of hardcoding them.

Last tested on 7 Dec 2026 on macOS 26.6 (Apple M3) with oksolc 0.2.5, Foundry 1.10.1, solc 0.8.39 and `create-eth` 2.1.0.

## What you need to know first

- oksolc supports one compilation path: optimized, via-IR. A build without `via_ir = true` fails.
- oksolc compiles for several Solidity releases. oksolc 0.2.5 targets Solidity 0.8.36, 0.8.37, 0.8.38 and 0.8.39, and `oksolc version --help` lists the targets of whatever release is installed. Each target matches that solc release's output, apart from a few deliberate fixes listed in the oksolc README.
- Foundry calls oksolc without choosing a target, so on its own oksolc always reports its default (the newest target, shown in brackets by `oksolc version`). To build for another target, Step 4 points Foundry at a two-line wrapper instead.
- Contracts that need a Solidity version oksolc does not target (for example `pragma solidity 0.8.20;`) will not compile with it. The contracts Scaffold-ETH 2 ships use ranges such as `>=0.8.0 <0.9.0` and compile with every target.
- This skill covers the Foundry flavor only. Do not use it with `-s hardhat`.

## Step 1: Update Foundry

```sh
foundryup
forge --version
```

`foundryup` installs the latest stable Foundry. If `foundryup` is missing, install it from https://getfoundry.sh first.

## Step 2: Scaffold the app

Skip this step if the user already has a Scaffold-ETH 2 Foundry project.

Read https://docs.scaffoldeth.io/SKILL.md and follow it, choosing Foundry:

```sh
npx -y create-eth@latest -s foundry <project-name>
```

`forge` must be on `PATH` before this runs, or `create-eth` stops with "Could not parse foundry version". The dependency install inside this command can take around 10 minutes on a slow connection and may sit at Yarn's resolution step for several minutes with no output. Let it finish.

After scaffolding, read `AGENTS.md` in the project root as that file tells you to.

## Step 3: Install the latest oksolc

Find the newest oksolc release tag:

```sh
TAG=$(git ls-remote --tags --sort=-v:refname https://github.com/okcontract/oksolc 'v*' \
  | grep -v '\^{}' | head -1 | sed 's#.*refs/tags/##')
echo "$TAG"
```

If `oksolc version` already prints that version (without the `v`), skip to "Get the absolute path" below.

Otherwise build it from source. Find the Zig version that tag needs:

```sh
curl -fsSL "https://raw.githubusercontent.com/okcontract/oksolc/$TAG/build.zig.zon" \
  | sed -n 's/.*minimum_zig_version = "\(.*\)".*/\1/p'
```

`zig version` must print exactly that version. If it doesn't, get that Zig release from https://ziglang.org/download/. If the user would rather not install Zig system-wide, `pip install ziglang==<version>` provides the same compiler as `python3 -m ziglang`. The build also needs libc and a C toolchain.

Install into its own versioned folder. Do not build into a prefix that already holds an `oksolc`: other projects on the machine may be pinned to that older version, and overwriting it breaks them.

```sh
git clone --depth 1 --branch "$TAG" https://github.com/okcontract/oksolc
cd oksolc
zig build -Doptimize=ReleaseFast --prefix "$HOME/.local/oksolc-${TAG#v}"
```

The first build downloads its dependencies and takes a few minutes (about 3 minutes on an Apple M3). Tell the user before you start it.

Get the absolute path, which Step 4 needs:

```sh
realpath "$HOME/.local/oksolc-${TAG#v}/bin/oksolc"
```

If the latest oksolc was already on `PATH`, use `realpath "$(command -v oksolc)"` instead.

## Step 4: Point Foundry at oksolc

### Pick the Solidity target

List the targets this oksolc supports:

```sh
oksolc version --help | grep -A1 -- '--solc-version'
```

Read every `pragma solidity` line under `packages/foundry/contracts`, `packages/foundry/test` and `packages/foundry/script`. Pick the newest supported target that all of them allow. If the user asked for a specific Solidity version and oksolc supports it, use that.

- If the target is the default (the version `oksolc version` prints in brackets), use the oksolc binary path from Step 3 directly.
- Otherwise create a wrapper that passes the target, next to the oksolc binary, and use the wrapper's path instead:

```sh
T=0.8.37    # the target you picked
OKSOLC="$(realpath "$HOME/.local/oksolc-${TAG#v}/bin/oksolc")"
WRAPPER="$(dirname "$OKSOLC")/solc-$T"
printf '#!/bin/sh\nexec "%s" --solc-version %s "$@"\n' "$OKSOLC" "$T" > "$WRAPPER"
chmod +x "$WRAPPER"
echo "$WRAPPER"
```

`"$WRAPPER" --version` must print `Version: <target>+oksolc.<oksolc version>`.

If no supported target satisfies every pragma, stop and tell the user which file needs which version. Do not edit pragmas without asking.

### Edit foundry.toml

Edit `packages/foundry/foundry.toml`. In `[profile.default]`, add `solc` and `via_ir`. Leave the optimizer lines that Scaffold-ETH 2 already has.

```toml
[profile.default]
# ...existing lines stay...
optimizer = true
optimizer_runs = 200
solc = "/absolute/path/to/oksolc-or-wrapper"
via_ir = true
```

Use the oksolc path from Step 3, or the wrapper path if you made one. It must be absolute.

Optional, for parallel compilation: create `packages/foundry/oksolc.toml` and set `jobs` to the number of CPU cores to use.

```toml
parallel = true
jobs = 8
```

Do not put the path in `packages/foundry/.env` as `FOUNDRY_SOLC`. Forge does not read it from there, and the build silently falls back to solc.

## Step 5: Build and check

Run from `packages/foundry`:

```sh
forge clean
forge build
forge test
```

All three must hold before you continue:

1. The build output says `Compiling <N> files with Solc <target>`, where `<target>` is the Solidity target picked in Step 4. Any other version means Forge is not using oksolc or the wrapper. Recheck the `solc` line.
2. The build prints `Compiler run successful` (warnings are fine).
3. The tests pass.

Then use the project the normal Scaffold-ETH 2 way from the project root: `yarn chain`, `yarn deploy`, `yarn start`. Nothing else changes.

## Step 6: Tell the user what changed

Report these points, in plain words:

- Which oksolc and Foundry versions are in use, which Solidity target the build uses, and where the oksolc binary (and wrapper, if any) is.
- That `via_ir = true` is now set, so the contracts compile through the via-IR pipeline. Scaffold-ETH 2 does not enable it by default.
- That the `solc` path in `foundry.toml` is specific to this machine. Anyone else who clones the project needs oksolc installed and their own path in that line.

## If something fails

| What you see | Cause | What to do |
|---|---|---|
| `Solidity EVM output requires "settings.viaIR": true; the legacy direct-codegen pipeline is unsupported.` | `via_ir = true` is missing | Add it to `[profile.default]` |
| `Compiling ... with Solc <version>` where the version differs from the target picked in Step 4 | Forge is using solc, or the wrong wrapper | Fix the `solc` path in `foundry.toml` |
| `Encountered invalid compiler version in <file>: No compiler version exists that matches the version requirement` (older Foundry says "solc version") | The pragma excludes the version Foundry sees | If oksolc supports a version the pragma allows, use a wrapper for it (Step 4). Otherwise stop and tell the user which file. Do not edit the pragma without asking |
| `Could not parse foundry version` during scaffolding | `forge` is not on `PATH` | Run Step 1, then rerun Step 2 |
| Stale artifacts after switching compilers | Output from the previous compiler | Run `forge clean`, then build again |

If oksolc rejects code that solc accepts, do not work around it. Show the user the exact error and point them to https://github.com/okcontract/oksolc/issues.
