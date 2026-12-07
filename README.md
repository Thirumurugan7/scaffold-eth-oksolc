# scaffold-eth-oksolc

An agent skill that builds a [Scaffold-ETH 2](https://scaffoldeth.io) Foundry app with [oksolc](https://github.com/okcontract/oksolc), the Solidity compiler written in Zig.

The agent scaffolds the app with Scaffold-ETH's own [SKILL.md](https://docs.scaffoldeth.io/SKILL.md), installs oksolc, and points Foundry at it. Scaffold-ETH 2 is not modified. The only change in the project is two lines in `packages/foundry/foundry.toml` (`solc` and `via_ir = true`), plus an optional `oksolc.toml` for parallel builds.

## Use it

Copy `SKILL.md` into your agent's skills folder:

```sh
mkdir -p .agents/skills/scaffold-eth-oksolc
curl -fsSL https://raw.githubusercontent.com/Thirumurugan7/scaffold-eth-oksolc/main/SKILL.md \
  -o .agents/skills/scaffold-eth-oksolc/SKILL.md
```

For Claude Code, use `.claude/skills/scaffold-eth-oksolc/` instead. Then ask your agent:

```
Create a Scaffold-ETH 2 app with Foundry and compile it with oksolc.
```

It also works on an existing Scaffold-ETH 2 Foundry project. Ask it to switch the project to oksolc.

## Tested

Run end to end on a MacBook Air (Apple M3, macOS 26.6, Foundry 1.8.6) on 7 Dec 2026, with oksolc 0.2.5 and `create-eth` 2.1.0:

| Check | Result |
|---|---|
| `forge build` with oksolc | 27 files, `Compiler run successful` |
| `YourContract` bytecode vs solc 0.8.39 via-IR | identical, creation and deployed |
| `forge test` | passes |
| `yarn chain` and `yarn deploy` | deploys, `deployedContracts.ts` generated |

Build time for the starter app, clean build, median of 3 runs:

| Compiler and settings | Time |
|---|---|
| solc 0.8.36, Scaffold-ETH defaults (no via-IR) | 0.77s |
| solc 0.8.39, via-IR | 1.25s |
| oksolc 0.2.5, via-IR | 0.78s |
| oksolc 0.2.5, via-IR, `jobs = 8` | 0.53s |

The same steps were also run on Linux on 4 Dec 2026.

## Limits

- Foundry only. The Hardhat flavor of Scaffold-ETH 2 is not covered.
- oksolc compiles through via-IR only and targets Solidity 0.8.36 to 0.8.39. A contract pinned to an older version, such as `pragma solidity 0.8.20;`, will not compile.
- There is no prebuilt oksolc binary yet, so the skill builds it from source with Zig 0.17.1.
- The `solc` path in `foundry.toml` is per machine. Anyone who clones the project needs oksolc installed and their own path in that line.

Issues with the compiler go to [okcontract/oksolc](https://github.com/okcontract/oksolc/issues).
