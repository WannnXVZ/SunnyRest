# SunnyRest — Sistem Arsip Foto & Restorasi Terpadu Berbasis AI & Blockchain

**Proyek Terpadu AI & Blockchain** — Tema **P5: Arsip Foto dan Restorasi Terpadu**  
**TIM 5A** | D4 Teknik Informatika Multimedia, Politeknik Negeri Samarinda  
**Dosen Pembimbing:** M. Farman Andrijasa, S.Kom., M.Kom.

| Nama Anggota | Peran |
| :--- | :--- |
| Muhammad Arief Irawan | Koordinator & Frontend |
| Hanafi Purnama Yudi | AI & Pengolahan Data |
| Haikal Alie Rhanditya | Blockchain & Backend |

> **Panduan Menjalankan di Mesin Bersih (100% Lokal):** Lihat **[HOW_TO_RUN.md](HOW_TO_RUN.md)** untuk langkah lengkap menjalankan aplikasi, uji AI lokal, node Hardhat `31337`, dan pengujian otomatis tanpa memerlukan akun Pinata maupun jaringan Sepolia milik tim.  
> **Atribusi & Lisensi Per Berkas:** Lihat **[ATTRIBUTION.md](ATTRIBUTION.md)** untuk catatan lengkap pencipta, judul, URL sumber, dan lisensi setiap berkas citra pada dataset.

---

## 1. Ringkasan Proyek

**SunnyRest** adalah aplikasi arsip foto dan restorasi terpadu yang menggabungkan kecerdasan buatan (**EfficientNet-B0** untuk klasifikasi adegan 3 kelas dan **Real-ESRGAN x4plus** untuk *super-resolution* 4×) dengan pencatatan provenance pada smart contract Ethereum **ERC-721** (`ArsipFotoVersi.sol`) dan penyimpanan konten terdesentralisasi berbasis **IPFS** (`Pinata` / node lokal `Kubo`).

Setiap berkas asli dan hasil restorasi tidak saling menimpa: versi turunan/restorasi diterbitkan sebagai token terpisah yang terhubung ke `parentId` induknya, dilindungi pemeriksaan duplikasi hash SHA-256 on-chain (`hashTerpakai`), mekanisme biaya escrow restorasi `0.01 ETH`, serta kontrol akses kurator (`CURATOR_ROLE`).

> **Disclaimer Akademik & Ilmiah:** Label klasifikasi AI bersifat rekomendasi (*advisory*) dan tetap memerlukan verifikasi kurator manusia. Keluaran *super-resolution* (`Real-ESRGAN x4plus`) merupakan alat bantu peningkatan visual dan **bukan** rekonstruksi fakta historis. Pencatatan token ERC-721, hash SHA-256, dan CID IPFS membuktikan integritas serta kronologi digital berkas, bukan pengesahan hak cipta secara hukum.

---

## 2. Fitur Utama & Arsitektur 3 Peran

### Fitur Utama
- **Klasifikasi Adegan AI (`EfficientNet-B0`):** Mengklasifikasikan foto arsip ke dalam 3 kategori (`bangunan`, `lanskap`, `orang`), dievaluasi terhadap baseline klasik **SVM (`RBF`, `C=10`)** dan **KNN (`k=5`)**.
- **Restorasi Super-Resolution (`Real-ESRGAN x4plus`):** Menghasilkan versi peningkatan resolusi 4× (format PNG terpisah tanpa menimpa berkas sumber) dengan evaluasi pembanding **Bicubic** melalui `backend/ml/sr_eval.py`.
- **Smart Contract Provenance (`ArsipFotoVersi.sol`):** Standar `ERC721` + `ERC721URIStorage` + `AccessControl` + `ReentrancyGuard` untuk silsilah `parentId`, pencegahan duplikasi berkas via `hashTerpakai` (SHA-256), `CURATOR_ROLE`, dan escrow biaya restorasi `0.01 ETH`.
- **Penyimpanan Terdesentralisasi & Manajemen Pengajuan:** Pinning berkas media dan metadata JSON ke IPFS (`PINATA_JWT` atau node Kubo lokal `IPFS_API_URL`) disertai sinkronisasi status pengajuan pada backend FastAPI (`/submissions`).
- **Verifikasi Publik Ganda & Privasi Receipt:** Halaman `VerificationPage` mendukung verifikasi arsip berdasarkan pencarian lokal, `Token ID` on-chain, hash **SHA-256** (`hashTerpakai`), maupun **Transaction Hash** (`getTransactionReceipt` melalui `fetchTransactionReceiptOnChain`), sementara riwayat transaksi pribadi (`TransactionReceiptHistory`) tetap privat bagi pemilik/pemohon.

### Arsitektur 3 Peran Pengguna
| Peran | Halaman / Modul Utama | Kapabilitas & Batasan |
| :--- | :--- | :--- |
| **1. Pengunjung Publik** | `PublicPortalPage`, `PublicArchiveModal`, `ArchiveGalleryPage`, `ArchiveDetailPage`, `VerificationPage` | Menjelajahi arsip yang telah terbit dan memverifikasi integritas berkas (`SHA-256` / `Token ID` / `Transaction Hash`) tanpa melihat riwayat transaksi privat pemohon lain. |
| **2. Pemohon / Kontributor** | `ContributorOverviewPage`, `ContributorDashboardPage`, `UploadPage`, `RestorationPage`, `VerificationPage`, `SettingsPage` | Mengunggah foto, menjalankan klasifikasi & restorasi AI, melakukan pinning IPFS, mengirim pengajuan restorasi beserta escrow `0.01 ETH`, serta melihat bukti transaksi pribadinya. |
| **3. Kurator / Admin** | `OverviewPage`, `CuratorReviewPage` | Meninjau pengajuan masuk dengan otoritas `CURATOR_ROLE` dan mengeksekusi transaksi minting on-chain (versi asli maupun versi turunan/restorasi) melalui MetaMask. |

### Diagram Alur Sistem

```text
+-------------------------------------------------------------------------+
|                    FRONTEND (React 18 + Vite + Tailwind + Zustand)      |
|  Public Portal & Verification | Contributor Dashboard | Curator Review  |
+-------------------+---------------------------------+-------------------+
                    | REST (VITE_API_URL)             | MetaMask + Ethers.js v6
                    v                                 v
+---------------------------------------+   +-----------------------------+
|        BACKEND API (FastAPI)          |   |   BLOCKCHAIN (EVM)          |
|  - /predict   -> EfficientNet-B0      |   |   ArsipFotoVersi.sol        |
|  - /enhance   -> Real-ESRGAN x4plus   |   |   - ERC-721 + parentId      |
|  - /ipfs/*    -> Pinata / Kubo Lokal  |   |   - hashTerpakai (SHA-256)  |
|  - /submissions & /storage/files/*    |   |   - CURATOR_ROLE & 0.01 ETH |
|  - onchain.py -> Verifikasi Tx Escrow |   |   - Hardhat Local / Sepolia |
+-------------------+-------------------+   +--------------+--------------+
                    |                                      ^
                    v                                      |
          +-------------------+                            |
          |  IPFS (Kubo/Pinata)| --- tokenURI (CID JSON) --+
          +-------------------+
```

---

## 3. Hak Distribusi & Pemisahan Lisensi Per Jenis Aset

Untuk kejelasan legal dan reproduksibilitas pengarsipan rilis (GitHub/Zenodo), lisensi dipisahkan per kategori aset:

| Kategori Aset | Lokasi / Berkas | Lisensi | Keterangan |
| :--- | :--- | :--- | :--- |
| **Kode Sumber** | `frontend/`, `backend/`, `contracts/` | **MIT License** | Lihat [LICENSE](LICENSE). |
| **Bobot Pre-Trained SR** | `backend/models/RealESRGAN_x4plus.pth` | **BSD-3-Clause** | Checkpoint hulu resmi dari [`xinntao/Real-ESRGAN` (`v0.1.0`)](https://github.com/xinntao/Real-ESRGAN). Tidak ikut dilacak di Git. |
| **Bobot Classifier Terlatih** | `backend/models/finetuned_model_3class.pth`, `best_model_3class.pth` | **MIT License** *(berbasis Torchvision `EfficientNet-B0`, BSD-3-Clause)* | Dilatih oleh tim SunnyRest; atribusi sumber dataset tetap dipertahankan. Tidak ikut dilacak di Git. |
| **Dokumentasi & Log Evaluasi** | `README.md`, `HOW_TO_RUN.md`, `ATTRIBUTION.md`, `backend/dokumentasi/`, `backend/experiments/` | **CC BY 4.0** | Bebas dibagikan dan diadaptasi dengan mencantumkan atribusi. |
| **Contoh Uji Panduan** | `examples/` (`sample_building_cc0.jpg`, `sample_landscape_cc0.jpg`, `sample_synthetic.png`) | **CC0 1.0 / Kaggle Open Data** | Sampel aman publik untuk demo & uji cepat lokal. |
| **Dataset Manifest & Citra** | `backend/ml/data/manifest.csv`, `backend/ml/data/` | **Sesuai Lisensi Sumber** | Detail atribusi per berkas tersedia di [ATTRIBUTION.md](ATTRIBUTION.md). **Citra DIV2K (lisensi riset nonkomersial) telah dikeluarkan** dari repositori rilis. |

---

## 4. Tech Stack & Versi Terkunci

| Lapisan | Teknologi & Versi Terverifikasi |
| :--- | :--- |
| **Runtime & Package Manager** | Node.js `v26.13.0`, npm `11.20.0`, Python `3.11.9` |
| **Frontend** | React `18.3.1`, TypeScript `5.7.3`, Vite `6.2.0`, Tailwind CSS `3.4.17`, Zustand `5.0.3`, Ethers.js `6.13.5`, Vitest `3.2.7` (`^3.0.9`) |
| **Backend & AI** | FastAPI, Uvicorn, PyTorch (`EfficientNet-B0`, `Real-ESRGAN x4plus`), scikit-learn (`SVM`, `KNN`), `pytest` |
| **Blockchain & Contract** | Solidity `0.8.24` (EVM `cancun`, optimizer `200` runs), Hardhat `2.29.2` (`^2.22.10`), OpenZeppelin Contracts `^5.0.2` |
| **Decentralized Storage** | Node IPFS Kubo lokal (`IPFS_API_URL`) atau Pinata Cloud API (`PINATA_JWT`) |

---

## 5. Struktur Direktori Aktual

```text
SunnyRest/
├── .env.example                       # Referensi gabungan variabel environment root
├── ATTRIBUTION.md                     # Atribusi lengkap per berkas (Wikimedia Commons & COCO)
├── HOW_TO_RUN.md                      # Panduan menjalankan 100% lokal dari mesin bersih
├── LICENSE                            # Lisensi MIT proyek
├── README.md                          # Dokumentasi utama proyek
├── examples/                          # Contoh uji aman publik (CC0 & PNG sintetis)
│   ├── README.md
│   ├── sample_building_cc0.jpg
│   ├── sample_landscape_cc0.jpg
│   └── sample_synthetic.png
├── backend/
│   ├── .env.example                   # Template environment backend (CORS, IPFS, On-chain)
│   ├── README.md                      # Catatan teknis backend & ML
│   ├── requirements.txt               # Dependensi Python backend & inferensi AI
│   ├── setup_models.py                # Utilitas cek/ekstrak/unduh bobot .pth
│   ├── app/
│   │   ├── main.py                    # Entrypoint FastAPI & 10 endpoint REST
│   │   ├── config.py                  # Konfigurasi environment backend
│   │   ├── schemas.py                 # Skema Pydantic request/response
│   │   ├── ipfs.py                    # Klien pinning file & JSON ke Pinata/Kubo lokal
│   │   ├── submissions.py             # Persistensi & lifecycle pengajuan arsip
│   │   ├── onchain.py                 # Verifikasi pembayaran escrow on-chain
│   │   └── inference/
│   │       ├── classifier.py          # Loader & inferensi EfficientNet-B0 (3 kelas)
│   │       └── enhancer.py            # Loader & inferensi Real-ESRGAN x4plus
│   ├── dev/
│   │   └── mock_ai.py                 # Server simulasi AI untuk pengembangan/uji ringan
│   ├── ml/
│   │   ├── preprocess.py              # Pra-pemrosesan citra dataset
│   │   ├── features.py                # Ekstraksi fitur RGB histogram + GLCM
│   │   ├── split_manifest.py          # Pembagian dataset via GroupShuffleSplit
│   │   ├── train_baseline.py          # Pelatihan baseline SVM & KNN
│   │   ├── train_cnn.py               # Pelatihan / fine-tuning EfficientNet-B0
│   │   ├── evaluate.py                # Evaluasi akurasi & Macro-F1 di data uji
│   │   ├── sr_eval.py                 # Benchmark PSNR & SSIM (Real-ESRGAN vs Bicubic; butuh unduh manual DIV2K)
│   │   └── data/                      # manifest.csv (dengan kolom atribusi) & citra dataset (DIV2K dikeluarkan)
│   ├── models/                        # Direktori target penyimpanan file bobot .pth (tidak dilacak Git)
│   ├── experiments/                   # Artefak & log JSON hasil eksperimen model
│   └── tests/
│       ├── test_api.py                # 9 pengujian endpoint FastAPI & submissions
│       └── test_models.py             # 3 pengujian pemuatan & inferensi model AI
├── contracts/
│   ├── .env.example                   # Template environment Hardhat & deployer
│   ├── contracts/
│   │   └── ArsipFotoVersi.sol         # Smart contract ERC-721 arsip & restorasi
│   ├── deployments/
│   │   ├── ArsipFotoVersiABI.json     # ABI hasil kompilasi untuk sinkronisasi
│   │   ├── localhost.json             # Rekaman alamat kontrak jaringan lokal (31337)
│   │   └── sepolia.json               # Rekaman alamat kontrak Sepolia (11155111)
│   ├── scripts/
│   │   ├── deploy.ts                  # Skrip deployment & penyimpanan metadata jaringan
│   │   ├── export-abi.ts              # Ekspor ABI ke deployments & frontend
│   │   └── capture-local-receipts.ts  # Pengambilan bukti transaksi node lokal
│   └── test/
│       ├── penerbitan.test.ts         # Uji minting asli, peran kurator & anti-duplikat
│       ├── relasi-versi.test.ts       # Uji silsilah parentId & token turunan
│       ├── transfer.test.ts           # Uji transfer kepemilikan ERC-721
│       ├── event-state.test.ts        # Uji emisi event & konsistensi state
│       └── biaya-restorasi.test.ts    # Uji alur permintaan & escrow biaya 0.01 ETH
└── frontend/
    ├── .env.example                   # Template environment Vite & jaringan Ethers.js
    └── src/
        ├── abi/ArsipFotoVersi.json    # Salinan ABI smart contract untuk frontend
        ├── config/networks.ts         # Konfigurasi chainId, RPC, & kontrak jaringan
        ├── components/                # AppNavbar, FooterDisclaimer, PublicArchiveModal,
        │                              # Sidebar, StatusBadge, TopHeader, TransactionReceiptHistory
        ├── lib/                       # api.ts, contract.ts, hash.ts, ipfs.ts,
        │                              # ownership.ts, receipts.ts, wallet.ts
        ├── pages/                     # PublicPortalPage, WorkspaceLoginPage, OverviewPage,
        │                              # ContributorOverviewPage, ContributorDashboardPage,
        │                              # ArchiveGalleryPage, ArchiveDetailPage, UploadPage,
        │                              # RestorationPage, CuratorReviewPage, VerificationPage, SettingsPage
        ├── store/useArchiveStore.ts   # State management Zustand
        ├── tests/contractAndHash.test.ts # 7 unit test Vitest (hash, contract helper & receipt)
        └── types/index.ts             # Definisi tipe TypeScript aplikasi
```

---

## 6. Bobot Model AI & Checksum Terverifikasi

File biner `.pth` tidak disimpan di Git (`.gitignore`). Jalankan `python backend/setup_models.py` untuk mengecek status bobot dan mengunduh `RealESRGAN_x4plus.pth` dari rilis resmi, atau reproduksi bobot classifier melalui `python backend/ml/train_cnn.py`:

| Nama File (`backend/models/`) | Ukuran (Byte) | SHA-256 Terverifikasi | Sumber |
| :--- | :---: | :--- | :--- |
| `finetuned_model_3class.pth` | `16,349,857` | `ddf7eadb330dba62790d587276fe94f8711294066c89f76bb359370fbde094be` | Latih lokal (`python backend/ml/train_cnn.py`) |
| `best_model_3class.pth` | `16,347,771` | `fbaaeacde00f0910a93679f7be313d13df2b3ba815d65c3efc4626cfe55070db` | Latih lokal (`python backend/ml/train_cnn.py`) |
| `RealESRGAN_x4plus.pth` | `67,040,989` | `4fa0d38905f75ac06eb49a7951b426670021be3018265fd191d2125df9d682f1` | [`xinntao/Real-ESRGAN` `v0.1.0`](https://github.com/xinntao/Real-ESRGAN/releases/download/v0.1.0/RealESRGAN_x4plus.pth) (`python backend/setup_models.py`) |

---

## 7. Endpoint Backend FastAPI (`backend/app/main.py`)

| Method & Path | Fungsi Utama |
| :--- | :--- |
| `GET /health` | Mengecek kesiapan server API & model (`classifier_loaded`, `sr_loaded`, `ipfs_configured`) |
| `POST /predict` | Klasifikasi adegan foto ke 3 kelas (`bangunan`, `lanskap`, `orang`) |
| `POST /enhance` | Restorasi super-resolution 4× PNG menggunakan `Real-ESRGAN x4plus` |
| `POST /ipfs/pin-file` | Mengunggah & melakukan pinning berkas media ke IPFS (Pinata atau Kubo lokal) |
| `POST /ipfs/pin-json` | Mengunggah & melakukan pinning metadata JSON ERC-721 ke IPFS |
| `GET /submissions` | Mengambil daftar pengajuan arsip/restorasi |
| `POST /submissions` | Membuat entri pengajuan baru beserta data integritas & status |
| `POST /submissions/{sub_id}/upload-file` | Mengunggah lampiran berkas pada pengajuan tertentu |
| `PATCH /submissions/{sub_id}` | Memperbarui status pengajuan (persetujuan kurator / hasil tx) |
| `GET /storage/files/{filename}` | Menyajikan berkas lokal yang tersimpan sementara di backend |

---

## 8. Smart Contract & Alamat Deployment

Smart contract **`ArsipFotoVersi.sol`** mewarisi `ERC721`, `ERC721URIStorage`, `AccessControl`, dan `ReentrancyGuard` dari OpenZeppelin `^5.0.2`, dikompilasi dengan **Solidity `0.8.24`** (`cancun`, optimizer `200` runs).

| Jaringan | Chain ID | Alamat Kontrak | Metadata Terverifikasi |
| :--- | :---: | :--- | :--- |
| **Hardhat Localhost (Pengujian Bersih)** | `31337` | `0x5FbDB2315678afecb367f032d93F642f64180aa3` | Deployment default jaringan lokal (`contracts/deployments/localhost.json`) |
| **Ethereum Sepolia Testnet (Snapshot Tim)** | `11155111` | `0xcD95dD3b876175DA2AF6b2a098f655DDFa54F2c8` | Deployer: `0xe8C5AbA3b6c695a882D9e7CeBaaB3E691178b2f8` \| Deployed: `2026-11-23T06:47:56.786Z` (`contracts/deployments/sepolia.json`) |

ABI kontrak diekspor melalui `contracts/scripts/export-abi.ts` ke `contracts/deployments/ArsipFotoVersiABI.json` dan `frontend/src/abi/ArsipFotoVersi.json`.

---

## 9. Hasil Pengujian Otomatis & Evaluasi Model Terverifikasi

### A. Ringkasan Pengujian Otomatis (Cocok Naskah)

| Modul | Perintah Uji | Hasil Terverifikasi | Cakupan |
| :--- | :--- | :---: | :--- |
| **Smart Contract (`contracts/`)** | `npx hardhat test` | **35/35 passing** | 5 berkas uji (`penerbitan`, `relasi-versi`, `transfer`, `event-state`, `biaya-restorasi`); coverage: `100%` Stmts/Funcs/Lines, `98.39%` Branches |
| **Backend API (`backend/`)** | `python -m pytest tests/test_api.py -v` | **9/9 passed** | `/health`, `/predict` (400/200), `/enhance` PNG & skala, `503` gagal layanan, gerbang pembayaran on-chain (`402`/`403`/`200`), mode degraded tanpa model, CORS/ABI decode, proxy IPFS (Pinata/Kubo/`503`), persistensi & hash `/submissions` |
| **Backend Model (`backend/`)** | `python tests/test_models.py` | **3/3 passed** | Pemuatan `EfficientNet-B0`, arsitektur `RealESRGAN x4plus`, dan `/health` |
| **Frontend (`frontend/`)** | `npm test && npm run build` | **7/7 passed** | `contractAndHash.test.ts` (utilitas hash, parser custom error Solidity, jaringan, kepemilikan & receipt) + `tsc && vite build` |

### B. Evaluasi Model AI (`backend/ml/`)
- **Dataset:** `345` foto berlisensi (`200` Intel CC0, `100` COCO Person, `45` Wikimedia Commons/KITLV) dibagi dengan `GroupShuffleSplit` anti-kebocoran menjadi **251 train / 46 val / 48 test** (`21 bangunan`, `14 lanskap`, `13 orang`).
- **Klasifikasi Adegan (48 sampel uji independen):**

| Model | Fitur / Metode | Accuracy (Test) | Macro-F1 | Catatan Terverifikasi |
| :--- | :--- | :---: | :---: | :--- |
| **EfficientNet-B0 (Fine-Tuned)** | Transfer Learning (`finetuned_model_3class.pth`) | **97.92%** | **0.9804** | 47/48 benar; 1 error: `kitlv_bangunan_03.jpg` (`bangunan` → `lanskap`, conf. 41.44%) |
| **EfficientNet-B0 (Frozen)** | Transfer Learning (`best_model_3class.pth`) | **97.92%** | **0.9804** | Akurasi uji setara |
| **SVM (`RBF`, `C=10`)** | Histogram RGB + GLCM (111 fitur) | 50.00% | 0.5016 | Baseline klasik |
| **KNN (`k=5`)** | Histogram RGB + GLCM (111 fitur) | 47.92% | 0.4517 | Baseline klasik |

- **Benchmark Super-Resolution (`backend/experiments/sr_eval_results.json`):**

| Citra Uji | Resolusi LR → HR | Bicubic PSNR (dB) | Real-ESRGAN PSNR (dB) | Bicubic SSIM | Real-ESRGAN SSIM |
| :--- | :---: | :---: | :---: | :---: | :---: |
| `0003.png` | `510×339 → 2040×1356` | **23.30** | 21.69 | **0.9474** | 0.9351 |
| `0006.png` | `339×510 → 1356×2040` | **30.79** | 28.93 | **0.9875** | 0.9856 |

### C. Keterbatasan Eksperimental (Transparan)
1. **Benchmark SR terbatas 2 citra:** Evaluasi kuantitatif *super-resolution* (`sr_eval_results.json`) hanya dilakukan pada **2 citra** (`0003.png` dan `0006.png`), belum cukup untuk generalisasi statistik luas pada arsip bersejarah terdegradasi. *(Citra DIV2K asal benchmark tersebut tidak ikut didistribusikan pada repositori rilis ini).*
2. **Bicubic unggul pada PSNR/SSIM piksel:** Pada kedua citra uji tersebut, Bicubic mencatat PSNR dan SSIM lebih tinggi dibanding Real-ESRGAN x4plus akibat *perception-distortion trade-off* (SR berbasis GAN mengutamakan ketajaman tekstur persepsi daripada minimisasi galat MSE per piksel).
3. **Belum ada uji pengguna subjek manusia (*user study*):** Evaluasi kegunaan (*usability*) skala besar dengan partisipan manusia belum dilaksanakan.

---

## 10. Prosedur Tag Rilis & Arsip Zenodo (Menunggu Persetujuan Final)

> **Catatan Penting:** Jangan membuat tag rilis publik, mengunggah arsip ke Zenodo, atau mengajukan naskah sebelum versi final di cabang `main` disepakati bersama tim dan dosen pembimbing.

Setelah cabang `develop` selesai diperiksa tim dan di-merge ke `main`, serta dipastikan bebas dari `.env`, kunci privat, dan berkas DIV2K, buat tag rilis yang identik dengan versi pada naskah (mis. `v1.0.0`):

```powershell
git checkout main
git pull origin main
git tag -a v1.0.0 -m "Release v1.0.0: SunnyRest snapshot matching manuscript evaluation"
git push origin v1.0.0
```
