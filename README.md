# Builder Playground

[![Goreport status](https://goreportcard.com/badge/github.com/flashbots/builder-playground)](https://goreportcard.com/report/github.com/flashbots/builder-playground)
[![Test status](https://github.com/flashbots/builder-playground/actions/workflows/checks.yaml/badge.svg?branch=main)](https://github.com/flashbots/builder-playground/actions?query=workflow%3A%22Checks%22)

> [!WARNING]
> **Builder Playground is no longer actively maintained.** While it remains stable and works as-is, it will not receive new features. For more advanced features and agentic development support, please use [decker](https://github.com/flashbots/decker) instead.

Builder Playground is a CLI tool for spinning up self-contained Ethereum development networks for end-to-end block building. With a single command, it deploys complete L1 and L2 stacks—including EL and CL nodes, mev-boost, relays, and builder infrastructure. Designed for speed, determinism, and ease of use, it serves as the foundation for testing block-builder software, BuilderNet VM images, and integration tests across chains.

Recipes (e.g. `l1`, `opstack`) assemble opinionated components and pre-baked configs to bring a full blockchain stack online within seconds. This makes it ideal for:

- Developing and testing block-building pipelines
- Validating builder/relay behavior against real consensus flows
- Running repeatable CI and e2e scenarios
- Experimenting with fork configurations and client combinations

## Installation

### Install with script (recommended)

On Linux and macOS, you can install the latest version to `/usr/local/bin` with:

```bash
curl -sSfL https://raw.githubusercontent.com/flashbots/builder-playground/main/install.sh | bash
```

If you need to install a specific version, you can use the `VERSION` env var in the beginning like:
```bash
VERSION=1.2.3 curl -sSfL https://raw.githubusercontent.com/flashbots/builder-playground/main/install.sh | bash
```

### Install from repository

Extend the `PATH` variable with `GOPATH/bin` (or `GOBIN` if set), then clone the repository and do:
```bash
go install .
```

---

These commands install to different directories as mentioned above so make sure to verify with `which builder-playground` to avoid confusion!

## Quick Examples

Run an ERC-4337 bundler against a full L1 devnet. Both layouts predeploy the ERC-4337 v0.6
contracts at genesis and run the bundler in **safe mode**, enforcing the full ERC-7562
validation rules.

**Colocated** — the bundler runs alongside the chain, on the same Docker network:

```bash
# alto (TypeScript, by pimlico)
builder-playground start l1 --bundler alto

# rundler (Rust, by alchemy)
builder-playground start l1 --bundler rundler

# where the bundler is listening
builder-playground port bundler http
```

**External** — the chain runs here and the bundler runs on another machine, so you can
measure, scale or swap it independently:

```bash
# on the playground host: prepare the chain, start no bundler, expose the ports
builder-playground start l1 --bundler external --bind-external
builder-playground port el http     # -> 8545
```

```bash
# on the other machine: point any bundler at the execution client
docker run -e NETWORK=dev -e NODE_HTTP=http://<playground-host>:8545 \
  -e ENABLED_ENTRY_POINTS=v0.6 \
  -e SIGNER_PRIVATE_KEYS=0x47e179ec197488593b187f80a00eb0da91f1b9d0b13f8733639f19c30a34926a \
  -p 3000:3000 alchemyplatform/rundler:v0.11.0 node
```

See [ERC-4337 bundlers](#erc-4337-bundlers) for the predeployed addresses and a full
walkthrough.

## CI / GitHub Actions

Use [`flashbots/builder-playground-action`](https://github.com/flashbots/builder-playground-action) to spin up devnets in your CI pipelines:

```yaml
- name: Start Builder Playground
  uses: flashbots/builder-playground-action@v1
  with:
    recipe: l1

- name: Run tests
  run: |
    # Your tests here
```

You can also use a custom recipe file and pin a specific version:

```yaml
- name: Start Builder Playground
  uses: flashbots/builder-playground-action@v1
  with:
    version: v1.0.0
    recipe: ./configs/my-recipe.yaml
```

See the [builder-playground-action README](https://github.com/flashbots/builder-playground-action) for full documentation.

## Getting started

See the available recipes from the `recipes` command:

```
Base Recipes:
  l1
    Deploy a full L1 stack with mev-boost
    reth, lighthouse-beacon-node, lighthouse-validator-node, mev-boost-relay

... (more base and custom recipes available in the original output)
```

Use the `start` command to deploy a specific recipe:

```bash
$ builder-playground start l1
```

and you can send a test transaction from prefunded accounts by using:

```bash
$ builder-playground test
```

If you need to modify a recipe or build your own, make sure to check out the [custom recipes](docs/custom_recipes.md) documentation!

Base recipes are also runnable with some flags and you can check out the documentation [here](docs/recipes) do find out.

Currently available recipes:

### L1 Recipe

Deploys a complete L1 environment with:

- A beacon node + validator client ([lighthouse](https://github.com/sigp/lighthouse)).
- An execution client ([reth](https://github.com/paradigmxyz/reth)).
- An in-memory [mev-boost-relay](https://github.com/flashbots/mev-boost-relay).

```bash
$ builder-playground start l1 [flags]
```

Flags:

- `--latest-fork`: Enable the latest fork at startup
- `--block-time`: Change the default block time (`12s`), to be provided in duration format (e.g. `--block-time=1s`)
- `--use-reth-for-validation`: Use Reth EL for block validation in mev-boost.
- `--secondary-el`: Host or port to use for a secondary el (enables the internal cl-proxy proxy). Can be a port number (e.g., '8551') in which case the full URL is derived as `http://localhost:<port>` or a complete URL (e.g., `http://remote-host:8551`), use `http://host.docker.internal:<port>` to reach a secondary execution client that runs on your host and not within Docker.
- `--use-native-reth`: Run the Reth EL binary on the host instead of docker (recommended to bind to the Reth DB)
- `--use-separate-mev-boost`: Spins a seperate service for mev-boost in addition with mev-boost-relay
- `--bundler`: Attach an ERC-4337 bundler, either `alto` or `rundler`. See [ERC-4337 bundlers](#erc-4337-bundlers).
- `--bundler-unsafe`: Run the bundler without the ERC-7562 validation rules.

### ERC-4337 bundlers

The `l1` recipe can run an ERC-4337 bundler against the execution client. Both options
run in **safe mode**, enforcing the full ERC-7562 validation rules:

```bash
$ builder-playground start l1 --bundler alto     # https://github.com/pimlicolabs/alto
$ builder-playground start l1 --bundler rundler  # https://github.com/alchemyplatform/rundler
```

A full run, from a fresh devnet to a mined UserOperation:

```bash
# 1. start the devnet with a bundler
$ builder-playground start l1 --bundler rundler

# 2. look up the endpoints (in another shell)
$ builder-playground port bundler http   # bundler JSON-RPC, e.g. 3000
$ builder-playground port el http        # execution client, e.g. 8545

# 3. create an account by calling the factory directly, from a prefunded account
$ cast send 0x9406Cc6185a346906296840746125a0E44976454 \
    "createAccount(address,uint256)" 0xf39Fd6e51aad88F6F4ce6aB8827279cffFb92266 1 \
    --private-key 0xac0974bec39a17e36ba4a6b4d238ff944bacb478cbed5efcae784d7bf4f2ff80 \
    --rpc-url http://localhost:8545

# 4. the bundler is a standard ERC-4337 JSON-RPC endpoint
$ cast rpc eth_supportedEntryPoints --rpc-url http://localhost:3000
["0x5FF137D4b0FDCD49DcA30c7CF57E578a026d2789"]
```

Fund the new account (`cast send <account> --value 1ether ...`), then send
UserOperations from it with any ERC-4337 client.

[`examples/erc4337-send-userops.sh`](examples/erc4337-send-userops.sh) does all of this
for you — it discovers the ports, creates and funds accounts, and sends UserOperations
through whichever bundler is running:

```bash
$ ./examples/erc4337-send-userops.sh 2 2   # 2 accounts, 2 userops each
created account 1/2: 0x9B16cC06c020b3eaA78DD8014D8c32e13E5830Ae
created account 2/2: 0xeb53d6456492594aE62d7765e6128Ce95A79FDF8
sending 2 userop(s) from 0x9B16cC06c020b3eaA78DD8014D8c32e13E5830Ae
  userop 0x26f2a248… success=True tx=0x7343abbd…
...
sent 4, failed 0
```

It needs `curl` and either foundry's `cast` on `PATH` or docker.

#### Running the bundler on another machine

A bundler is a plain RPC client of the execution client: it reads state, submits ordinary
transactions and serves its own JSON-RPC. Nothing in the playground connects back to it,
so unlike `--external-builder` there is no URL to configure. Use `--bundler external` to
predeploy the contracts and expose `debug_traceCall` without starting a bundler, and
`--bind-external` so the other machine can reach the execution client:

```bash
$ builder-playground start l1 --bundler external --bind-external
$ builder-playground port el http
8545
```

Then point the bundler at it from the other host, using any of the [static prefunded
accounts](#static-prefunded-accounts) as its signer:

```bash
$ docker run -e NETWORK=dev -e NODE_HTTP=http://<playground-host>:8545 \
    -e ENABLED_ENTRY_POINTS=v0.6 \
    -e SIGNER_PRIVATE_KEYS=0x47e179ec197488593b187f80a00eb0da91f1b9d0b13f8733639f19c30a34926a \
    -p 3000:3000 alchemyplatform/rundler:v0.11.0 node
```

`--bundler-unsafe` only applies to a bundler the playground runs itself, so combining it
with `--bundler external` is rejected.

This predeploys the ERC-4337 **v0.6** contracts in the L1 genesis, so they are available
at block 0 at their canonical addresses:

| Contract | Address |
| --- | --- |
| EntryPoint v0.6 | `0x5FF137D4b0FDCD49DcA30c7CF57E578a026d2789` |
| SenderCreator v0.6 | `0x7fc98430eAEdbb6070B35B39D798725049088348` |
| SimpleAccountFactory v0.6 | `0x9406Cc6185a346906296840746125a0E44976454` |
| SimpleAccount v0.6 implementation | `0x8ABB13360b87Be5EEb1B98647A016adD927a136c` |
| Deterministic CREATE2 deployer | `0x4e59b44847b379578588920cA78FbF26c0B4956C` |

#### Why EntryPoint v0.6 and not v0.7

The aim is to run **both** bundlers under the full ERC-7562 validation rules. On v0.7
neither one can do that, for a different reason each — but both reasons come from the same
design change. v0.6 keeps `simulateValidation` on the EntryPoint itself, so a bundler
simulates against the real deployed contract. v0.7 moved simulation into a separate
`EntryPointSimulations`, which each bundler has to graft onto the chain itself, and that
grafting is what breaks:

- **rundler** injects `ENTRY_POINT_SIMULATIONS_V0_7_DEPLOYED_BYTECODE` at the EntryPoint
  address with a state override. That is *deployed* bytecode, so its constructor never
  runs and its `senderCreator` immutable is left at zero. `createSender` is then called on
  `0x0000…0000`, returns nothing, and the EntryPoint reports
  `AA13 initCode failed or OOG`.
- **alto** drives simulation through v0.7's `delegateAndRevert`, which by design always
  reverts, carrying the result in `DelegateAndRevert(bool,bytes)`. alto does not have that
  error in its ABI and fails to decode its own reply:
  `Encoded error signature "0x99410554" not found on ABI`. The payload actually decodes to
  `success = true` — the simulation worked; only the decoding failed.

Neither failure is caused by the chain state. Against v0.7, calling `handleOps` directly on
the real EntryPoint runs the whole `SenderCreator -> factory -> CREATE2 -> initialize`
sequence correctly; predeploying the full 52-contract reference environment instead of the
five contracts above changes nothing; and replaying alto's exact call by hand
(`debug_traceCall`, no `gas`, `from: 0x0`) returns a normal `ValidationResult`.

On v0.6 there is no override and no unset immutable, so both bundlers validate against the
real EntryPoint and safe mode works.

The bundler listens on the `bundler` service (`alto` on port 4337, `rundler` on 3000);
`builder-playground` prints its URL on startup, and `builder-playground port bundler http`
looks it up. The bundler signs its own transactions with the last of the [static prefunded
accounts](#static-prefunded-accounts), leaving the first account free for
`builder-playground test` and contender.

Both bundlers run in **safe mode**, which enforces the full ERC-7562 validation rules. This
requires `debug_traceCall`, so `--bundler` also enables the `debug` and `trace` namespaces
on Reth's HTTP endpoint (they are off by default). Pass `--bundler-unsafe` to turn the
validation rules off.

Both bundlers are pinned to versions whose safe mode works against EntryPoint v0.6:
`rundler` v0.11.0 and `alto` **v1.1.0**. Every alto v1.2.x release fails to bundle in safe
mode, either with `Invalid response. simulateCall must revert` (v1.2.0–v1.2.5) or by
replying `0x00…0` (v1.2.6, v1.2.7); v1.1.0 is the last release that works, and it uses the
older camelCase CLI.

Verified by sending signed UserOperations end to end against Reth:

| `eth_sendUserOperation` | alto (safe) | alto + `--bundler-unsafe` | rundler (safe) | rundler + `--bundler-unsafe` |
| --- | --- | --- | --- | --- |
| from an already deployed account | ✓ | ✓ | ✓ | ✓ |
| deploying an account via `initCode` | ✗ | ✗ | ✓ | ✓ |

> [!NOTE]
> **alto cannot deploy accounts through `initCode`.** Its gas estimator binary-searches
> `verificationGasLimit` and gives up around 307k, just below the ~400k that account
> creation needs on this chain, and it substitutes its own estimate even when the caller
> supplies a larger value. This is independent of safe mode — it fails with
> `--bundler-unsafe` too. Create accounts by calling
> `SimpleAccountFactory.createAccount(owner, salt)` directly (a normal transaction), then
> send UserOperations from them; that path works in safe mode on both bundlers. rundler
> handles `initCode` fine.

The predeploys live in `playground/utils/aa-predeploys.json` and are regenerated with
`playground/utils/generate-aa-predeploys.sh`, which deploys pimlico's reference
environment against a throwaway anvil and extracts the v0.6 accounts.

### OpStack Recipe

Deploys an L2 environment with:

- Complete L1 setup (as above minus mev-boost)
- A complete sequencer with op-node, op-geth and op-batcher

```bash
$ builder-playground start opstack [flags]
```

Flags:

- `--external-builder`: URL of an external builder to use (enables rollup-boost)
- `--enable-latest-fork` (int): Enables the latest fork (jovian) at startup (0) or n blocks after genesis.

### Example Commands

Here's a complete example showing how to run the L1 recipe with the latest fork enabled and custom output directory:

```bash
$ builder-playground start l1 --latest-fork --output ~/my-builder-testnet --genesis-delay 15 --log-level debug
```

### Generate transaction flow with contender

builder-playground can generate transaction flow to its nodes with [contender](https://github.com/flashbots/contender). Just pass the `--contender` flag to send spam transactions that fill each block:

```bash
go run main.go start l1 --contender
```

The default contender flags are as follows:

- `--min-balance "10 ether"` -- gives each spammer account 10 ETH.
- `--tps 20` -- sends 20 transactions per second.
- `--forever` -- runs spammer indefinitely.

To add or modify contender flags, use `--contender.arg`:

```bash
# run the builtin erc20 scenario instead of the default "fill block" scenario, at 100 TPS
go run main.go start l1 --contender \
  --contender.arg "--tps 100" \
  --contender.arg "erc20"
```

To read about more contender flag options, see the [contender CLI docs](https://github.com/flashbots/contender/blob/main/docs/cli.md). To see all available flags, [install contender](https://github.com/flashbots/contender/blob/main/docs/installation.md) or [run it in docker](https://github.com/flashbots/contender?tab=readme-ov-file#docker-instructions), and run `contender --help`.

To see what contender is doing internally, check its docker logs:

```bash
docker logs -f $(docker ps | grep contender | cut -d' ' -f1)
```

## Common Options

- `--output` (string): The directory where the chain data and artifacts are stored. Defaults to `$HOME/.local/state/builder-playground/devnet`
- `--detached` (bool): Run the recipes in the background. Defaults to `false`.
- `--genesis-delay` (int): The delay in seconds before the genesis block is created. Defaults to `10` seconds
- `--watchdog` (bool): Enable the watchdog service to monitor the specific chain
- `--dry-run` (bool): Generates the artifacts and manifest but does not deploy anything (also enabled with the `--mise-en-place` flag)
- `--log-level` (string): Log level to use (debug, info, warn, error, fatal). Defaults to `info`.
- `--labels` (key=val): Custom labels to apply to your deployment.
- `--disable-logs` (bool): Disable the logs for the services. Defaults to `false`.
- `--prefunded-accounts` (string, repeated): Fund this account in addition to static prefunded accounts, the input should the account's private key in hexadecimal format prefixed with 0x, the account is added to L1 and to L2 (if present).
- `--contender` (bool): Enable [contender](https://github.com/flashbots/contender) spammer. Required to use other contender flags.
  - `--contender.arg` (string): Pass custom args to the contender CLI.
    Example: `--contender.arg "--tpb 20"`
  - `--contender.target` (string): Change the default target node to spam. On the `l1` recipe, the default is "el", and on `opstack` it's "op-geth".
- `--with-prometheus` (bool); Whether to deploy a Prometheus server and gather metrics. Defaults to `false`.

To stop the playground, press `Ctrl+C`.

### Static Prefunded Accounts

The following addresses are pre-funded on L1 and to L2 (if present), all with a balance of `0x10000000000000000000000 wei` (equivalent to `309485009.8213451 ETH`):

- `0xf39fd6e51aad88f6f4ce6ab8827279cfffb92266` (Private key `0xac0974bec39a17e36ba4a6b4d238ff944bacb478cbed5efcae784d7bf4f2ff80`)
- `0x70997970c51812dc3a010c7d01b50e0d17dc79c8` (Private key `0x59c6995e998f97a5a0044966f0945389dc9e86dae88c7a8412f4603b6b78690d`)
- `0x3c44cdddb6a900fa2b585dd299e03d12fa4293bc` (Private key `0x5de4111afa1a4b94908f83103eb1f1706367c2e68ca870fc3fb9a804cdab365a`)
- `0x90f79bf6eb2c4f870365e785982e1f101e93b906` (Private key `0x7c852118294e51e653712a81e05800f419141751be58f605c371e15141b007a6`)
- `0x15d34aaf54267db7d7c367839aaf71a00a2c6a65` (Private key `0x47e179ec197488593b187f80a00eb0da91f1b9d0b13f8733639f19c30a34926a`)
- `0x9965507d1a55bcc2695c58ba16fb37d819b0a4dc` (Private key `0x8b3a350cf5c34c9194ca85829a2df0ec3153be0318b5e2d3348e872092edffba`)
- `0x976ea74026e726554db657fa54763abd0c3a0aa9` (Private key `0x92db14e403b83dfe3df233f83dfa3a0d7096f21ca9b0d6d6b8d88b2b4ec1564e`)
- `0x14dc79964da2c08b23698b3d3cc7ca32193d9955` (Private key `0x4bbbf85ce3377467afe5d46f804f221813b2bb87f24d81f60f1fcdbf7cbf4356`)
- `0x23618e81e3f5cdf7f54c3d65f7fbc0abf5b21e8f` (Private key `0xdbda1821b80551c9d65939329250298aa3472ba22feea921c0cf5d620ea67b97`)
- `0xa0ee7a142d267c1f36714e4a8f75612f20a79720` (Private key `0x2a871d0798f97d79848a013d4936a73bf4cc922c825d33c1cf7073dff6d409c6`)

## Logs

```bash
$ builder-playground list
session: major-hornet
--------
mev-boost-relay
beacon
el
validator
$ builder-playground logs validator
```

With single session running, the commands are straightforward.

With multiple sessions running, it's easy to navigate:

- listing: `list` -> pick session `major-hornet` -> `list major-hornet` -> see service list
- viewing logs: see service `validator` with `logs major-hornet validator`

## Inspect

Builder-playground supports inspecting the connection of a service to a specific port.

```bash
$ builder-playground debug inspect <service> <port>
```

Example:

```bash
$ builder-playground start opstack
$ builder-playground inspect op-geth authrpc
```

This command starts a `tcpflow` container in the same network interface as the service and captures the traffic to the specified port.

## Port

Look up the host port for a service:

```bash
$ builder-playground port el http
8545
```

Use `--list` to show all available ports:

```bash
$ builder-playground port el --list
authrpc: 8551
http: 8545
metrics: 9091
rpc: 30303
ws: 8546
```

## Validate

Check a recipe for errors before running:

```bash
$ builder-playground validate my-recipe.yaml
```

This validates dependencies, host paths, port conflicts, and service name uniqueness without starting any containers. Useful for catching configuration errors early, especially with custom recipes.

## Stop

Stop local playground sessions and keep all Docker resources (containers/volumes/networks):

```bash
$ builder-playground stop major-hornet # stop with session name
stop: major-hornet
$ builder-playground stop all # or stop all
stop: honest-opossum
stop: sacred-giraffe
```

## Clean

Stop (if not stopped) and clean a session:

```bash
$ builder-playground stop all # or stop all
```

You can also stop specific session:

```bash
$ builder-playground list
honest-opossum
major-hornet
sacred-giraffe
$ builder-playground stop honest-opossum sacred-giraffe
clean: honest-opossum
clean: sacred-giraffe
```

## Metrics

The Builder Playground includes built-in Prometheus metrics collection. When you run any recipe with the `--with-prometheus` flag, the system automatically deploys a Prometheus server and gathers metrics from all services in your deployment.

Prometheus automatically discovers services by looking for a port with the metrics label. You can define a metrics port in your component like this:

```go
WithArgs("--metrics", `0.0.0.0:{{Port "metrics" 9090}}`)
```

By default, Prometheus scrapes the `/metrics` path, but services can override this by specifying a custom path with `WithLabel("metrics_path", "/custom/path")`. All configured services are automatically registered as scrape targets.

### Usage

Enable Prometheus for any recipe:

```bash
$ builder-playground start l1 --with-prometheus
$ builder-playground start opstack --with-prometheus
```

## Design Philosophy

The Builder Playground is focused exclusively on block building testing and development. Unlike general-purpose tools like Kurtosis that support any Ethereum setup, we take an opinionated approach optimized for block building workflows.

We deliberately limit configuration options and client diversity to keep the tool simple and maintainable. This focused approach allows us to provide a smooth developer experience for block building testing scenarios while keeping the codebase simple and maintainable.

This means we make specific choices:

- Fixed client implementations (Lighthouse, Reth)
- Recipe-based rather than modular configurations
- Pre-backed configurations

For use cases outside our scope, consider using a more general-purpose tool like Kurtosis.
