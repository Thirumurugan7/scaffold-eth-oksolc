# scaffold-eth-oksolc

An agent skill that builds a [Scaffold-ETH 2](https://scaffoldeth.io) Foundry app with [oksolc](https://github.com/okcontract/oksolc), the Solidity compiler written in Zig.

The agent scaffolds the app with Scaffold-ETH's own [SKILL.md](https://docs.scaffoldeth.io/SKILL.md), installs the latest oksolc, picks the Solidity target that fits the project's pragmas, and points Foundry at it. Scaffold-ETH 2 is not modified. The only change in the project is two lines in `packages/foundry/foundry.toml` (`solc` and `via_ir = true`), plus an optional `oksolc.toml` for parallel builds.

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

The skill always installs the latest releases. Last run end to end on 7 Dec 2026 on a MacBook Air (Apple M3, macOS 26.6) with oksolc 0.2.5, Foundry 1.10.1, solc 0.8.39 and `create-eth` 2.1.0, the latest release of each that day:

| Check | Result |
|---|---|
| `forge build` with oksolc | 27 files, `Compiler run successful` |
| `YourContract` bytecode vs solc 0.8.39 via-IR | identical, creation and deployed |
| `forge test` | passes |
| `yarn chain` and `yarn deploy` | deploys, `deployedContracts.ts` generated |

Every Solidity target oksolc 0.2.5 supports, with `YourContract` pinned to that exact version (`pragma solidity 0.8.3x;`):

| Target | Foundry sees | `forge test` | Bytecode vs solc of the same version, via-IR |
|---|---|---|---|
| Solidity 0.8.36 | Solc 0.8.36 | passes | identical |
| Solidity 0.8.37 | Solc 0.8.37 | passes | identical |
| Solidity 0.8.38 | Solc 0.8.38 | passes | identical |
| Solidity 0.8.39 (default) | Solc 0.8.39 | passes | identical |

Targets other than the default go through a two-line wrapper that passes `--solc-version` to oksolc, because Foundry calls the compiler without choosing a target. `yarn deploy` was also run on the Solidity 0.8.36 target.

Build time for the starter app, clean build, median of 3 runs:

| Compiler and settings | Time |
|---|---|
| solc 0.8.39, Scaffold-ETH defaults (no via-IR) | 0.71s |
| solc 0.8.39, via-IR | 1.26s |
| oksolc 0.2.5, via-IR | 0.78s |
| oksolc 0.2.5, via-IR, `jobs = 8` | 0.53s |

## Limits

- Foundry only. The Hardhat flavor of Scaffold-ETH 2 is not covered.
- oksolc compiles through via-IR only. oksolc 0.2.5 targets Solidity 0.8.36 to 0.8.39, so a contract pinned to an older version, such as `pragma solidity 0.8.20;`, will not compile.
- There is no prebuilt oksolc binary yet, so the skill builds the latest tag from source with the Zig version that tag requires (Zig 0.17.1 for oksolc 0.2.5).
- The `solc` path in `foundry.toml` (oksolc or its wrapper) is per machine. Anyone who clones the project needs oksolc installed and their own path in that line.

Issues with the compiler go to [okcontract/oksolc](https://github.com/okcontract/oksolc/issues).
