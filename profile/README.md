# Linea Labs

Linea is an AI agent runtime and control plane for production agents. You ship the agent. Linea runs the graph, holds the checkpoint, and replays the failed step.

[Website](https://www.getlinea.app) · [Docs](https://docs.getlinea.app) · [Blog](https://www.getlinea.app/blog) · [Start building](https://platform.getlinea.app) · [Discord](https://discord.gg/7FWR97VkBD)

## What it does

- Runs each published workflow version on queue-backed workers, with a checkpoint after every step.
- Records every step's input, output, tokens and cost.
- Pauses a run for an approval or a timer without holding a worker.
- Replays one step against the exact input it received.
- Keeps memory facts scoped to the end user, with an expiry.
- Sends writes to Google and GitHub through a gateway that waits for consent and keeps an audit record.

## Open source

The TypeScript SDKs and the public protocol are open source under Apache 2.0 in [linea-org/linea](https://github.com/linea-org/linea). The SDKs are pre-release and not yet on npm.

## Not to be confused with

Linea Labs is not the Linea blockchain network from Consensys, and not the Linea sketching app. [More on that.](https://www.getlinea.app/blog/linea-labs-is-not-consensys-linea)
