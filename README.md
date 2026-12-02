# QMS testnet

What you need to run a node on the QMS testnet (chain ID 19480): a reth execution
client and a casimir consensus client, paired over the Engine API as on any post-merge
Ethereum network. This repository is published automatically with each network release;
its contents are regenerated each time.

```
openssl rand -hex 32 > jwt.hex    # shared by the two clients, never by two nodes
docker compose up -d
```

`compose.yaml` runs the client builds the network runs, from `ghcr.io/qmsfinance/qms-testnet/`.

| File in `metadata/` | Use |
|---|---|
| `genesis.json` | reth `--chain` |
| `config.yaml`, `genesis.ssz`, `deposit_contract_block.txt` | casimir `--testnet-dir` |
| `el_boot_nodes.txt` | reth `--bootnodes`, comma-joined |
| `cl_boot_nodes.txt` | casimir `--boot-nodes`, comma-joined |
| `client_tags.txt` | the client builds the network runs: `ghcr.io/qmsfinance/qms-testnet/{reth,casimir-node}:<tag>`, also `:latest` |
| `casimir_flags.txt` (only when present) | extra casimir flags every node must pass |
| `el_genesis_block_hash.txt` | block 0: `eth_getBlockByNumber 0x0` on your node must return it |

Without compose, the same in two commands:

```
reth node --chain metadata/genesis.json --bootnodes <el_boot_nodes> \
  --authrpc.jwtsecret jwt.hex --http
lighthouse beacon_node --testnet-dir metadata --boot-nodes <cl_boot_nodes> \
  --execution-endpoint http://127.0.0.1:8551 --execution-jwt jwt.hex --http
```

The network may be restarted from a new genesis. When that happens this repo gets a new
commit naming the new block 0: replace `metadata/`, wipe both datadirs, and restart.
