# SunnyRest: AI-Assisted Photo Archive Versioning and On-Chain Integrity Platform

**SunnyRest** is an open-source archival preservation platform that combines **deep learning photo analysis and restoration** with **Ethereum ERC-721 version provenance** and **IPFS content-addressed storage**. Designed for historical and cultural photo collections, SunnyRest enables archivists and applicants to record immutable version trees (`parentId`) linking original digitized photographs to restored derivatives while preventing duplicate registrations via on-chain SHA-256 hash verification.

---

## Key Capabilities

1. **AI Scene Classification (`EfficientNet-B0`)**: Classifies archival photographs into 3 archival categories (`bangunan` / building, `lanskap` / landscape, `orang` / person) and exposes confidence scores via FastAPI (`POST /predict`).
2. **4x Neural Super-Resolution (`RealESRGAN_x4plus`)**: Upscales degraded images 4x on GPU (CUDA) or CPU (`POST /enhance`), returning binary PNG output alongside SHA-256 and timing metadata headers, with optional on-chain restoration payment verification (`VERIFY_ONCHAIN_PAYMENT`).
3. **ERC-721 Version Provenance (`ArsipFotoVersi.sol`)**:
   - Registers root photographs (`parentId = 0`) and restored derivative tokens (`parentId > 0`) as immutable ERC-721 tokens (`ERC721URIStorage` + OpenZeppelin `AccessControl`).
   - Enforces duplicate prevention on `fileHash` (`bytes32`), stores IPFS `cid` and SHA-256 checksum per version, emits audit events, and handles curator-gated minting (`CURATOR_ROLE`).
   - Supports on-chain restoration fee requests (`ajukanRestorasi`, `0.01 ETH`) with excess refund and owner withdrawal protected by `ReentrancyGuard`.
4. **Web3 Archive Portal (`React 18` + `TypeScript`)**: Wallet connection (`ethers` v6 + MetaMask), Sepolia/Hardhat network synchronization, restoration fee submission, curator publishing, IPFS metadata pinning via backend proxy (`Pinata` or local `Kubo` node), and public verification portal.

---

## Repository Structure

```text
SunnyRest/
├── contracts/               # Solidity smart contract (contracts/ArsipFotoVersi.sol), Hardhat tests, deployments
├── backend/                 # FastAPI service, setup_models.py, backend/ml/train_cnn.py & features.csv, experiment logs
├── frontend/                # React 18.3.1 + TypeScript + Vite Web3 portal & Vitest suite
├── examples/                # Pure programmatic synthetic PNG samples (CC0 1.0) + sample 4x SR output
├── docs/                    # Architecture evidence logs & integration checklist
├── README.md                # Project overview & reproduction summary
├── HOW_TO_RUN.md            # Step-by-step installation & local offline execution guide
├── SEPOLIA_PINATA_GUIDE.md  # Ethereum Sepolia + Pinata IPFS deployment & verification guide
├── ATTRIBUTION.md           # Software, model weight, synthetic asset, and dataset source attributions
├── RELEASE_NOTES.md         # Release notes for v1.0.0
├── .zenodo.json             # Zenodo archive metadata
└── LICENSE                  # MIT License
```

---

## Prerequisites

- **Node.js `20+`** (required by Hardhat EDR runtime and Vite frontend)
- **Python `3.11+`** (required by `pandas`, `scikit-learn`, and `scikit-image` dependencies in `backend/requirements.txt`)
- **Git**

---

## Quick Start

Follow the full clean-machine setup in [**`HOW_TO_RUN.md`**](HOW_TO_RUN.md):

1. **Smart Contract & Tests (`contracts/`)**:
   ```bash
   cd contracts
   npm install
   npx hardhat test
   ```
2. **AI Backend & Model Weights (`backend/`)**:
   ```bash
   cd backend
   python -m venv .venv
   # Activate virtual environment, then:
   pip install -r requirements.txt
   python setup_models.py
   ```
   Copy `backend/.env.example` to `backend/.env` and start FastAPI:
   ```bash
   uvicorn app.main:app --host 127.0.0.1 --port 8000
   ```
3. **Frontend Portal (`frontend/`)**:
   ```bash
   cd frontend
   npm install
   cp .env.example .env
   npm run dev
   ```

For public testnet deployment using **Ethereum Sepolia** and **Pinata IPFS**, see [**`SEPOLIA_PINATA_GUIDE.md`**](SEPOLIA_PINATA_GUIDE.md).

---

## Model Performance & Experimental Summary

All experimental logs are stored verbatim in `backend/experiments/`:

### 1. Scene Classification (48 Test Images across 3 Classes)

| Model | Accuracy | Macro-F1 | Notes |
| :--- | :---: | :---: | :--- |
| `KNN (k=5)` (HSV + GLCM features) | 0.4792 (47.92%) | 0.4517 | Classical baseline (`baseline_results.json`) |
| `SVM (RBF, C=10)` (HSV + GLCM features) | 0.5000 (50.00%) | 0.5016 | Classical baseline (`baseline_results.json`) |
| `EfficientNet-B0` (Frozen backbone) | 0.9792 (97.92%) | 0.9804 | 1 error (`kitlv_bangunan_03.jpg`) (`cnn_frozen_eval_results.json`) |
| `EfficientNet-B0` (Fine-tuned) | **0.9792 (97.92%)** | **0.9804** | Selected checkpoint (`finetuned_model_3class.pth`) |

### 2. Super-Resolution Benchmark (`sr_eval_results.json`)

Evaluated on 2 DIV2K validation images (`0003.png` `510x339 -> 2040x1356`, `0006.png` `339x510 -> 1356x2040`; external DIV2K files are excluded from release archives):

| Image | Method | PSNR (dB) | SSIM | Inference Time (s) |
| :--- | :--- | :---: | :---: | :---: |
| `0003.png` | Bicubic 4x | 23.30 | 0.9474 | 0.0011 |
| `0003.png` | `RealESRGAN_x4plus` | 21.69 | 0.9351 | 1.9885 |
| `0006.png` | Bicubic 4x | 30.79 | 0.9875 | 0.0005 |
| `0006.png` | `RealESRGAN_x4plus` | 28.93 | 0.9856 | 2.0955 |

*(GAN-based perceptual sharpening prioritizes edge detail and visual crispness over pixel-wise L2 smoothness, explaining lower PSNR/SSIM relative to Bicubic interpolation.)*

---

## Automated Verification Suite

Verified cleanly on release `v1.0.0`:

| Component | Command | Result |
| :--- | :--- | :--- |
| **Smart Contract** | `cd contracts && npx hardhat test` | **35 passing** |
| **Backend API** | `cd backend && pytest tests/test_api.py -v` | **11 passed** (`14 passed` across `pytest tests -v`) |
| **Backend Models** | `cd backend && python tests/test_models.py` | **3/3 passed** |
| **Frontend Unit & Build** | `cd frontend && npm test && npm run build` | **9 passed** (`vitest`) + clean Vite build |

---

## Licensing & Attribution

- **Source Code**: [MIT License](LICENSE)
- **Documentation & Experimental Reports**: CC BY 4.0
- **`RealESRGAN_x4plus.pth` Weights**: BSD-3-Clause (`xinntao/Real-ESRGAN`, downloaded via `setup_models.py`)
- **`examples/` Synthetic PNGs**: CC0 1.0
- **Third-Party Dataset Redistribution**: Raw third-party dataset binaries (`intel_image`, `arsip_commons`, `coco_person`, `DIV2K`) are excluded from `v1.0.0` source/Zenodo packages; full source URLs, creators, and license metadata remain documented in [`ATTRIBUTION.md`](ATTRIBUTION.md) and [`backend/ml/data/README.md`](backend/ml/data/README.md).

---

## Authors

- **Muhammad Arief Irawan** — Smart Contract, Web3 Frontend & System Architecture
- **Hanafi Purnama Yudi** — AI Classification & Super-Resolution Modules (`EfficientNet-B0`, `Real-ESRGAN`)
- **Haikal Alie Rhanditya** — Blockchain Integration, Testing & Documentation

Informatics Engineering, Politeknik Negeri Samarinda (2026).
