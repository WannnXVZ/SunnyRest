# Sepolia Testnet & Pinata IPFS Deployment Guide (`v1.0.0`)

This guide documents how to run **SunnyRest** against **Ethereum Sepolia** (Chain ID `11155111`) and **Pinata IPFS**, matching the team's verified Sepolia deployment.

---

## 1. Prerequisites

1. Complete local dependencies from [`HOW_TO_RUN.md`](HOW_TO_RUN.md) (**Node.js 20+**, **Python 3.11+**).
2. **MetaMask wallet** connected to Ethereum Sepolia with Sepolia test ETH (faucet funds for `0.01 ETH` restoration fee + gas).
3. **Sepolia JSON-RPC URL** (e.g., Alchemy, Infura, or public Sepolia RPC).
4. **Pinata IPFS account & API JWT** from Pinata (`https://app.pinata.cloud/`).
   - **Important:** Never commit `.env` files, private keys, or Pinata JWTs into Git.

---

## 2. Smart Contract Deployment on Sepolia

SunnyRest already includes a verified Sepolia deployment manifest in `contracts/deployments/sepolia.json`:
- **Contract (`ArsipFotoVersi`):** `0x58110f522aF2C7EE7df7d4bA9e4bd9dE693915d3`
- **Chain ID:** `11155111`
- **Deployer:** `0xe8C5AbA3b6c695a882D9e7CeBaaB3E691178b2f8`

To deploy your own fresh instance on Sepolia:

```bash
cd contracts
cp .env.example .env
```

Set inside `contracts/.env`:
```env
SEPOLIA_RPC_URL=https://eth-sepolia.g.alchemy.com/v2/YOUR_KEY
DEPLOYER_PRIVATE_KEY=0xYOUR_TESTNET_PRIVATE_KEY
```

Deploy to Sepolia:
```bash
npx hardhat run scripts/deploy.ts --network sepolia
```

Record the newly deployed contract address in `contracts/deployments/sepolia.json` (and note that historical transactions emitted on an earlier contract address remain on Etherscan under that earlier address; a new contract maintains an independent ERC-721 registry).

---

## 3. Backend AI Configuration for Sepolia On-Chain Payment Gate

Edit `backend/.env`:
```env
CORS_ORIGINS=http://localhost:5173,http://127.0.0.1:5173
PINATA_JWT=YOUR_PINATA_JWT
IPFS_API_URL=
IPFS_GATEWAY=https://gateway.pinata.cloud/ipfs/
VERIFY_ONCHAIN_PAYMENT=true
RPC_URL=https://eth-sepolia.g.alchemy.com/v2/YOUR_KEY
CONTRACT_ADDRESS=0x58110f522aF2C7EE7df7d4bA9e4bd9dE693915d3
```

*(Pinata credentials are kept server-side inside `backend/.env` so `PINATA_JWT` is never exposed to the browser. Replace `CONTRACT_ADDRESS` if you deployed a new contract instance.)*

Start the AI server:
```bash
cd backend
uvicorn app.main:app --host 127.0.0.1 --port 8000
```

When `VERIFY_ONCHAIN_PAYMENT=true`, `POST /enhance` verifies the supplied `request_id` against `ArsipFotoVersi` on Sepolia before running `RealESRGAN_x4plus` restoration.

---

## 4. Frontend Configuration with Sepolia & Pinata

Edit `frontend/.env`:
```env
VITE_API_URL=http://127.0.0.1:8000
VITE_CHAIN_ID=11155111
VITE_CONTRACT_ADDRESS_SEPOLIA=0x58110f522aF2C7EE7df7d4bA9e4bd9dE693915d3
VITE_SEPOLIA_RPC_URL=https://eth-sepolia.g.alchemy.com/v2/YOUR_KEY
VITE_IPFS_GATEWAY=https://gateway.pinata.cloud/ipfs/
```

Start the frontend:
```bash
cd frontend
npm run dev
```

---

## 5. End-to-End Verification Flow Using Synthetic Examples

You can safely test the entire Sepolia + Pinata workflow using the synthetic `CC0 1.0` test assets in `examples/` (`sample_synthetic_building.png`, `sample_synthetic_landscape.png`, `sample_synthetic.png`):

1. **Connect MetaMask** to **Ethereum Sepolia (`11155111`)** in the SunnyRest portal.
2. **Upload & Pin Original**: Select `examples/sample_synthetic_building.png`; the browser computes the local SHA-256 checksum, pins media + metadata JSON to Pinata IPFS, and calls `terbitkanVersi(0, fileHash, cid, tokenURI)` (`CURATOR_ROLE` wallet).
3. **Request Restoration (`0.01 ETH`)**: Call `ajukanRestorasi(parentTokenId)` via MetaMask to obtain `request_id`.
4. **AI Super-Resolution**: Submit the parent photo + `request_id` to `POST /enhance` to produce the 4x restored PNG.
5. **Publish Restored Child Version**: Pin the restored PNG to Pinata IPFS and call `terbitkanVersi(parentTokenId, restoredFileHash, restoredCid, restoredTokenURI)`.
6. **Verify Integrity**: Open the public Verification page using Token ID, SHA-256 hash, or Transaction Hash to confirm parent-child lineage and IPFS/on-chain hash equality.
