# 🐉 Solana SPL Token + MPL Core NFT Minter

> Mint your own SPL token and an MPL Core NFT (with the **FreezeDelegate** plugin) on Solana Devnet.

---

## 📁 Project Structure

```
solana-spl-mpl-core/
├── src/
│   ├── setup.ts          # Generate wallet + airdrop devnet SOL
│   ├── mintSplToken.ts   # Create & mint an SPL token
│   └── mintNft.ts        # Mint an MPL Core NFT with FreezeDelegate plugin
├── scripts/
│   ├── metadata.json     # Sample NFT metadata (upload before minting in production)
│   └── uploadMetadata.ts # Helper: how to upload metadata to IPFS / Arweave
├── .env.example          # Environment variable template
├── package.json
├── tsconfig.json
└── README.md
```

---

## 🚀 Prerequisites

| Tool        | Version |
|-------------|---------|
| Node.js     | ≥ 18    |
| npm / yarn  | any     |
| TypeScript  | ≥ 5     |

---

## ⚙️ Setup

### 1. Clone & install

```bash
git clone https://github.com/your-username/solana-spl-mpl-core.git
cd solana-spl-mpl-core
npm install
```

### 2. Configure environment

```bash
cp .env.example .env
```

Either paste your existing Base58 private key into `.env`, **or** run the setup script to generate a fresh devnet wallet:

```bash
npx ts-node src/setup.ts
```

This will:
- Generate a new Solana keypair
- Write `PRIVATE_KEY` to `.env`
- Airdrop **2 SOL** from the devnet faucet

> **Manual airdrop** (if the automatic one is rate-limited):  
> https://faucet.solana.com

---

## 🪙 Task 1 — Mint an SPL Token

```bash
npx ts-node src/mintSplToken.ts
```

### What it does

| Step | Action |
|------|--------|
| 1 | Creates a new SPL **Mint account** (9 decimals) |
| 2 | Creates an **Associated Token Account** for the payer |
| 3 | Mints **1,000,000 tokens** to that account |
| 4 | Prints the mint address and Explorer link |

### Sample output

```
🪙  SPL Token Minting
──────────────────────────────────────────────────
👛  Wallet   : 4k3Dyjz...
💰  Balance  : 2 SOL

⏳  Creating mint account …
✅  Mint address : HXtBm8XZbxaTt41uqaKhwUAa6Z1aDGHc9C...

⏳  Getting associated token account …
✅  Token account : 7EqQdE...

⏳  Minting 1,000,000 tokens …
✅  Mint tx  : https://explorer.solana.com/tx/...?cluster=devnet

📊  Mint info:
    Supply    : 1,000,000
    Decimals  : 9
    Authority : 4k3Dyjz...

🎉  SPL Token minted successfully!
```

---

## 🎨 Task 2 — Mint an MPL Core NFT

### Optional: Upload metadata first

Edit `scripts/metadata.json` with your NFT's name, description, and image URL, then upload it to IPFS or Arweave:

```bash
# Option A – NFT.Storage web UI: https://nft.storage
# Option B – Irys CLI
npx @irys/sdk upload scripts/metadata.json --network devnet

# Option C – Arweave via arkb
npx arkb deploy scripts/metadata.json
```

Paste the returned URI into `src/mintNft.ts`:

```ts
const NFT_METADATA = {
  name: "Frost Dragon #001",
  uri: "https://arweave.net/YOUR_ID_HERE",   // ← replace this
};
```

### Run

```bash
npx ts-node src/mintNft.ts
```

### What it does

| Step | Action |
|------|--------|
| 1 | Creates a UMI context from your wallet |
| 2 | Mints an **MPL Core asset** with the **FreezeDelegate plugin** |
| 3 | Fetches the on-chain asset and prints its details |
| 4 | Demonstrates **freeze** → **thaw** lifecycle |

---

## 🔌 MPL Core Plugin Used: `FreezeDelegate`

### What is it?

`FreezeDelegate` is a lifecycle plugin that lets a designated authority **lock** an asset, preventing any transfers until it is explicitly thawed. The authority defaults to the asset owner but can be delegated to any address (e.g., a staking program PDA).

### Why it's powerful

```
Asset owner stakes NFT in a game vault
  └─ Vault calls freezeAsset()   → NFT is locked (cannot be sold/transferred)
  └─ Player finishes quest
  └─ Vault calls thawAsset()     → NFT is unlocked and returned
```

Real-world use cases:
- **Staking** – lock NFTs in a vault while accumulating yield
- **Escrow** – freeze during a P2P trade or auction
- **Game mechanics** – lock an item while it's "equipped" or "on cooldown"
- **Lending protocols** – freeze collateral for the duration of a loan

### How it's used in this project

```ts
plugins: [
  pluginAuthorityPair({
    type: "FreezeDelegate",
    data: { frozen: false }, // starts unfrozen (transferable)
  }),
],
```

```ts
// Freeze (lock transfers)
await freezeAsset(umi, { asset: assetSigner.publicKey, delegate: signer })
  .sendAndConfirm(umi);

// Thaw (restore transfers)
await thawAsset(umi, { asset: assetSigner.publicKey, delegate: signer })
  .sendAndConfirm(umi);
```

---

## 🔗 Key Dependencies

| Package | Purpose |
|---------|---------|
| `@solana/web3.js` | Solana RPC & account primitives |
| `@solana/spl-token` | SPL Token program client |
| `@metaplex-foundation/umi` | Metaplex unified interface |
| `@metaplex-foundation/umi-bundle-defaults` | UMI preset with Solana adapters |
| `@metaplex-foundation/mpl-core` | MPL Core NFT standard |

---

## 🌐 Useful Links

- [Solana Explorer (Devnet)](https://explorer.solana.com/?cluster=devnet)
- [MPL Core Docs](https://developers.metaplex.com/core)
- [MPL Core Plugins Reference](https://developers.metaplex.com/core/plugins)
- [SPL Token Docs](https://spl.solana.com/token)
- [Devnet Faucet](https://faucet.solana.com)

---

## 📝 License

MIT
