# Synthetic Example Assets (`examples/`) — SunnyRest

All sample files in this directory are **programmatically generated synthetic PNG images (`CC0 1.0`)** created solely for local offline verification, API smoke testing (`/predict` and `/enhance`), and reproduction without any third-party copyright or non-commercial restrictions.

> **Release Distribution Policy (`v1.0.0`):**
> No third-party photograph binaries from `DIV2K`, `COCO`, `Wikimedia Commons`, or `Intel Image Classification` are distributed in this folder or in the Zenodo software archive.

## File Inventory

| Path | Resolution | Description | License | Intended Endpoint |
| :--- | :---: | :--- | :---: | :--- |
| `examples/sample_synthetic.png` | `128x128` | Geometric synthetic texture/building test input | CC0 1.0 | `POST /enhance` & `POST /predict` |
| `examples/sample_synthetic_building.png` | `256x256` | Geometric synthetic architectural facade (roof, windows, door) | CC0 1.0 | `POST /predict` & `POST /enhance` |
| `examples/sample_synthetic_landscape.png` | `256x256` | Geometric synthetic mountain/horizon/water scene | CC0 1.0 | `POST /predict` & `POST /enhance` |
| `examples/output_sr/sample_synthetic_sr.png` | `512x512` | Actual 4x super-resolution output from `RealESRGAN_x4plus.pth` on `sample_synthetic.png` | CC0 1.0 | Reference output verification |

## Quick Smoke Test (`backend/`)

Start the FastAPI backend (`VERIFY_ONCHAIN_PAYMENT=false` in `backend/.env` for local offline testing without Hardhat/Sepolia):

```bash
curl -X POST "http://127.0.0.1:8000/predict" \
  -F "file=@../examples/sample_synthetic_building.png"

curl -X POST "http://127.0.0.1:8000/enhance" \
  -F "file=@../examples/sample_synthetic.png" \
  --output restored_synthetic.png
```
