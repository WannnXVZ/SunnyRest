# Contoh Berkas Uji SunnyRest (`examples/`)

Direktori ini menyediakan berkas contoh siap pakai yang aman didistribusikan bersama paket rilis GitHub dan arsip Zenodo:

| Berkas | Sumber / Lisensi | Kegunaan Uji |
| :--- | :--- | :--- |
| `sample_building_cc0.jpg` | Intel Image Classification (`CC0 / Kaggle Open Data`, salinan dari `backend/ml/data/classification/test/bangunan/intel_bld_0010.jpg`) | Uji klasifikasi `POST /predict` (kategori `bangunan`) dan unggah arsip web |
| `sample_landscape_cc0.jpg` | Intel Image Classification (`CC0 / Kaggle Open Data`, salinan dari `backend/ml/data/classification/test/lanskap/intel_lnd_0050.jpg`) | Uji klasifikasi `POST /predict` (kategori `lanskap`) dan alur pemohon |
| `sample_synthetic.png` | Citra PNG sintetis 128×128 piksel dibuat dengan Python Pillow (`CC0 1.0`) | Uji *super-resolution* 4× `POST /enhance` tanpa dependensi eksternal maupun aset nonkomersial |

> **Catatan:** Citra **DIV2K** (lisensi riset nonkomersial CVPR NTIRE) sengaja **dikeluarkan** dari repositori rilis dan arsip Zenodo. Untuk mereproduksi tolok ukur `backend/ml/sr_eval.py`, ikuti petunjuk pengunduhan manual di `backend/ml/data/README.md`.
