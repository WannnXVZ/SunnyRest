# SunnyRest `v1.0.0` Release Notes

**Release Date:** 2026-12-15
**Tag Target:** `v1.0.0`
**License:** MIT License (source code), CC BY 4.0 (documentation & experiment logs), CC0 1.0 (bundled synthetic samples)

---

## Summary

`v1.0.0` marks the clean archival software release of **SunnyRest**, prepared for reproducible local execution, **Ethereum Sepolia + Pinata IPFS** deployment, **Zenodo** archival deposit, and **Journal of Open Research Software (JORS)** submission.

---

## Core Modules Included

1. **Smart Contract (`contracts/contracts/ArsipFotoVersi.sol`)**
   - ERC-721 version registry (`ERC721URIStorage` + `AccessControl` + `ReentrancyGuard`).
   - Immutable parent-child version linking (`parentId = 0` for root originals, `parentId > 0` for restored derivatives).
   - On-chain `bytes32 fileHash` duplicate prevention, curator role enforcement (`CURATOR_ROLE`), and `0.01 ETH` restoration fee workflow (`ajukanRestorasi`) with automatic refund & owner withdrawal.
   - Deployed & manifest-recorded on Hardhat Localhost (`31337`) and Ethereum Sepolia (`0x58110f522aF2C7EE7df7d4bA9e4bd9dE693915d3`, Chain ID `11155111`).

2. **AI Backend (`backend/`)**
   - FastAPI inference API exposing `GET /health`, `POST /predict` (`EfficientNet-B0` 3-class archival classifier: `bangunan`, `lanskap`, `orang`), and `POST /enhance` (`RealESRGAN_x4plus` 4x upscaling with SHA-256 and timing headers).
   - Optional on-chain payment gate (`VERIFY_ONCHAIN_PAYMENT`) verifying `request_id` on `ArsipFotoVersi`.
   - Reproducible training/evaluation scripts (`backend/ml/`) and verbatim experimental logs (`backend/experiments/*.json`).

3. **Web3 Portal (`frontend/`)**
   - React 18.3.1 + TypeScript + Vite Web3 interface with MetaMask wallet integration (`ethers` v6), Sepolia/Hardhat network switching, client-side SHA-256 hashing, IPFS pinning via backend proxy (`Pinata` or local `Kubo` node), curator minting, and public token/hash verification.

---

## Release Cleanliness, Licensing & Reproducibility Changes

- **Clean Asset Distribution:** Removed all third-party dataset binaries (`backend/ml/data/raw/`, `backend/ml/data/classification/`) and non-synthetic sample images from Git tracking (`git rm`). Replaced `examples/` strictly with programmatic synthetic PNG files (`CC0 1.0`) and a synthetic 4x `RealESRGAN_x4plus` output (`examples/output_sr/sample_synthetic_sr.png`).
- **Complete Provenance Manifests Preserved:** Retained `backend/ml/data/manifest.csv`, `backend/ml/features.csv`, and per-file attribution in `ATTRIBUTION.md`, plus upstream re-download instructions in `backend/ml/data/README.md`.
- **Removed Build/Report Artifacts from Git:** Untracked generated `contracts/typechain-types/` and `contracts/reports/coverage/` while preserving `contracts/reports/audit.md` and `contracts/reports/gas-report.txt`.
- **Standardized English Documentation & Minimum Versions:** Updated `README.md`, `HOW_TO_RUN.md`, `SEPOLIA_PINATA_GUIDE.md`, `ATTRIBUTION.md`, `examples/README.md`, and `.zenodo.json`, locking minimum runtime requirements to **Node.js `20+`** and **Python `3.11+`**.
- **Synchronized Evidence Logs:** Updated `docs/evidence/log_uji_integrasi.md` and `docs/evidence/matriks_bukti_m1_m16.md` with verified automated test counts across contracts, backend, and frontend.

---

## Verified Test Results (`v1.0.0`)

- **Smart Contracts (`npx hardhat test`):** `35 passing`
- **Backend API (`pytest tests/test_api.py -v`):** `11 passed` (`14 passed` across `pytest tests -v`)
- **Backend Model Pipeline (`python tests/test_models.py`):** `3/3 passed`
- **Frontend Unit & Build (`npm test && npm run build`):** `9 passed` + clean Vite production bundle
