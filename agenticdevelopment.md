# Agentic development

How to build smart contracts with AI agents, and how to build agents that use them. Solidity comes first, then a full section on [Injective](#injective). Checked 2026-12-13.

- [Two meanings](#two-meanings)
- [The working loop](#the-working-loop)
- [Limit what an agent can spend](#limit-what-an-agent-can-spend)
- [solidml repositories to use](#solidml-repositories-to-use)
- [Injective](#injective)
- [Checklist before mainnet](#checklist-before-mainnet)

## Two meanings

| | An agent that writes code | An agent that acts onchain |
|---|---|---|
| **Does** | Writes, tests and reviews contracts | Signs transactions, trades, pays |
| **Needs** | Current docs, a compiler, tests | A wallet, limits, monitoring |
| **Main risk** | Code that looks right and isn't | Losing funds |
| **Main control** | Tests and human review | Limits enforced by the chain |

Keep them apart. A coding agent should never hold a key that controls real funds.

## The working loop

1. **Give it current facts.** Models misremember addresses, versions and APIs. Connect a docs server, or paste the page.
2. **Write the rules down.** Put build commands, style and limits in `AGENTS.md` or `CLAUDE.md`. Injective's [examples repo](https://github.com/InjectiveLabs/injective-ts-examples/blob/master/AGENTS.md) has a good short one.
3. **State what must always hold.** For example: "total shares never exceed total deposits."
4. **Write tests first,** then let the agent make them pass. Don't let it edit a failing test without saying so.
5. **Run the tools.** Compile, then run unit, fuzz and invariant tests and a static analyzer. With Foundry and Slither:

   ```bash
   forge build
   forge test
   slither .
   ```

6. **Review the diff yourself.** Passing tests only prove what the tests check.
7. **Deploy to a testnet,** verify the source, and use it.
8. **Deploy to mainnet by hand.** Keep that key away from the agent.

## Limit what an agent can spend

An instruction in a prompt is not a security control. Anything the agent reads, including a token name or a web page, may try to give it new instructions. Put limits where the agent can't change them.

| Control | What it does | Where |
|---|---|---|
| Separate wallet | Caps the loss at its balance | Any chain |
| Role permissions | Restricts which contracts and functions it can call | [zodiac-modifier-roles](https://github.com/solidml/zodiac-modifier-roles) |
| Time delay | Leaves time to cancel a transaction | [zodiac-modifier-delay](https://github.com/solidml/zodiac-modifier-delay) |
| Smart account | Sets custom rules for who can sign | [light-account](https://github.com/solidml/light-account) |
| Spend limit and expiry | Allows certain messages, up to an amount, until a date | Injective's [AuthZ](https://docs.injective.network/developers-native/core/authz) |

## solidml repositories to use

Most are research forks from 2023 and 2024. Read them here, but build from the original project.

| Repository | Use it for | Original |
|---|---|---|
| [agent.sol](https://github.com/solidml/agent.sol) | See how a contract calls a language model through an oracle | solidml |
| [secure-development-cookbook](https://github.com/solidml/secure-development-cookbook) | Security patterns to give an agent as context | [OpenZeppelin](https://github.com/OpenZeppelin/secure-development-cookbook) |
| [foundry](https://github.com/solidml/foundry) | Build, test and fuzz | [foundry-rs](https://github.com/foundry-rs/foundry) |
| [scaffold-eth-2](https://github.com/solidml/scaffold-eth-2) | Start a dApp with contracts and a front end | [scaffold-eth](https://github.com/scaffold-eth/scaffold-eth-2) |
| [pyth-crosschain](https://github.com/solidml/pyth-crosschain) | Feed prices to contracts and agents | [pyth-network](https://github.com/pyth-network/pyth-crosschain) |
| [awesome-decentralized-ai](https://github.com/solidml/awesome-decentralized-ai) | Find related projects | [Galadriel archive](https://github.com/galadriel-archive/awesome-decentralized-ai) |

`agent.sol` was written for Galadriel's 2024 devnet. Galadriel has since moved that code to an archive account, so treat it as a pattern to study.

## Injective

[Injective](https://docs.injective.network/) is a layer-one chain with a built-in orderbook. Solidity contracts run on its EVM and reach the orderbook through precompiles, which are contracts at fixed addresses.

| | Mainnet | Testnet |
|---|---|---|
| EVM chain ID | 1776 | 1439 |
| Native chain ID | `injective-1` | `injective-888` |
| JSON-RPC | `https://sentry.evm-rpc.injective.network/` | `https://k8s.testnet.json-rpc.injective.network/` |
| Explorer | [Blockscout](https://blockscout.injective.network/) | [Blockscout](https://testnet.blockscout.injective.network/) |
| Free INJ | None | [Faucet](https://testnet.faucet.injective.network/) |

### 1. Give your agent the docs

This server only searches the docs, so it's safe to connect first. In Claude Code:

```bash
claude mcp add --transport http injective-docs https://docs.injective.network/mcp
```

Other tools can use the same address; see the [setup guide](https://docs.injective.network/developers-ai/documentation-mcp). You can also add `.md` to any docs address to get plain text.

### 2. Add skills

Skills teach an agent how Injective works. They're tested on Claude Code, Codex and Amp.

```bash
npx skills add InjectiveLabs/agent-skills --skill injective-evm-developer
```

| Skill | Use it for |
|---|---|
| `injective-evm-developer` | Solidity contracts and dApps |
| `injective-cli` | The `injectived` command line |
| `injective-usdc-integration` | USDC and moving it between chains |
| `injective-frontend-wallet` | Signing in a browser |

All of them are in [agent-skills](https://github.com/InjectiveLabs/agent-skills/tree/master/skills). To install the command line, servers and skills together, use the [AI SDK](https://docs.injective.network/developers-ai/ai-sdk); it's at version 0.1.0 and needs Node.js 24.

### 3. Build and test a contract

Start from [inj-examples](https://github.com/InjectiveLabs/inj-examples), which has Foundry, Hardhat and React templates.

Standard Foundry tests don't include Injective's precompiles. If your contract uses them, run a [local chain](https://docs.injective.network/developers-evm/local-development):

```bash
git clone https://github.com/InjectiveLabs/inj-examples.git
cd inj-examples/examples/precompiles
make local-init
make local-start
```

> **Never use a real key on the local chain.** It has the same chain ID as mainnet, 1776, so a transaction signed there could also be valid on mainnet.

| Precompile | Address ends in | Solidity interface |
|---|---|---|
| Bank | `0x64` | [Bank.sol](https://github.com/InjectiveLabs/solidity-contracts/blob/master/src/Bank.sol) |
| Exchange | `0x65` | [Exchange.sol](https://github.com/InjectiveLabs/solidity-contracts/blob/master/src/Exchange.sol) |
| Staking | `0x66` | [Staking.sol](https://github.com/InjectiveLabs/solidity-contracts/blob/master/src/Staking.sol) |
| Oracle | `0x67` | [Oracle.sol](https://github.com/InjectiveLabs/solidity-contracts/blob/master/src/Oracle.sol) |
| Swap | `0x68` | [Swap.sol](https://github.com/InjectiveLabs/solidity-contracts/blob/master/src/Swap.sol) |
| IBC | `0x69` | [IBC.sol](https://github.com/InjectiveLabs/solidity-contracts/blob/master/src/IBC.sol) |

Check addresses your agent writes against this table. One [official docs page](https://docs.injective.network/developers-defi/defi-integration) lists Exchange as `0x68`, which is Swap.

### 4. Let an agent act

The [Injective MCP server](https://github.com/InjectiveLabs/mcp-server) lets an agent check balances, trade, transfer and bridge. **It can move real funds, and its sample setup uses mainnet.** Start on testnet:

```bash
git clone https://github.com/InjectiveLabs/mcp-server injective-mcp-server
cd injective-mcp-server
npm install && npm run build
claude mcp add injective -e INJECTIVE_NETWORK=testnet -- node "$PWD/dist/mcp/server.js"
```

It needs Node.js 24. Its README warns that wallet passwords may appear in your AI tool's logs, so use one you use nowhere else.

To limit an agent on the native chain, grant its wallet only the messages it needs with [AuthZ](https://docs.injective.network/developers-native/examples/authz), and set an expiry.

### 5. Let an agent pay, or charge agents

[x402](https://docs.injective.network/developers-ai/x402) adds a payment to an ordinary web request. The server answers with a price, the agent signs a USDC payment, and the server returns the data. No account or API key is needed.

Set a limit per payment and per day in your own code before an agent pays by itself. The [x402 tutorial](https://github.com/Ninja-Labs-Devs/injective-x402-tutorial) has a working app.

### 6. Give an agent an identity

[injective-agent-sdk](https://github.com/InjectiveLabs/injective-agent-sdk) registers an agent onchain using ERC-8004, so others can find it in the [registry](https://agents.injective.com/). Its README says to install `@injective/agent-sdk` from npm, but that package wasn't there when checked. Build it from source.

### SDKs

solidml forked Injective's three SDKs for reference. Install and report issues through the originals.

| Language | Original | Reference fork |
|---|---|---|
| TypeScript | [injective-ts](https://github.com/InjectiveLabs/injective-ts) | [solidml/injective-ts](https://github.com/solidml/injective-ts) |
| Python | [sdk-python](https://github.com/InjectiveLabs/sdk-python) | [solidml/sdk-python](https://github.com/solidml/sdk-python) |
| Go | [sdk-go](https://github.com/InjectiveLabs/sdk-go) | [solidml/sdk-go](https://github.com/solidml/sdk-go) |

Two mistakes agents make with `injective-ts`:

- **Wrong chain ID.** `getNetworkInfo().evmChainId` returns Ethereum's ID. Use `EvmChainId.MainnetEvm` or `EvmChainId.TestnetEvm`.
- **Wrong amounts.** Version 1.21 changed decimal scaling for three market messages. Older code can send values 10^18 times too large. Read the [notes](https://github.com/InjectiveLabs/injective-ts/blob/master/packages/sdk-ts/README.md#core-v121-compatibility).

## Checklist before mainnet

- [ ] A person has read every line that will be deployed.
- [ ] Unit, fuzz and invariant tests pass, and analyzer warnings are fixed or explained.
- [ ] Addresses and chain IDs were checked against official docs.
- [ ] It has run on testnet, and the source is verified.
- [ ] The agent's wallet holds only what you can afford to lose.
- [ ] Limits are enforced by a contract or the chain, not a prompt.
- [ ] You can revoke the agent's access, and you've tried it.
- [ ] No key or password is in the repository, a prompt or a log.
