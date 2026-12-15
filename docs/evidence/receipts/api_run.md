# Real FastAPI `/health`, `/predict`, and `/enhance` Execution Log (`INT-01` API Path)

- **Execution Timestamp:** `2026-12-15T04:45:58Z` (`2026-12-15 12:45:58 +08:00`)
- **Executor:** `otomatis (script/pytest)` — live Uvicorn server (`http://127.0.0.1:8009`)
- **Active Checkpoints (`python backend/setup_models.py`):**
  - `finetuned_model_3class.pth` (`15.6 MB`)
  - `best_model_3class.pth` (`15.6 MB`)
  - `RealESRGAN_x4plus.pth` (`63.9 MB`)
- **Note on Payment Gate:** `VERIFY_ONCHAIN_PAYMENT=false` was set in the Uvicorn process environment so `/enhance` could be benchmarked standalone via HTTP without an active RPC `request_id`; UI MetaMask click-through is **belum dieksekusi**.

---

## 1. `GET /health`

- **HTTP Status:** `200 OK`
- **Client Round-Trip Latency:** `32.86 ms`
- **Response Headers:**
  - `date`: `Tue, 15 Dec 2026 04:45:58 GMT`
  - `server`: `uvicorn`
  - `content-length`: `100`
  - `content-type`: `application/json`
  - `vary`: `Origin`
- **Response Body:**
  ```json
  {"status":"ok","model_loaded":true,"classifier_loaded":true,"sr_loaded":true,"ipfs_configured":true}
  ```

---

## 2. `POST /predict` (`examples/sample_synthetic_building.png`)

- **Input File:** `examples/sample_synthetic_building.png` (`256x256` PNG, `CC0 1.0`)
- **HTTP Status:** `200 OK`
- **Client Round-Trip Latency:** `845.4 ms`
- **Response Headers:**
  - `date`: `Tue, 15 Dec 2026 04:45:58 GMT`
  - `server`: `uvicorn`
  - `content-length`: `192`
  - `content-type`: `application/json`
  - `vary`: `Origin`
- **Response Body:**
  ```json
  {
    "label": "bangunan",
    "confidence": 0.7958434820175171,
    "scores": {
      "bangunan": 0.7958434820175171,
      "lanskap": 0.07634878158569336,
      "orang": 0.12780775129795074
    },
    "model_version": "finetuned_model_3class"
  }
  ```

---

## 3. `POST /enhance` (`examples/sample_synthetic.png`)

- **Input File:** `examples/sample_synthetic.png` (`128x128` PNG, `CC0 1.0`)
- **HTTP Status:** `200 OK`
- **Client Round-Trip Latency:** `758.22 ms`
- **Server Inference Time (`X-Inference-Time-MS`):** `493.26 ms`
- **Response Headers:**
  - `date`: `Tue, 15 Dec 2026 04:45:58 GMT`
  - `server`: `uvicorn`
  - `x-method`: `Real-ESRGAN`
  - `x-model-version`: `x4plus`
  - `x-scale`: `4`
  - `x-inference-time-ms`: `493.26`
  - `x-payment-verified`: `false`
  - `content-type`: `image/png`
  - `vary`: `Origin`
  - `Transfer-Encoding`: `chunked`
- **Output Verification:** `217,029` bytes, `512 x 512` px PNG, SHA-256 `9f44c619c44bb9215562dc3f685fcb5b42415b36454a983a6cd7f0a04923d103`
