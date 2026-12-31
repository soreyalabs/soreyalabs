<p align="center">
  <a href="https://soreya.run"><img src=".github/assets/banner.png" alt="SOREYA. Compute, intelligence and chain data on X Layer." width="100%"></a>
</p>

<p align="center">
  <a href="https://soreya.run"><img src="https://img.shields.io/badge/App-soreya.run-55E6A5?style=flat-square&labelColor=171717" alt="App: soreya.run"></a>
  <a href="https://github.com/soreyalabs/soreya-docs"><img src="https://img.shields.io/badge/Docs-read-55E6A5?style=flat-square&labelColor=171717" alt="Documentation"></a>
  <a href="https://x.com/soreyarun"><img src="https://img.shields.io/badge/X-@soreyarun-F5F5F5?style=flat-square&labelColor=171717" alt="X: @soreyarun"></a>
</p>

**$SORE contract address on X Layer**

```
0xBE8BD43cF1258C0Eb0fFB162c68c2De209434d9f
```

SOREYA rents real GPUs, runs AI models and reads X Layer, paid from one USDC balance. This account holds the application and the parts of it that work on their own.

## Repositories

| | What it is | Start here if you want to |
|---|---|---|
| [**soreya-app**](https://github.com/soreyalabs/soreya-app) | The application behind [soreya.run](https://soreya.run) | See how it all fits together |
| [**soreya-indexer**](https://github.com/soreyalabs/soreya-indexer) | ERC-20 index and token and wallet readers | Read X Layer without a paid API |
| [**soreya-intelligence**](https://github.com/soreyalabs/soreya-intelligence) | Analyst, model comparison and transaction agent | Get AI answers that cite the chain |
| [**soreya-compute**](https://github.com/soreyalabs/soreya-compute) | GPU templates, boot script and billing maths | Run workloads on rented GPUs |
| [**soreya-docs**](https://github.com/soreyalabs/soreya-docs) | Guides, architecture and API reference | Use SOREYA or learn how it works |

```mermaid
flowchart LR
    APP[soreya-app]
    IDX[soreya-indexer]
    INT[soreya-intelligence]
    CMP[soreya-compute]
    X[(X Layer)]
    INT -- reads through --> IDX --> X
    CMP --> G[Rented GPUs]
    INT --> M[Claude models]
    APP -. source of .-> IDX
    APP -. source of .-> INT
    APP -. source of .-> CMP
```

## Try something

```bash
git clone https://github.com/soreyalabs/soreya-indexer
cd soreya-indexer && npm install
npx soreya-indexer token 0xBE8BD43cF1258C0Eb0fFB162c68c2De209434d9f
```

That prints a full report on $SORE, straight from the chain. No key or account needed.

[soreya.run](https://soreya.run) · [x.com/soreyarun](https://x.com/soreyarun)
