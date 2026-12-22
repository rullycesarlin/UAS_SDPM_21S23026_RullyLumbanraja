# Dokumentasi Teknis

## Masukan dan keluaran
- Masukan: array `(n, 60, 9)`, 60 detik pada 1 Hz. Urutan sensor: PS1, PS2, PS3, PS4, PS5, PS6 (bar), EPS1 (W), FS1, FS2 (l/menit).
- Keluaran: probabilitas untuk kondisi 73, 80, 90, 100.

## Prapemrosesan
1. Kurangi tiap sinyal dengan median siklusnya.
2. Standardisasi per detik-sensor dengan `mu` dan `sd` dari `model/penskala.npz`.
3. Batasi nilai pada rentang -8 sampai 8.

## Memuat model
```python
import numpy as np, keras
s = np.load("model/penskala.npz")
net = keras.models.load_model("model/cnn1d_katup.keras")
x = np.load("data/hidraulik_1hz.npz")["X"][:5, :, :9]
z = np.clip((x - np.median(x, axis=1, keepdims=True) - s["mu"]) / s["sd"], -8, 8)
print(net.predict(z.astype("float32")).round(3))
```

## Konfigurasi pelatihan
Adam, learning rate 0,001, batch 32, 60 epoch, dropout 0,3, seed 42. Rincian ada di `model/konfigurasi.json`.

## Reproduksi
Seed dan operasi deterministik diaktifkan. Angka dapat sedikit berubah pada versi TensorFlow, CPU, atau GPU yang berbeda.

## Batas penggunaan
- Jangan pakai keputusan otomatis saat efisiensi pendingin mendekati gagal.
- Fungsi prediksi memeriksa bentuk dan nilai tidak hingga, tetapi **belum** memeriksa sinkronisasi waktu sensor.
- Muat berkas model hanya dari sumber tepercaya.
