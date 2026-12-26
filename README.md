# Analisis Tren dan Gejolak Harga Cabai di Jawa Tengah (2023–2026)

## Latar belakang
Harga cabai sering naik-turun tajam. Proyek ini mencoba menjawab:
1. Bagaimana tren dan pola bulanan harga cabai merah dan rawit?
2. Seberapa besar gejolaknya tiap tahun?
3. Apakah harga selalu naik menjelang Lebaran?
4. Apakah ARIMA lebih akurat daripada tebakan sederhana (naive)?

## Data
- Sumber: [PIHPS Nasional, Bank Indonesia](https://www.bi.go.id/hargapangan)
- Cakupan: Provinsi Jawa Tengah, pasar tradisional
- Periode: 2 Januari 2023 – 25 Desember 2026, harian (hari kerja)
- Satuan: rupiah per kilogram

## Metode dan tools
- Pembersihan data: pandas
- Eksplorasi: rata-rata bergerak 30 hari kerja, boxplot bulanan, koefisien variasi
- Efek Lebaran: rata-rata 14 hari sebelum Lebaran dibandingkan 30 hari sebelumnya
- Prediksi: data mingguan cabai rawit, naive dan ARIMA, dievaluasi dengan MAPE
- Tools: Python (pandas, numpy, matplotlib, seaborn, statsmodels), Google Colab

## Temuan utama
- Kedua komoditas cenderung mahal di akhir hingga awal tahun.
- Koefisien variasi per tahun:

| Tahun | Cabai merah | Cabai rawit |
|---|---|---|
| 2023 | 33,7% | 34,9% |
| 2024 | 37,8% | 24,9% |
| 2025 | 20,0% | 33,3% |
| 2026 | 24,9% | 18,0% |

- Perubahan harga menjelang Lebaran tidak konsisten:

| Tahun | Cabai merah | Cabai rawit |
|---|---|---|
| 2023 | +8,5% | −32,3% |
| 2024 | −35,7% | −27,1% |
| 2025 | +2,6% | +5,7% |
| 2026 | +14,9% | +4,1% |

- Prediksi cabai rawit (MAPE, makin kecil makin baik):

| Skenario uji | Naive | ARIMA |
|---|---|---|
| 12 minggu terakhir sekaligus | 3,5% | 10,3% |
| Berulang selama setahun, 4 minggu ke depan | 11,8% | 10,8% |

ARIMA sedikit lebih baik pada uji berulang, tetapi keunggulannya belum konsisten.

## Keterbatasan
- Data hanya tingkat provinsi; kabupaten yang ingin diteliti tidak tersedia di PIHPS.
- Hanya ada empat kejadian Lebaran dan belum dilakukan uji statistik.
- Urutan ARIMA dipilih dari data yang sebagian ikut diuji ulang, sehingga hasilnya mungkin terlalu optimis.
- Model belum memakai faktor luar seperti curah hujan atau pasokan.

## Cara menjalankan
1. Buka notebook di Google Colab.
2. Unggah file data ke panel Files.
3. Jalankan semua cell (Runtime → Run all).

## Pengembangan selanjutnya
Mencoba SARIMAX dengan data curah hujan BMKG dan penanda hari besar.
