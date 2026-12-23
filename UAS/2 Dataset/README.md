# Dataset Riset Kecil: FungiTastic-Mini

**Judul penelitian:** Perbandingan Aturan Keputusan Bayes dan Weighted Cross-Entropy untuk Menekan Kesalahan Jamur Beracun pada Klasifikasi Spesies FungiTastic-Mini

**Penyusun:** Ahmad Arif Choirudin Anas (23081010196), Program Studi Informatika, UPN "Veteran" Jawa Timur

## 1. Sumber dan lisensi

FungiTastic adalah dataset publik buatan Picek dkk. Penelitian ini memakai subsetnya, FungiTastic-Mini, dengan gambar resolusi 300p.

- Situs resmi: https://bohemianvra.github.io/FungiTastic/
- Unduhan (Kaggle): https://www.kaggle.com/datasets/picekl/fungitastic
- Lisensi data: CC BY-NC-SA 4.0 (https://creativecommons.org/licenses/by-nc-sa/4.0/). Hanya untuk penggunaan nonkomersial, sumber wajib disebut, dan turunan dibagikan dengan lisensi yang sama.
- Sitasi: L. Picek, K. Janouskova, V. Cermak, dan J. Matas, "FungiTastic: A multi-modal dataset and benchmark for image categorization," arXiv:2408.13632v3, 2025 (CVPR Workshops 2025). https://arxiv.org/abs/2408.13632

Folder ini **tidak** memuat seluruh gambar. Gambar diunduh dari sumber resmi di atas.

## 2. Isi folder

| Berkas | Isi |
|---|---|
| `metadata/FungiTastic-Mini-Train.csv` | data latih |
| `metadata/FungiTastic-Mini-Val.csv` | data validasi |
| `metadata/FungiTastic-Mini-Test.csv` | data uji |
| `ringkasan_data.csv` | jumlah per split |
| `spesies_ditandai_beracun.csv` | 13 spesies yang ditandai beracun |
| `contoh_gambar/` | 8 foto dari data latih (4 beracun, 4 tidak ditandai beracun) dan daftarnya |

**Perubahan terhadap sumber:** ketiga CSV hanya memuat 6 kolom yang relevan (`filename`, `observationID`, `year`, `category_id`, `species`, `poisonous`). Jumlah baris dan nilainya tidak diubah. Nama foto contoh diberi awalan status dan nama spesies; isi fotonya tidak diubah.

## 3. Ringkasan data

| Split | Tahun | Gambar | Observasi | Kelas | Gambar beracun | Observasi beracun |
|---|---|---|---|---|---|---|
| Latih | 1963–2021 | 46.842 | 25.786 | 215 | 5.843 | 3.491 |
| Validasi | 2022 | 9.412 | 4.687 | 193 | 1.742 | 944 |
| Uji | 2023 | 10.738 | 5.531 | 196 | 1.823 | 1.012 |

Pembagian mengikuti pembagian resmi berdasarkan tahun. Subset DNA-test tidak dipakai. Satu observasi dapat memiliki beberapa foto, dan evaluasi dilakukan per observasi.

## 4. Spesies yang ditandai beracun

| Spesies | category_id | Observasi latih | Observasi validasi | Observasi uji |
|---|---|---|---|---|
| Amanita muscaria | 33 | 967 | 360 | 219 |
| Mycena rosea | 109 | 526 | 135 | 132 |
| Agaricus xanthodermus | 24 | 358 | 89 | 101 |
| Amanita pantherina | 35 | 306 | 111 | 85 |
| Amanita phalloides | 36 | 287 | 65 | 161 |
| Amanita virosa | 43 | 231 | 34 | 50 |
| Amanita citrina | 26 | 179 | 36 | 138 |
| Amanita porphyria | 37 | 172 | 32 | 60 |
| Clitocybe rivulosa | 58 | 168 | 26 | 27 |
| Amanita gemmata | 30 | 137 | 24 | 16 |
| Russula emetica | 149 | 112 | 25 | 11 |
| Agaricus moelleri | 19 | 38 | 6 | 9 |
| Amanita regalis | 38 | 10 | 1 | 3 |

## 5. Keterbatasan label

- Label beracun diambil dari kolom `poisonous` dataset. Menurut paper dataset, jamur tidak layak makan juga diberi label beracun, tetapi data Mini tampak tidak konsisten (hanya 1 dari 62 kelas Mycena). Karena itu dipakai istilah "ditandai beracun".
- `poisonous = 0` berarti tidak ditandai beracun, **bukan** berarti aman dimakan.
- Label spesies memakai `category_id`, bukan nama, karena ada lima nama spesies yang masing-masing mencakup dua `category_id`.

## 6. Cara dipakai dalam penelitian

1. Sisi terpanjang gambar diubah menjadi 224 piksel, lalu diberi padding menjadi 224 × 224 tanpa pemotongan.
2. Fitur diekstrak dengan DINOv2-S beku (384 dimensi).
3. Lapisan linear dilatih pada data latih. Pengaturan dan kalibrasi ditentukan pada data validasi.
4. Data uji hanya dipakai untuk evaluasi akhir.

Gambar diletakkan di `FungiTastic/FungiTastic-Mini/<split>/300p/` dan metadata asli di `FungiTastic/metadata/FungiTastic-Mini/`.
