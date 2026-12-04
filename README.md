# Klasifikasi Jenis dan Warna Pakaian — Hology 7.0

Penandaan otomatis atribut produk pakaian dari foto untuk kompetisi Data Mining Hology 7.0 (FILKOM Universitas Brawijaya, 2024): **jenis** (2 kelas) dan **warna** (5 kelas).

## Data
777 gambar latih berlabel (`train.csv`): jenis 476 vs 301 gambar; warna 116–234 gambar per kelas. 334 gambar uji.

## Metode
Satu model per label (bukan ensemble):
- Jenis: ResNet-152 pralatih ImageNet.
- Warna: DenseNet-121 pralatih ImageNet.

Pelatihan dua tahap dengan fastai (kepala model dulu, lalu seluruh jaringan dengan learning rate diskriminatif dan one-cycle), augmentasi, early stopping, dan test-time augmentation 5 kali saat prediksi.

## Hasil (validasi acak 20%, 155 gambar, epoch terakhir)
| Label | Akurasi validasi |
|---|---|
| Jenis | 95,5% |
| Warna | 98,1% |

Skor leaderboard: _belum dicatat_.

## Keterbatasan
- Satu pembagian validasi kecil: 1 gambar mengubah akurasi sekitar 0,6 poin.
- Callback "SWA" di notebook hanya mengumpulkan bobot tanpa menerapkannya, jadi tidak ikut memengaruhi model akhir.

## Menjalankan
`ensembled_resnetdensenet.ipynb` dibuat di Google Colab; ubah path `/content/drive/MyDrive/HOLOGY/...` ke folder `train/` dan `test/` di repo ini.
