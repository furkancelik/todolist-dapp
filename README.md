# todolist-dapp

**English** · [Türkçe](README.tr.md)

Frontend for an on-chain to-do list on Ethereum Sepolia — Next.js, ethers.js, MetaMask.

> **Status:** Archived. Experiment from 2024, kept for reference; no longer maintained.

I wrote this in March 2024. Tasks are stored in a smart contract on Sepolia; the page connects MetaMask, switches it to Sepolia, loads the tasks with `getTasks()` and updates the list from contract events instead of reloading. The UI text is in Turkish.

**The contract source is not in this repo.** Only its address and ABI are in `src/utils/contractInfo.js`. The contract at `0x1132e127eA13a1B679FDEC2E0DfF61CBBCf06CdF` is still on Sepolia (checked in December 2026); its functions are `createTask`, `editContent`, `toggleCompleted`, `getTask` and `getTasks`, and its events `TaskCreated`, `TaskContentEdited` and `TaskStatusToggled`.

## Features

- Connect MetaMask; switches to Sepolia or adds it
- Add a task, edit its text, mark it done or not done
- Filter: to do / done / all
- The list updates from contract events (`useContractEvent` hook), only for the connected address

## Branches

- `main` — the Sepolia version described here.
- `quai` — the same frontend ported to Quai Network's Colosseum testnet with the Pelagus wallet (`quais` 0.1, `quais-polling` to wait for receipts). Its live preview on Netlify and the Colosseum RPC endpoints are no longer online.

## Tech stack

- Next.js 14.1.3 (App Router), React 18
- ethers 6.11
- Tailwind CSS 3.3

## Project structure

```text
src/app/page.js                 task list, filters and input
src/context/EthereumContext.js  wallet connection and network switch
src/hooks/useContractEvent.js   subscribes to contract events
src/components/                 Header (network status and switch), Item (edit), CheckBox (toggle), Button, Loading
src/utils/contractInfo.js       contract address and ABI
next.config.mjs                 network settings (Sepolia; a local Ganache block is commented out)
```

## Running locally

```bash
npm install
npm run dev
```

Open http://localhost:3000 in a browser with MetaMask; adding or changing tasks needs a little Sepolia ETH for gas.

> Written for Next.js 14 and ethers 6 in 2024; it will likely need updates to run on current versions.

## Related projects

- [quai-dapp-boilerplate](https://github.com/furkancelik/quai-dapp-boilerplate) — Quai Network starter I made two months later
- [gmover-dapps](https://github.com/furkancelik/gmover-dapps) — later and larger dApp built on the same wallet context and event hook
