# 🌟 Stellar Crowdfund - Yellow Belt

A decentralized crowdfunding dApp built on Stellar Testnet with Soroban smart contracts.

## 🚀 Features

- Multi-wallet support (Freighter, Lobstr, xBull)
- Real-time campaign progress bar
- Soroban smart contract on testnet
- Transaction status tracking (pending/success/failed)
- 3 error types handled: wallet not found, rejected, insufficient balance
- Donate XLM directly to contract

## 📋 Contract Info

- **Contract ID:** `CD4MOEQACRT2FJHAHCR52VTZ243FXBUFJ3IIQ4D6G5HAXXENMR5BMI3L`
- **Network:** Stellar Testnet
- **Deploy TX:** `cab457486ce256c3b54ddeb385d77dfed6e179c331b0743937b419b9883ed820`

## 🛠️ Tech Stack

- React + Vite
- Soroban SDK (Rust)
- @stellar/stellar-sdk
- @stellar/freighter-api
- Stellar Testnet (Horizon + Soroban RPC)

## ⚙️ Setup Instructions

### Prerequisites
- Node.js (v18+)
- Rust + Cargo
- Stellar CLI
- Freighter Wallet browser extension

### Frontend Setup

```bash
cd frontend
npm install
npm run dev
```

Open `http://localhost:5173`

### Smart Contract Setup

```bash
cd crowdfund-contract
stellar contract build
stellar contract deploy \
  --wasm target/wasm32v1-none/release/hello_world.wasm \
  --source deployer \
  --network testnet
```

### Contract Functions

- `initialize(owner, goal, deadline)` - Initialize campaign
- `donate(donor, amount)` - Donate XLM (in stroops)
- `get_state()` - Get campaign state
- `is_goal_reached()` - Check if goal is met

## 📸 Screenshots

### Wallet Options
![Wallet Modal](./screenshots/wallet-modal.png)

### Donation Successful
![Donation Success](./screenshots/donation-success.png)

## Built For

[Stellar Yellow Belt Challenge](https://risein.com) 🟡