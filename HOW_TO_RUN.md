# Panduan Menjalankan SunnyRest dari Mesin Bersih (`HOW_TO_RUN.md`)

Panduan ini disusun agar peninjau (*reviewer*) dapat memasang, menjalankan, dan menguji **SunnyRest** sepenuhnya secara **100% lokal di mesin bersih**, **tanpa** memerlukan akun Pinata, RPC/kontrak Sepolia milik tim, maupun data rahasia (`.env` produksi).

> Jika Anda ingin menjalankan aplikasi pada testnet **Ethereum Sepolia (`11155111`)** menggunakan **Pinata Cloud (`PINATA_JWT`)**, lihat panduan terpisah di **[SEPOLIA_PINATA_GUIDE.md](SEPOLIA_PINATA_GUIDE.md)**.

> Semua perintah di bawah mengasumsikan direktori kerja awal berada di root repositori `SunnyRest/`.

---

## 0. Prasyarat Sistem

- **Git**
- **Python 3.11+** (teruji di `3.11.9`) dengan `pip` dan `venv`
- **Node.js 20+** & **npm** (teruji di `v26.13.0` / `npm 11.20.0`)
- *(Opsional untuk uji UI penuh di browser)*: Ekstensi **MetaMask** dan/atau node **IPFS Kubo** lokal (`ipfs daemon`) jika ingin menguji pinning IPFS end-to-end tanpa akun Pinata.

Contoh berkas uji aman publik (CC0 & PNG sintetis) sudah tersedia di folder **`examples/`**:
- `examples/sample_building_cc0.jpg` (`CC0 / Kaggle Open Data`)
- `examples/sample_landscape_cc0.jpg` (`CC0 / Kaggle Open Data`)
- `examples/sample_synthetic.png` (PNG sintetis `128×128`, `CC0 1.0`)

Untuk membuat citra PNG sintetis baru secara instan dengan satu baris perintah:
```powershell
python -c "from PIL import Image; Image.new('RGB', (128, 128), (110, 145, 180)).save('sample_test.png'); print('Created sample_test.png')"
```

---

## 1. Setup Lingkungan & Dependensi (Sekali Saja)

### 1.1 Backend Python & Bobot Model AI
```powershell
python -m venv .venv
.\.venv\Scripts\Activate.ps1        # Linux/macOS: source .venv/bin/activate
pip install -r backend/requirements.txt
```

File bobot `.pth` tidak dilacak di Git (`.gitignore`). Siapkan bobot di `backend/models/`:
```powershell
python backend/setup_models.py
```
- `setup_models.py` otomatis mengunduh **`RealESRGAN_x4plus.pth`** (`67,040,989` byte, SHA-256: `4fa0d38905f75ac06eb49a7951b426670021be3018265fd191d2125df9d682f1`) dari rilis resmi `xinntao/Real-ESRGAN`.
- Untuk menghasilkan bobot klasifikasi **`finetuned_model_3class.pth`** dan **`best_model_3class.pth`** secara lokal dari dataset berlisensi `backend/ml/data/` (yang sudah bebas DIV2K):
  ```powershell
  cd backend
  python ml/train_cnn.py
  cd ..
  ```

### 1.2 Smart Contract & Frontend
```powershell
cd contracts
npm ci
cd ..\frontend
npm ci
cd ..
```
*(Di Linux/macOS gunakan `cd ../frontend` dan `cd ..`.)*

---

## 2. Reproduksi Seluruh Tes Otomatis (Cocok Angka Naskah)

Seluruh pengujian otomatis berikut berjalan **100% luring / lokal** tanpa akun Pinata maupun jaringan eksternal:

1. **Smart Contract (`contracts/` — target `35/35 passing`):**
   ```powershell
   cd contracts
   npx hardhat test
   cd ..
   ```
   *(Opsional untuk laporan cakupan: `npx hardhat coverage` -> target `100%` Stmts/Funcs/Lines, `98.39%` Branches).*

2. **Backend API & Model (`backend/` — target `9/9 passed` & `3/3 passed`):**
   ```powershell
   cd backend
   python -m pytest tests/test_api.py -v
   python tests/test_models.py
   cd ..
   ```
   *(Catatan: `tests/test_models.py` membutuhkan file `.pth` pada `backend/models/` dari Langkah 1.1; `tests/test_api.py` lulus tanpa kredensial Pinata/Sepolia karena menguji mock & kontrak API langsung).*

3. **Frontend (`frontend/` — target `7/7 passed` + build):**
   ```powershell
   cd frontend
   npm test
   npm run build
   cd ..
   ```

---

## 3. Skenario A — Uji Layanan AI 100% Lokal (Tanpa Blockchain & Tanpa Pinata)

Gunakan skenario ini untuk memverifikasi endpoint `/health`, klasifikasi `/predict`, dan *super-resolution* `/enhance` secara lokal.

### Terminal 1 — Jalankan FastAPI Backend
Pastikan verifikasi pembayaran on-chain dimatikan (`VERIFY_ONCHAIN_PAYMENT=false`):
```powershell
cd backend
$env:VERIFY_ONCHAIN_PAYMENT="false"
uvicorn app.main:app --host 127.0.0.1 --port 8000
```
*(Linux/macOS: `VERIFY_ONCHAIN_PAYMENT=false uvicorn app.main:app --host 127.0.0.1 --port 8000`)*

> **Alternatif Tanpa Bobot `.pth`:** Jika hanya ingin menguji skema API & integrasi ringan tanpa mengunduh/melatih `.pth`, jalankan server simulasi:
> `uvicorn dev.mock_ai:app --host 127.0.0.1 --port 8000` (di dalam folder `backend/`).

### Terminal 2 — Uji Endpoint dengan Berkas Contoh CC0 & Sintetis
Dari root repositori `SunnyRest/`:

1. **Cek Kesiapan (`/health`):**
   ```powershell
   curl.exe -s http://127.0.0.1:8000/health
   ```
   Ekspektasi: `{"status":"ok","model_loaded":true,"classifier_loaded":true,"sr_loaded":true,...}`.

2. **Uji Klasifikasi Adegan (`POST /predict`) dengan Sampel CC0:**
   ```powershell
   curl.exe -s -X POST http://127.0.0.1:8000/predict -F "file=@examples/sample_building_cc0.jpg"
   ```
   Ekspektasi: JSON `{"label":"bangunan","confidence":...,"scores":{...},"model_version":...}`.

3. **Uji Restorasi 4× (`POST /enhance`) dengan Citra Sintetis (`CC0 1.0`):**
   ```powershell
   curl.exe -D - -X POST http://127.0.0.1:8000/enhance -F "file=@examples/sample_synthetic.png" -F "scale=4" -o restored_synthetic_x4.png
   ```
   Ekspektasi: HTTP `200 OK`, `Content-Type: image/png`, header `X-Method`, `X-Scale: 4`, dan berkas keluaran `restored_synthetic_x4.png` berdimensi `512×512`.

4. **Verifikasi Non-Destruktif (Hash SHA-256 Terpisah):**
   ```powershell
   Get-FileHash examples/sample_synthetic.png, restored_synthetic_x4.png -Algorithm SHA256
   ```

---

## 4. Skenario B — Menjalankan Aplikasi Full-Stack 100% Lokal (Hardhat `31337`)

Skenario ini menjalankan UI Web + Backend AI + Smart Contract `ArsipFotoVersi.sol` di jaringan lokal Hardhat (`chainId: 31337`) **tanpa** jaringan Sepolia maupun akun tim.

1. **Terminal 1 — Jalankan Node Hardhat Lokal:**
   ```powershell
   cd contracts
   npx hardhat node
   ```
   Simpan output RPC (`http://127.0.0.1:8545`) dan gunakan akun uji Hardhat **#0** (Kurator/Deployer) serta **#1** (Pemohon) — **hanya untuk pengujian lokal, jangan pernah isi aset nyata ke kunci privat Hardhat**.

2. **Terminal 2 — Deploy Kontrak ke Node Lokal:**
   ```powershell
   cd contracts
   npm run deploy:local
   ```
   Catat alamat kontrak yang tercetak (default bersih: `0x5FbDB2315678afecb367f032d93F642f64180aa3`, tersimpan juga di `contracts/deployments/localhost.json`).

3. **Terminal 3 *(Opsional untuk Minting NFT di UI)* — Node IPFS Kubo Lokal:**
   Karena aplikasi menolak menghasilkan CID palsu (`HTTP 503` bila IPFS tidak dikonfigurasi), jika peninjau ingin menguji tombol unggah/pinning IPFS di UI tanpa membuat akun Pinata, jalankan daemon IPFS Kubo lokal (`ipfs init` lalu `ipfs daemon` pada port default `5001`).

4. **Terminal 4 — Konfigurasi & Jalankan Backend Lokal:**
   Salin `backend/.env.example` menjadi `backend/.env` dan sesuaikan untuk lingkungan lokal bersih:
   ```env
   CORS_ORIGINS=http://localhost:5173,http://127.0.0.1:5173
   PINATA_JWT=
   IPFS_API_URL=http://127.0.0.1:5001
   IPFS_GATEWAY=http://127.0.0.1:8080/ipfs/
   RPC_URL=http://127.0.0.1:8545
   CONTRACT_ADDRESS=0x5FbDB2315678afecb367f032d93F642f64180aa3
   VERIFY_ONCHAIN_PAYMENT=true
   ```
   *(Bila hanya mengetes UI klasifikasi/restorasi tanpa transaksi escrow kontrak lokal, setel `VERIFY_ONCHAIN_PAYMENT=false`.)* Lalu jalankan:
   ```powershell
   cd backend
   uvicorn app.main:app --host 127.0.0.1 --port 8000
   ```

5. **Terminal 5 — Konfigurasi & Jalankan Frontend Lokal:**
   Salin `frontend/.env.example` menjadi `frontend/.env` dan arahkan ke node lokal:
   ```env
   VITE_API_URL=http://127.0.0.1:8000
   VITE_CHAIN_ID=31337
   VITE_LOCAL_RPC_URL=http://127.0.0.1:8545
   VITE_CONTRACT_ADDRESS_LOCAL=0x5FbDB2315678afecb367f032d93F642f64180aa3
   VITE_SEPOLIA_RPC_URL=
   VITE_CONTRACT_ADDRESS_SEPOLIA=
   VITE_IPFS_GATEWAY=http://127.0.0.1:8080/ipfs/
   ```
   Jalankan:
   ```powershell
   cd frontend
   npm run dev
   ```
   Buka `http://localhost:5173`, tambahkan jaringan kustom MetaMask (`RPC: http://127.0.0.1:8545`, `Chain ID: 31337`), lalu impor akun uji Hardhat #0 (Kurator) dan #1 (Pemohon) untuk mencoba alur pengajuan, biaya restorasi `0.01 ETH`, persetujuan kurator, serta halaman verifikasi.
