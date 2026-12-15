# Dataset Classification & Super-Resolution — SunnyRest

Direktori `backend/ml/data/` berisi metadata kurasi dataset (`manifest.csv`, `ATTRIBUTION.md`) dan fitur ekstraksi (`features.csv`) untuk modul klasifikasi 3-kelas (`bangunan`, `lanskap`, `orang`) dan evaluasi super-resolution (`Real-ESRGAN x4plus` vs `Bicubic`).

> **Kebijakan Distribusi Rilis (`v1.0.0`):**
> Seluruh berkas citra pihak ketiga (`raw/`, `classification/`, dan `restorasi/`) **tidak didistribusikan** dalam repositori rilis GitHub maupun arsip Zenodo untuk mematuhi lisensi hulu dataset:
> - **DIV2K (`22` citra):** Lisensi `Non-Commercial Research` (dikecualikan dari arsip).
> - **COCO `val2017` Person (`31` citra):** Berisi variasi lisensi Flickr termasuk `4` berkas `CC BY-ND 2.0` (`69` berkas `CC BY-NC*` sebelumnya juga telah dikeluarkan).
> - **Intel Image Classification (`200` citra):** Lisensi hulu Hugging Face tercatat `other` / Kaggle Open Data.
> - **Wikimedia Commons / KITLV (`45` citra):** `40` `CC BY 4.0`, `2` `CC BY-SA 3.0`, dan `3` `Public domain` — URL sumber, judul, pencipta, dan lisensi tiap berkas tetap tercatat lengkap pada `manifest.csv` dan [`ATTRIBUTION.md`](../../ATTRIBUTION.md).
>
> Untuk uji coba langsung tanpa mengunduh dataset penuh, gunakan citra sintetis PNG (`CC0 1.0`) di folder [`examples/`](../../../examples/).

---

## Ringkasan Komposisi Dataset (`276` Citra Terkurasi di `manifest.csv`)

| Sumber Dataset | Jumlah | Kategori | Pembagian Split (`train` / `val` / `test`) | Lisensi Hulu |
| :--- | :---: | :--- | :--- | :--- |
| **Intel Image Classification** (`sfarrukhm/intel-image-classification`) | 200 | `bangunan` (100), `lanskap` (100) | 140 / 30 / 30 | `other` (Kaggle Open Data) |
| **Wikimedia Commons / KITLV** | 45 | `bangunan` (15), `lanskap` (15), `orang` (15) | 30 / 6 / 9 | `40 CC BY 4.0`, `2 CC BY-SA 3.0`, `3 Public domain` |
| **COCO `val2017` Person** (`naufalso/coco-2017-person-val`) | 31 | `orang` (31) | 21 / 5 / 5 | `18 CC BY 2.0`, `9 CC BY-SA 2.0`, `4 CC BY-ND 2.0` |
| **Total Klasifikasi** | **276** | `bangunan` (115), `lanskap` (115), `orang` (46) | **191 / 41 / 44** *(catatan: evaluasi model di `backend/experiments/` memakai 48 citra uji sebelum penghapusan aset NC)* | Tercatat per berkas di `manifest.csv` |
| **DIV2K Validation (Evaluasi SR)** | 2 *(uji di laporan)* | `restorasi` (`0003.png`, `0006.png`) | Evaluasi terpisah (`sr_eval_results.json`) | DIV2K Non-Commercial Research *(tidak disertakan)* |

---

## Struktur Direktori

```text
backend/ml/data/
├── ATTRIBUTION.md        # Atribusi per berkas sumber dataset
├── README.md             # Dokumentasi dataset & instruksi unduh ulang
├── features.csv          # Fitur warna/tekstur HSV & GLCM hasil ekstraksi
├── manifest.csv          # Metadata lengkap (split, kelas, source_url, author, license)
├── raw/                  # (di-gitignore; unduh lokal bila melatih ulang)
└── classification/       # (di-gitignore; dibuat oleh split_dataset.py)
```

---

## Cara Mengunduh Ulang Dataset untuk Reproduksi Pelatihan

Bila Anda ingin melatih ulang model klasifikasi atau mereproduksi ekstraksi fitur secara lokal dari Python 3.11+:

1. **Intel Image Classification (`200` citra `bangunan` & `lanskap`):**
   Unduh dari Hugging Face [`sfarrukhm/intel-image-classification`](https://huggingface.co/datasets/sfarrukhm/intel-image-classification) (atau dataset Kaggle asal), lalu letakkan di `backend/ml/data/raw/intel_image/` sesuai kolom `raw_path` pada `manifest.csv`.
2. **Wikimedia Commons / KITLV (`45` citra):**
   Gunakan URL resmi per berkas pada kolom `source_url` di [`manifest.csv`](manifest.csv) (atau daftar lengkap di [`ATTRIBUTION.md`](../../ATTRIBUTION.md)) dan simpan ke `backend/ml/data/raw/arsip_commons/`.
3. **COCO `val2017` Person (`31` citra):**
   Unduh subset dari Hugging Face [`naufalso/coco-2017-person-val`](https://huggingface.co/datasets/naufalso/coco-2017-person-val) atau [COCO `val2017`](https://cocodataset.org/#download) sesuai `image_id` / `source_url` pada `manifest.csv`, dan simpan ke `backend/ml/data/raw/coco_person/`.
4. **DIV2K (Opsional, khusus riset non-komersial):**
   Unduh secara mandiri dari [DIV2K Dataset](https://data.vision.ee.ethz.ch/cvl/DIV2K/) (`validation HR/LR x4`) apabila ingin mengulang pembandingan `Bicubic` vs `RealESRGAN_x4plus` pada `0003.png` dan `0006.png`.
5. **Bangun split & fitur:**
   ```bash
   cd backend
   python ml/split_dataset.py
   python ml/extract_features.py
   ```

*(Untuk pengajuan aplikasi & pengujian API tanpa mengunduh dataset di atas, cukup jalankan `python setup_models.py` dan gunakan `examples/sample_synthetic*.png`.)*
