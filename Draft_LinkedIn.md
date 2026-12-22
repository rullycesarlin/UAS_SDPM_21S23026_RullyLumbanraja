# Draft portofolio LinkedIn

**Skor 99,8% yang ternyata menipu**

Untuk proyek akhir mata kuliah Sains Data dan Pembelajaran Mesin di Institut Teknologi Del, saya membangun model yang mengenali keausan katup hidraulik dari sinyal sensor.

Awalnya F1 mencapai 0,998. Setelah siklus yang hampir kembar tidak lagi tercampur antara data latih dan uji, skor Random Forest turun menjadi 0,690. Masalahnya ada pada cara membagi data.

Yang saya kerjakan:
- Mengolah data nyata dari rig uji ZeMA: 1.449 siklus dan 9 sensor
- Membandingkan Regresi Logistik, Random Forest, MLP, CNN 1D, dan GRU
- Menjalankan 14 eksperimen dan membuat dashboard keputusan

Hasilnya, CNN 1D mencapai F1 0,986 pada kombinasi kondisi baru. Saat pendingin hampir gagal, F1 turun menjadi 0,420. Karena itu rekomendasi saya menempatkan model sebagai alat prioritas, dengan keputusan akhir tetap di tangan teknisi.

Bagian yang paling mengubah cara saya melihat model: ketika sinyal bergeser satu detik, model hanya menebak satu kelas, tetapi tetap sangat yakin.

Data: Helwig dkk. (2015), UCI, CC BY 4.0
Kode: https://github.com/rullycesarlin/UAS_SDPM_21S23026_RullyLumbanraja 

#DataScience #PredictiveMaintenance #DeepLearning #ManajemenRekayasa
