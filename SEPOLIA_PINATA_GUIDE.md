# Panduan Menjalankan SunnyRest di Ethereum Sepolia & Pinata (`SEPOLIA_PINATA_GUIDE.md`)

Panduan ini menjelaskan cara menjalankan **SunnyRest** pada jaringan testnet **Ethereum Sepolia (`chainId: 11155111`)** dengan penyimpanan IPFS melalui **Pinata Cloud (`PINATA_JWT`)**, sesuai konfigurasi proyek yang telah diuji oleh tim.

> Untuk menjalankan proyek secara **100% lokal** tanpa akun Pinata dan tanpa jaringan Sepolia (menggunakan Hardhat Localhost `31337` dan/atau node IPFS Kubo lokal), lihat **[HOW_TO_RUN.md](HOW_TO_RUN.md)**.

---

## 0. Prasyarat & Keamanan Testnet

- **Lingkungan Kode & Bobot AI:** Sudah memasang dependensi Python (`backend/requirements.txt`), Node.js (`contracts/` dan `frontend/`), serta menyiapkan bobot model `.pth` (`python backend/setup_models.py` / `python backend/ml/train_cnn.py`) sesuai `HOW_TO_RUN.md`.
- **Akun Pinata:** Siapkan **`PINATA_JWT`** (API Key dengan izin `pinFileToIPFS` dan `pinJSONToIPFS`). Backend membaca `PINATA_JWT` langsung dari server sehingga kunci tidak pernah dikirim ke browser.
- **Wallet MetaMask (Ethereum Sepolia):**
  - Aktifkan jaringan **Ethereum Sepolia** (`Chain ID: 11155111`).
  - Pastikan wallet memiliki saldo **Sepolia ETH** yang cukup untuk biaya gas deployment/kurasi maupun pengajuan restorasi **`0.01 ETH`** per permintaan.
- **Keamanan Kunci:** Gunakan **hanya** wallet khusus pengembangan/testnet. **Jangan pernah** melacak atau mengunggah file `.env`, `PRIVATE_KEY`, maupun `PINATA_JWT` ke Git.

---

## 1. Penyiapan Smart Contract di Sepolia (`contracts/`)

Pada `contracts/contracts/ArsipFotoVersi.sol`, akun yang melakukan deployment (`deployer`) otomatis ditetapkan sebagai pemegang **`DEFAULT_ADMIN_ROLE`** dan **`CURATOR_ROLE`**. Pilih salah satu opsi berikut:

### Opsi A — Deploy Kontrak Baru Sendiri *(Disarankan untuk Uji Kurator Penuh)*
1. Salin template environment kontrak:
   ```powershell
   cd contracts
   Copy-Item .env.example .env
   ```
2. Isi `contracts/.env` dengan RPC Sepolia dan private key wallet kurator/deployer testnet Anda:
   ```env
   SEPOLIA_RPC_URL=https://ethereum-sepolia-rpc.publicnode.com
   PRIVATE_KEY=0x<PRIVATE_KEY_WALLET_SEPOLIA_ANDA>
   ETHERSCAN_API_KEY=<OPSIONAL_API_KEY_ETHERSCAN>
   REPORT_GAS=true
   ```
3. Jalankan deployment ke jaringan Sepolia:
   ```powershell
   npm ci
   npm run deploy:sepolia
   ```
   Skrip `contracts/scripts/deploy.ts` akan mencetak alamat kontrak baru dan menyimpannya ke `contracts/deployments/sepolia.json`.
4. *(Opsional)* Verifikasi source code kontrak di Etherscan Sepolia:
   ```powershell
   npx hardhat verify --network sepolia <ALAMAT_KONTRAK_BARU> <ALAMAT_DEPLOYER>
   ```

### Opsi B — Menggunakan Kontrak Sepolia Terpasang Tim *(Uji Baca / Verifikasi / Pemohon)*
Jika hanya ingin mencoba portal publik, verifikasi hash, atau pengajuan pemohon tanpa mendeploy kontrak baru, gunakan alamat kontrak Sepolia pada `contracts/deployments/sepolia.json`:
- **Contract Address:** `0x58110f522aF2C7EE7df7d4bA9e4bd9dE693915d3`
- **Chain ID:** `11155111`
- **Deployer / Curator:** `0xe8C5AbA3b6c695a882D9e7CeBaaB3E691178b2f8` *(fungsi kurasi on-chain hanya dapat ditandatangani wallet kurator terkait)*.

---

## 2. Konfigurasi & Jalankan Backend FastAPI (`backend/`)

1. Salin `backend/.env.example` menjadi `backend/.env` dan arahkan ke **Pinata** serta **Ethereum Sepolia**:
   ```env
   CORS_ORIGINS=http://localhost:5173,http://127.0.0.1:5173
   PINATA_JWT=<JWT_PINATA_ANDA>
   IPFS_API_URL=
   IPFS_GATEWAY=https://gateway.pinata.cloud/ipfs/
   RPC_URL=https://ethereum-sepolia-rpc.publicnode.com
   CONTRACT_ADDRESS=<ALAMAT_KONTRAK_SEPOLIA_ANDA>
   VERIFY_ONCHAIN_PAYMENT=true
   ```
   > **Catatan:**
   > - `CORS_ORIGINS` memakai format dipisahkan koma (tanpa tanda kurung siku JSON) sesuai parser di `backend/app/config.py`.
   > - Kosongkan `IPFS_API_URL` saat menggunakan Pinata (`backend/app/ipfs.py` memprioritaskan `PINATA_JWT`).
   > - Pastikan `RPC_URL` dan `CONTRACT_ADDRESS` menunjuk ke kontrak Sepolia yang sama agar `backend/app/onchain.py` memverifikasi transaksi `0.01 ETH` dengan benar.

2. Jalankan server API:
   ```powershell
   cd backend
   uvicorn app.main:app --host 127.0.0.1 --port 8000
   ```
   Pastikan `http://127.0.0.1:8000/health` mengembalikan `"classifier_loaded": true`, `"sr_loaded": true`, dan `"ipfs_configured": true`.

---

## 3. Konfigurasi & Jalankan Frontend React (`frontend/`)

1. Salin `frontend/.env.example` menjadi `frontend/.env`:
   ```env
   VITE_API_URL=http://127.0.0.1:8000
   VITE_CHAIN_ID=11155111
   VITE_LOCAL_RPC_URL=http://127.0.0.1:8545
   VITE_CONTRACT_ADDRESS_LOCAL=0x5FbDB2315678afecb367f032d93F642f64180aa3
   VITE_SEPOLIA_RPC_URL=https://ethereum-sepolia-rpc.publicnode.com
   VITE_CONTRACT_ADDRESS_SEPOLIA=<ALAMAT_KONTRAK_SEPOLIA_ANDA>
   VITE_IPFS_GATEWAY=https://gateway.pinata.cloud/ipfs/
   ```

2. Jalankan frontend:
   ```powershell
   cd frontend
   npm ci
   npm run dev
   ```
   Buka `http://localhost:5173` di browser.

---

## 4. Alur Uji End-to-End di Sepolia & Pinata

1. **Koneksi MetaMask:** Hubungkan wallet ke jaringan **Ethereum Sepolia (`11155111`)**.
2. **Pengajuan Pemohon & Pinata IPFS:**
   - Masuk sebagai **Pemohon**, unggah foto contoh aman publik (mis. `examples/sample_building_cc0.jpg`).
   - Backend menjalankan klasifikasi AI (`POST /predict`) dan melakukan pinning berkas + metadata JSON ke Pinata (`POST /ipfs/pin-file`, `POST /ipfs/pin-json`).
3. **Kurasi & Minting Asli (Wallet `CURATOR_ROLE`):**
   - Masuk sebagai **Kurator**, setujui pengajuan, dan konfirmasi transaksi minting di MetaMask hingga muncul receipt Sepolia.
4. **Pengajuan Restorasi `0.01 ETH` & Super-Resolution 4×:**
   - Pemohon membayar biaya escrow `0.01 ETH` on-chain ke kontrak -> backend memverifikasi pembayaran melalui `RPC_URL` dan menjalankan *super-resolution* `Real-ESRGAN x4plus` -> hasilnya dipin ke Pinata lalu di-mint sebagai token turunan (`parentId` menunjuk ke token induk).
5. **Verifikasi On-Chain & Etherscan:**
   - Buka halaman **Verifikasi** (`VerificationPage`) dan uji pencarian berdasarkan **Token ID**, **Hash SHA-256** (`hashTerpakai`), atau **Transaction Hash** (`getTransactionReceipt`), serta bandingkan dengan catatan publik pada `https://sepolia.etherscan.io`.
   - *(Catatan migrasi kontrak: jika Anda mendeploy alamat kontrak baru, transaksi dari kontrak Sepolia lama tetap permanen di blockchain/Etherscan Sepolia dan tetap bisa diverifikasi melalui input **Transaction Hash**, sedangkan state `hashTerpakai` kontrak baru dimulai dari kosong).*
