# o-machine-spire

Slay the Spire 2 companion extension and cross-platform game mod for [O-Machine](https://github.com/EricSanchezok/o-machine).

## Architecture

`o-machine-spire` splits cleanly into two parts connected over a reverse WebSocket protocol (`om-spire/1`):

1. **Cloud-authoritative O-Machine Extension (`extension/`, planned)** — A standalone `om-ext/1` Rust extension (`oms-ext-spire` + `om-spire`) installed on `oms`. It projects compact, exact full-game state into O-Machine's ephemeral `Zone 3A` (`BeforeInfer`) dynamic slot, wakes the specialist Bot on decision points via `bot.talk`, executes deterministic micro-batch turns with automatic pause on newly revealed information, streams live thinking status back to the game, and supports `coop`, `advisor`, and `autopilot` modes.
2. **Thin Cross-Platform Game Mod (`mod/`, planned)** — A lightweight Slay the Spire 2 C# (.NET 9) mod installed directly in the game (`Windows` / `macOS` / `Linux` / `Steam Deck`, zero extra desktop executables). It reads exact in-game state, executes actions, displays live thinking bubbles, and connects outbound to `oms-ext-spire` over WSS with a pairing token.

See [docs/architecture.md](docs/architecture.md) for module boundaries and [docs/development.md](docs/development.md) for contributor workflow.

## Governance

This repository is seeded with `repo-seed` (see [AGENTS.md](AGENTS.md)):

- Architecture map: [docs/architecture.md](docs/architecture.md)
- Specs: [docs/specs/](docs/specs/README.md)
- Decision records (MADR): [docs/decisions/](docs/decisions/README.md)
- Testing policy: [docs/testing.md](docs/testing.md)
- Verification gates: `node scripts/run-gates.mjs`

## License

[MIT](LICENSE)
