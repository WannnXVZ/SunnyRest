# Clean-Machine Installation & Local Execution Guide (`v1.0.0`)

This guide provides step-by-step instructions to install, configure, test, and run **SunnyRest** completely locally on a clean machine without requiring team production accounts or external paid services.

For Ethereum Sepolia testnet deployment and Pinata IPFS pinning, refer to [`SEPOLIA_PINATA_GUIDE.md`](SEPOLIA_PINATA_GUIDE.md).

---

## 1. System Requirements

- **Node.js `20+`** and `npm` *(required by Hardhat `@nomicfoundation/edr` and the Vite React frontend)*
- **Python `3.11+`** and `pip` *(required by `pandas`, `scikit-learn`, and `scikit-image` in `backend/requirements.txt`)*
- **Git**
- *(Optional)* MetaMask browser extension for interactive Web3 testing
- *(Optional)* NVIDIA CUDA GPU for faster `RealESRGAN_x4plus` 4x inference (CPU fallback runs automatically when CUDA is unavailable)

---

## 2. Clone Repository

```bash
git clone https://github.com/WannnXVZ/SunnyRest.git
cd SunnyRest
git checkout v1.0.0
```

---

## 3. Smart Contract Setup & Local Hardhat Node (`contracts/`)

```bash
cd contracts
npm install
npx hardhat test
```

Expected result: **35 passing**.

To start an isolated local EVM network (Chain ID `31337`) and deploy `ArsipFotoVersi.sol`:

1. **Terminal 1 — Start local Hardhat node:**
   ```bash
   cd contracts
   npx hardhat node
   ```
2. **Terminal 2 — Deploy contract locally and save manifest:**
   ```bash
   cd contracts
   npx hardhat run scripts/deploy.ts --network localhost
   ```
   This deploys `ArsipFotoVersi` (default first deterministic address `0x5FbDB2315678afecb367f032d93F642f64180aa3`) and updates `contracts/deployments/localhost.json`.

---

## 4. AI Backend & Model Weights (`backend/`)

### 4.1 Install Python Environment

**Windows (PowerShell):**
```powershell
cd backend
python -m venv .venv
.\.venv\Scripts\Activate.ps1
pip install -r requirements.txt
```

**Linux / macOS:**
```bash
cd backend
python3 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
```

### 4.1b (Optional) Use an NVIDIA GPU (CUDA) for PyTorch

`pip install -r requirements.txt` installs the **CPU-only** PyTorch build on Windows, so classification and 4× super-resolution run on the CPU (`torch.cuda.is_available()` returns `False`). This is enough for every step in this guide. If you have an NVIDIA GPU and want faster inference, replace the CPU build after step 4.1 (with the virtual environment active):

```powershell
pip install torch==2.14.0 torchvision==0.29.0 --index-url https://download.pytorch.org/whl/cu126 --force-reinstall --no-deps
python -c "import torch; print(torch.__version__, torch.cuda.is_available())"
```

The check should print a version ending in `+cu126` and `True`. `cu126` (CUDA 12.6) is an example: choose the build that matches your driver (see `nvidia-smi` and https://pytorch.org/get-started/locally/). If this exact version is not available on the selected index, install the closest available `torch`/`torchvision` pair from that index. `requirements.txt` is not changed by this step, and the released software does not require a GPU.

### 4.2 Model Weights: Super-Resolution vs. Scene Classification

None of the `.pth` model weights are bundled in the repository or release ZIP. The two model families are obtained differently:

- **Super-resolution weight (`RealESRGAN_x4plus.pth`, ~63.9 MiB / 67,040,989 bytes):** Used by `POST /enhance` for 4× upscaling. It is **downloaded separately** from the official `xinntao/Real-ESRGAN` release `v0.1.0` when you run `setup_models.py`.
- **Scene-classification weights (`finetuned_model_3class.pth` and `best_model_3class.pth`):** Used by `POST /predict` (`EfficientNet-B0`, 3 classes: `bangunan`, `lanskap`, `orang`). They are **not distributed** with this release and **cannot be downloaded** by `setup_models.py`. Scene classification requires **retraining locally** before `/predict` can run.

Run the cross-platform setup script to download `RealESRGAN_x4plus.pth` and check which model files are present in `backend/models/` (by file existence and size):

```bash
python setup_models.py
```

On a clean clone, `setup_models.py` downloads `RealESRGAN_x4plus.pth` (`[OK]`) and reports both `finetuned_model_3class.pth` and `best_model_3class.pth` as missing (`[MISS] ... TIDAK DITEMUKAN`), which is expected. Without those classifier checkpoints, `GET /health` reports `"status": "degraded"` (`"classifier_loaded": false`, `"sr_loaded": true`) and `POST /predict` returns `HTTP 503`.

To enable `POST /predict`, retrain the classifier yourself:
1. Manually download the source images listed in `backend/ml/data/manifest.csv` into `backend/ml/data/classification/{train,val}/<class>/` (`bangunan`, `lanskap`, `orang`).
2. Run `python ml/train_cnn.py` from `backend/`. It writes `backend/ml/checkpoints/best_frozen.pth` and `backend/ml/checkpoints/best_finetuned.pth`.
3. Copy (and rename) them into `backend/models/` as `best_model_3class.pth` and `finetuned_model_3class.pth`, **or** point `MODEL_CLASSIFIER_PATH` and `MODEL_CLASSIFIER_FALLBACK_PATH` in `backend/.env` to the generated checkpoint paths.

### 4.3 Configure Environment & Run Backend Tests

```bash
cp .env.example .env
```

Key environment variables in `backend/.env`:
- `CORS_ORIGINS=http://localhost:5173,http://127.0.0.1:5173`
- `IPFS_API_URL=http://127.0.0.1:5001` *(local IPFS Kubo API endpoint; leave `PINATA_JWT` empty for local offline runs)*
- `IPFS_GATEWAY=http://127.0.0.1:8080/ipfs/` *(or `https://gateway.pinata.cloud/ipfs/` when using Pinata)*
- `RPC_URL=http://127.0.0.1:8545`
- `CONTRACT_ADDRESS=0x5FbDB2315678afecb367f032d93F642f64180aa3`
- `VERIFY_ONCHAIN_PAYMENT=false` *(set `false` when testing `/enhance` standalone via `curl`/Swagger without an active on-chain `requestId`; set `true` when paired with Hardhat/Sepolia transactions)*

### Optional: Use a Local IPFS Kubo Node

All IPFS pinning from the portal is routed through the FastAPI backend (`POST /ipfs/pin-file` and `POST /ipfs/pin-json`) using either `PINATA_JWT` or a local Kubo daemon (`IPFS_API_URL`). To store files on a local IPFS node without Pinata credentials or testnet access:

1. Install Kubo (https://docs.ipfs.tech/install/command-line/) and run `ipfs init` once.
2. Start the node in a separate terminal: `ipfs daemon`.
3. In `backend/.env`, set `IPFS_API_URL=http://127.0.0.1:5001` (and keep `PINATA_JWT=` empty), then restart the FastAPI backend.
4. Upload a file from the portal and check that the returned CID resolves on your node, for example with `ipfs cat <CID>` (and set `VITE_IPFS_GATEWAY=http://127.0.0.1:8080/ipfs/` in `frontend/.env` to preview media via your local Kubo gateway).

No Pinata account or testnet access is needed for this mode.

Run the automated backend verification suite:
```bash
pytest tests/test_api.py -v
python tests/test_models.py
```
Expected results: **11 passed** (`test_api.py`; or **14 passed** via `pytest tests -v`) and **3/3 passed** (`test_models.py`).

### 4.4 Start FastAPI Server & Smoke-Test with Synthetic Examples

```bash
uvicorn app.main:app --host 127.0.0.1 --port 8000
```

Verify with the provided synthetic `CC0 1.0` sample images in `examples/` (with `VERIFY_ONCHAIN_PAYMENT=false` for standalone smoke test):

```bash
# Health check (clean release clone: HTTP 200, status="degraded", classifier_loaded=false, sr_loaded=true)
curl http://127.0.0.1:8000/health

# Scene classification (clean release clone without retrained classifier checkpoints: HTTP 503)
curl -X POST "http://127.0.0.1:8000/predict" \
  -F "file=@../examples/sample_synthetic_building.png"

# 4x Super-Resolution (HTTP 200, outputs 512x512 PNG using downloaded RealESRGAN_x4plus.pth)
curl -X POST "http://127.0.0.1:8000/enhance" \
  -F "file=@../examples/sample_synthetic.png" \
  --output restored_sample.png
```

---

## 5. Frontend Web3 Portal (`frontend/`)

```bash
cd frontend
npm install
cp .env.example .env
```

Edit `frontend/.env` for local Hardhat + local Kubo execution:
```env
VITE_API_URL=http://127.0.0.1:8000
VITE_CHAIN_ID=31337
VITE_LOCAL_RPC_URL=http://127.0.0.1:8545
VITE_CONTRACT_ADDRESS_LOCAL=0x5FbDB2315678afecb367f032d93F642f64180aa3
VITE_IPFS_GATEWAY=http://127.0.0.1:8080/ipfs/
```

Run frontend unit tests and production build verification:
```bash
npm test
npm run build
```
Expected result: **9 passed** (`vitest`) and clean Vite bundle in `frontend/dist/`.

Start the development server:
```bash
npm run dev
```
Open `http://127.0.0.1:5173` in your browser. Ensure the Hardhat node (`127.0.0.1:8545`), FastAPI backend (`127.0.0.1:8000`), and local IPFS Kubo daemon (`127.0.0.1:5001`, or `PINATA_JWT` in `backend/.env`) are running to execute the full end-to-end pinning and ERC-721 provenance workflow.
