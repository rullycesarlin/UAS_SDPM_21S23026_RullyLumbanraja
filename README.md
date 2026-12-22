# Diagnosis Kondisi Katup Hidraulik dengan Deep Learning

Proyek UAS 21S4104 Sains Data dan Pembelajaran Mesin, TA 2026/2027
Rully Cesarlin Lumbanraja (21S23026), S-1 Manajemen Rekayasa, Institut Teknologi Del

## Ringkasan
Model mengenali empat tingkat kondisi katup hidraulik (100, 90, 80, 73%) dari sinyal sensor satu siklus 60 detik. Hasilnya dipakai untuk memilih tindakan: ganti sekarang, jadwalkan, pantau, atau lanjut.

| Model | F1 validasi silang (per blok) | F1 blok uji | F1 rata-rata antarfase |
|---|---|---|---|
| Regresi Logistik | 0,827 | 0,898 | 0,705 |
| Random Forest | 0,918 | 0,996 | 0,835 |
| MLP | 0,916 | 0,976 | 0,807 |
| **CNN 1D (terpilih)** | 0,967 | 0,986 | 0,804 |
| GRU | 0,970 | 0,997 | 0,779 |

**Catatan perbandingan:** semua model memakai prapemrosesan yang sama. Regresi Logistik tanpa pemusatan sinyal (14 sensor) mencapai 0,988 per blok, jadi deep learning tidak terbukti lebih unggul secara umum.

**Batas penting:** F1 CNN 1D turun ke 0,420 saat pendingin hampir gagal (3%), dan ke 0,100 bila sinyal bergeser satu detik.

## Struktur folder
```
notebooks/   notebook lengkap beserta output
src/         kode Python yang sama dalam bentuk skrip
data/        data ringkas 1 Hz dan catatan eksperimen
model/       bobot CNN 1D, penskala, konfigurasi
gambar/      grafik hasil notebook
docs/        laporan, slide, dashboard, dokumentasi teknis
pelengkap_sintetis/  latihan pada data SINTETIS AI4I 2020
```

## Menjalankan proyek
```bash
pip install -r requirements.txt
python src/uas_sdpm_katup_hidraulik.py
```
Skrip dan notebook mencari `data/hidraulik_1hz.npz` di folder utama proyek. Jika tidak ada, data mentah (sekitar 540 MB) diunduh otomatis. Waktu jalan sekitar 30 menit pada dua inti CPU.

## Data dan lisensi
Helwig, N., Pignanelli, E., & Schütze, A. (2015). *Condition monitoring of hydraulic systems* [Dataset]. UCI Machine Learning Repository. https://doi.org/10.24432/C5CW21 (CC BY 4.0). Perubahan: sinyal dirata-ratakan menjadi 1 Hz.

Data pelengkap: AI4I 2020 Predictive Maintenance Dataset, https://doi.org/10.24432/C5HS5C (CC BY 4.0, **sintetis**).

## Keterbatasan
Data berasal dari satu rig uji laboratorium. Biaya pada dashboard adalah asumsi simulasi. Model tidak boleh dipakai tanpa pemeriksaan manusia.
