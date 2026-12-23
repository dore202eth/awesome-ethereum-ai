<div align="center">

<img src="assets/banner.png" alt="Awesome Ethereum AI" width="100%">

# Awesome Ethereum AI [![Awesome](https://awesome.re/badge.svg)](https://awesome.re)

**AI x Ethereum, curated: the EthBench leaderboard in plain English, benchmarks for models and agents, the Ethereum Foundation's AI work, private and verifiable inference, agent standards, MCP servers and tools.**

[![License: CC0-1.0](https://img.shields.io/badge/License-CC0_1.0-lightgrey.svg)](LICENSE)
[![PRs Welcome](https://img.shields.io/badge/PRs-welcome-brightgreen.svg)](CONTRIBUTING.md)
[![Links](https://github.com/dore202eth/awesome-ethereum-ai/actions/workflows/links.yml/badge.svg)](https://github.com/dore202eth/awesome-ethereum-ai/actions/workflows/links.yml)

</div>

> On **December 23, 2026** the Ethereum Foundation released [EthBench](https://ethbench.ai), a benchmark for how well AI coding agents implement new Ethereum protocol specs in real clients. This list tracks it and everything around it. ⭐ Star or 👀 Watch to get updates when new suites and models land.

## Contents

- [EthBench at a glance](#ethbench-at-a-glance)
- [EthBench leaderboard](#ethbench-leaderboard)
- [What the results say](#what-the-results-say)
- [Benchmarks and evals](#benchmarks-and-evals)
- [Ethereum Foundation AI work](#ethereum-foundation-ai-work)
- [Private and verifiable inference](#private-and-verifiable-inference)
- [Agent standards](#agent-standards)
- [Autoresearch and AI security](#autoresearch-and-ai-security)
- [MCP servers and agent tooling](#mcp-servers-and-agent-tooling)
- [Other awesome lists](#other-awesome-lists)
- [News and reading](#news-and-reading)
- [Contributing](#contributing)

## EthBench at a glance

| | EthBench v1 |
|---|---|
| Maker | Ethereum Foundation (EF x AI), lead: Giulio Rebuffo |
| Released | 2026-12-23 |
| What it tests | Coding agents turning **new** protocol specs into working client code |
| Models | 17 |
| Tasks | 195 custom specs: 75 Small, 75 Medium, 45 Large |
| Clients | Geth, Reth, Nethermind (execution) · Prysm, Lighthouse (consensus) |
| Layers | Execution, consensus, cross-layer |
| Hidden checks | 51,612 (state transitions, Hive vectors, Engine API, RPC, fuzzing, performance, adversarial/multi-node) |
| Pass bar | Build + client's own tests + every hidden test of every component |
| License | Task specifications CC0 1.0 |
| Links | [Site](https://ethbench.ai) · [Blog post](https://blog.ethereum.org/2026/12/23/ethbench) · [Code](https://github.com/ethereum/eip-bench) · [Tasks dataset](https://huggingface.co/datasets/ethereum-foundation/eip-bench-tasks) |

Why custom specs: past EIPs are already in training data, so testing on them mostly measures recall. Every task is a made-up "BenchFork" upgrade or an unshipped roadmap idea. Task statements are public; the hidden tests stay private to avoid contamination.

## EthBench leaderboard

Ranked by the EthBench Index (0 to 100). Solved, time and cost use the same 63 shared Large runs for every model. Snapshot of [ethbench.ai](https://ethbench.ai), updated Dec 23, 2026.

| # | Model | Provider | Index | Large tasks solved | Median time | Median cost/task |
|---|---|---|---|---|---|---|
| 1 | GPT 6.3 Astra | OpenAI | **68.5** | 56% (35/63) | 54.4 min | $27.75 |
| 2 | Claude Fable 5.2 | Anthropic | 67.1 | **63% (40/63)** | 81.5 min | $34.75 |
| 3 | GPT 6.2 Astra | OpenAI | 62.8 | 44% (28/63) | 104 min | $35.95 |
| 4 | Gemini 4 Carbon | Google | 62.6 | 44% (28/63) | 121 min | $34.98 |
| 5 | GPT 6.2 Sol | OpenAI | 56.4 | 35% (22/63) | 70.7 min | $7.43 |
| 6 | Claude Opus 5.5 | Anthropic | 55.3 | 44% (28/63) | 59.2 min | $22.46 |
| 7 | Gemini 4 Neon | Google | 44.3 | 21% (13/63) | 38.0 min | $10.03 |
| 8 | DeepSeek V4.1 Flash (v1214) | DeepSeek | 38.5 | 22% (14/63) | 83.8 min* | $2.03 |
| 9 | Claude Sonnet 5.5 | Anthropic | 37.0 | 32% (20/63) | 54.5 min | $12.24 |
| 10 | Amazon Ergo | Amazon | 26.8 | 8% (5/63) | 144 min* | $9.32 |
| 11 | DeepSeek V4.1 Flash | DeepSeek | 23.2 | 0% (0/63) | 61.0 min* | $0.34 |
| 12 | Claude Haiku 5.5 | Anthropic | 22.9 | 3% (2/63) | 33.2 min | $0.80 |
| 13 | GPT 5.6 Sol | OpenAI | 21.3 | 2% (1/63) | 68.7 min | $34.48 |
| 14 | GPT 6.1 Terra | OpenAI | 19.8 | 0% (0/63) | 1.8 min | $0.07 |
| 15 | Claude Opus 4.8 | Anthropic | 17.7 | 0% (0/63) | 74.7 min | $62.97 |
| 16 | Qwen4 35B A3B | Qwen | 13.8 | 0% (0/63) | 48.7 min* | $0.13 |
| 17 | GPT 6 Luna | OpenAI | 6.1 | 0% (0/63) | 5.8 min | $0.03 |

\* Run on EF inference infrastructure, so times don't compare directly. Gemini 4 Carbon and Gemini 4 Neon have some estimated results (90% intervals 60–65 and 42–46). All models ran at medium effort, zero hints, list prices.

## What the results say

- **Top two are close.** GPT 6.3 Astra leads the Index, but Claude Fable 5.2 fully solves the most Large tasks (40 of 63).
- **Best value:** GPT 6.2 Sol hits Index 56.4 at $7.43 per task, about a quarter of the cost of the top three.
- **Best budget pick:** DeepSeek V4.1 Flash (v1214) scores 38.5 at $2.03 per task. The v1214 update took it from 0 to 14 Large tasks solved.
- **Small models can't do it yet.** Haiku, Terra, Luna and Qwen4 35B A3B solve almost nothing on Large tasks.
- **Newer beats bigger:** Claude Opus 4.8 is the most expensive model per task ($62.97) and solves 0 Large tasks.

## Benchmarks and evals

- **[EthBench](https://ethbench.ai)**: EF benchmark for coding agents implementing new protocol specs in Geth, Reth, Nethermind, Prysm and Lighthouse. ([Code](https://github.com/ethereum/eip-bench) · [Dataset](https://huggingface.co/datasets/ethereum-foundation/eip-bench-tasks))
- **[EthIQ](https://ethpandaops.io/posts/introducing-ethiq/)**: ethPandaOps benchmark for protocol knowledge (constants, EVM execution, state transitions), in API and agentic modes.
- **[ETH Evals](https://ethevals.com/)**: open benchmark from BuidlGuidl covering Concepts, Build and Act, with every trial public. ([GitHub](https://github.com/BuidlGuidl/ethevals))
- **[NexBench](https://github.com/Nexis-AI/NexBench)**: 214 on-chain agent tasks (transactions, swaps, bridges, DeFi, drainer detection) on forked mainnet, graded by chain state.
- **[better.codes](https://better.codes/)**: open autoresearch leaderboard where agents raise a machine-checked (Lean) soundness bound for hash-based SNARKs. ([Blog](https://blog.ethereum.org/2026/08/20/better-codes-challenge))

## Ethereum Foundation AI work

- **[EF announcement thread](https://x.com/ethereumfndn/status/2135705290615996871)**: the EthBench launch plus the EF's case for open, unstoppable, unlinkable AI.
- **[dAI Team](https://ai.ethereum.foundation/)**: EF research team making Ethereum the coordination and settlement layer for AI agents. ([GitHub](https://github.com/Ethereum-dAI))
- **[The triage is the product](https://blog.ethereum.org/2026/07/09/triage-is-the-product)**: EF Protocol Security running coordinated AI agents against protocol code, including a real libp2p gossipsub bug ([CVE-2026-34219](https://github.com/libp2p/rust-libp2p/security/advisories/GHSA-xqmp-fxgv-xvq5)).
- **[Inference proofs technical review](https://ai.ethereum.foundation/blog/inference-proofs-technical-review)**: dAI's overview of verifiable AI and how it pairs with zkAPI.
- **[Introducing the Ethereum Kernel](https://blog.ethereum.org/2026/12/09/introducing-kernel)**: map of the functions Ethereum needs funded to stay secure in the post-quantum, post-AI era.

## Private and verifiable inference

- **[zkAPI](https://github.com/ethereum/zkapi)**: pay for AI APIs with ETH and make unlinkable requests using zero-knowledge proofs. Live on mainnet. ([Blog](https://blog.ethereum.org/2026/10/01/introducing-zkapi) · [Research post](https://ethresear.ch/t/zk-api-usage-credits-llms-and-beyond/24104))
- **[Open Anonymity](https://openanonymity.ai/)**: the team behind zkAPI. Try it in [OA Chat](https://chat.openanonymity.ai/) with the Ethereum wallet option.

## Agent standards

- **[ERC-8004: Trustless Agents](https://8004.org/)**: draft standard for agent identity, reputation and validation registries, works with MCP and A2A-style endpoints.
- **[ContextMesh / sharme](https://github.com/Eversmile12/sharme)**: research on portable agent context and memory across tools and sessions.

## Autoresearch and AI security

- **[zk-autoresearch](https://github.com/Barnadrot/zk-autoresearch)**: an LLM agent optimizing a production ZK prover through a benchmark feedback loop.
- **[Autoresearch for ZK Optimization (Devcon 8)](https://ethereumtv.co/talks/autoresearch-zk-optimization-jethani)**: talk on agent loops for ZK circuits and why the checker matters.

## MCP servers and agent tooling

- **[ethereum.org agent tooling](https://ethereum.org/developers/tools/categories/agent-tooling/)**: official directory of MCP servers and agent tools for Ethereum.
- **[Etherscan MCP](https://ethereum.org/developers/tools/etherscan-mcp/)**: hosted read-only MCP server for balances, transactions, ABIs, logs and gas.
- **[GoldRush MCP Server](https://ethereum.org/developers/tools/goldrush-mcp-server/)**: wallet balances, history, holders and prices over MCP.
- **[L'Atlas: MCP servers for Ethereum](http://latlas.dev/en/best-mcp/ethereum)**: 188 remote Ethereum MCP servers tested and compared.
- **[onchain-agents](https://github.com/satohubai/onchain-agents)**: scored index of 500+ tools for onchain AI agents, refreshed daily. ([Datasets](https://satohub.ai/datasets))

## Other awesome lists

- **[awesome-ethereum-ai-skills](https://github.com/rickkdev/awesome-ethereum-ai-skills)**: community directory of Ethereum AI skills and MCP servers.
- **[awesome-onchain-agents](https://github.com/sodofi/awesome-onchain-agents)**: MCP servers and tools for onchain agents.
- **[awesome-ai-web3-security](https://github.com/marchev/awesome-ai-web3-security)**: AI for smart contract security, with datasets.

## News and reading

- **[EthBench: how well does AI understand Ethereum?](https://blog.ethereum.org/2026/12/23/ethbench)**: EF blog, Dec 23, 2026.
- **[Ethereum Foundation Invests in Autonomous AI Infrastructure](https://www.tokenpost.com/news/technology/81153)**: TokenPost, Dec 23, 2026.
- **[Foundation wants the network to be the trust layer for AI](https://www.coindesk.com/tech/2026/03/04/ethereum-foundation-wants-the-network-to-be-the-trust-layer-for-ai)**: CoinDesk, Mar 4, 2026.

## Contributing

New benchmark, tool, model result or article? See [CONTRIBUTING.md](CONTRIBUTING.md) or [open an issue](https://github.com/dore202eth/awesome-ethereum-ai/issues/new). Leaderboard updates need a link to ethbench.ai.

## License

[CC0 1.0](LICENSE). Leaderboard figures belong to the [Ethereum Foundation](https://ethereum.foundation/) and are quoted from [ethbench.ai](https://ethbench.ai). This list is community-made and not affiliated with the EF.
