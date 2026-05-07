# 📊 Laporan Praktikum: Analisis Data Penjualan

> **Mata Pelajaran:** Koding dan Kecerdasan Artifisial
> **Dataset:** `data_penjualan.csv` — 150 transaksi, 8 kolom
> **Tools:** Python · Pandas · Matplotlib · Seaborn · Scikit-learn

---

## 1. 🔍 Business Question

> **"Siapa pelanggan terbaik kita, produk apa yang paling menguntungkan, dan apakah anggaran iklan benar-benar berpengaruh pada penjualan?"**

Pertanyaan ini dipecah menjadi tiga sub-pertanyaan:

1. Kategori produk mana yang menghasilkan total penjualan tertinggi?
2. Bagaimana tren penjualan bulanan sepanjang tahun 2023?
3. Siapa pelanggan paling bernilai berdasarkan analisis RFM (*Recency, Frequency, Monetary*)?

---

## 2. 🛠️ Data Wrangling

Dataset awal memiliki **150 baris** dan **8 kolom**:  
`Order_ID`, `CustomerID`, `Order_Date`, `Product_Category`, `Quantity`, `Price_Per_Unit`, `Ad_Budget`, `Total_Sales`

### Proses Pembersihan yang Dilakukan

| Langkah | Masalah | Solusi |
| --- | --- | --- |
| Konversi tipe data | `Order_Date` bertipe string | `pd.to_datetime(..., errors='coerce')` |
| Imputasi nilai kosong | 7 baris `Total_Sales` bernilai `NaN` | Dihitung ulang: `Quantity × Price_Per_Unit` |
| Filter data tidak valid | Baris dengan `Price_Per_Unit <= 0` | Dihapus menggunakan boolean filter |
| Feature engineering | Perlu analisis bulanan | Kolom `Month` dibuat dari `Order_Date` |
| Scoring RFM | Perlu segmentasi pelanggan | Skor R/F/M dihitung dengan `pd.qcut()` skala 1–5 |

```python
# Contoh kode data wrangling utama
df['Order_Date'] = pd.to_datetime(df['Order_Date'], errors='coerce')
df['Total_Sales'] = df['Total_Sales'].fillna(df['Quantity'] * df['Price_Per_Unit'])
df = df[df['Price_Per_Unit'] > 0]
df['Month'] = df['Order_Date'].dt.to_period('M').astype(str)
```

---

## 3. 📈 Insights

### 3.1 Penjualan per Kategori Produk & Heatmap Korelasi

![Bar Chart & Heatmap](fig1_bar_heatmap.png)

**Insight — Bar Chart (kiri):**

- **Electronics** menjadi kategori dengan penjualan tertinggi sebesar **Rp 114,1 juta**, diikuti **Books** (Rp 112,9 juta) dan **Fashion** (Rp 97,5 juta).
- **Gadget** dan **Home Decor** berada di posisi terbawah dengan selisih yang cukup signifikan (~Rp 35–40 juta lebih rendah dari Electronics).
- Kategori Electronics dan Books hampir setara — menunjukkan kedua kategori ini sama-sama menjadi tulang punggung penjualan.

**Insight — Heatmap Korelasi (kanan):**

- `Price_Per_Unit` memiliki korelasi **kuat positif** terhadap `Total_Sales` (**r = 0.69**), artinya produk berharga lebih tinggi cenderung menghasilkan penjualan yang lebih besar.
- `Quantity` juga berkorelasi positif dengan `Total_Sales` (**r = 0.64**), sesuai ekspektasi — semakin banyak unit terjual, semakin besar pendapatan.
- **`Ad_Budget` hampir tidak berkorelasi** dengan `Total_Sales` (**r = 0.035**). Ini temuan penting: pengeluaran iklan tidak terbukti mendorong penjualan secara signifikan dalam data ini.

---

### 3.2 Tren Penjualan Bulanan

![Monthly Trend](fig2_monthly_trend.png)

**Insight:**

- Penjualan mencapai **puncak tertinggi di bulan Agustus 2023** (Rp 83,5 juta) — jauh melampaui bulan-bulan lainnya.
- Terdapat **lonjakan di April dan Mei** (masing-masing ~Rp 54–52 juta), kemungkinan dipicu oleh musim lebaran/promosi akhir semester.
- Bulan **Januari, Februari, dan November** menunjukkan penjualan yang lebih rendah — periode yang perlu mendapat perhatian khusus.
- Pola ini menunjukkan adanya **seasonality** yang dapat dijadikan dasar perencanaan stok dan promosi.

---

### 3.3 Segmentasi Pelanggan (Analisis RFM)

![RFM Segments](fig3_rfm_segments.png)

**Metode:** Setiap pelanggan diberi skor R/F/M skala 1–5, kemudian dijumlahkan menjadi *RFM Score* untuk segmentasi:

| Segmen | Skor Total | Jumlah Pelanggan |
| --- | --- | --- |
| 🏆 Champions | ≥ 12 | **14 pelanggan** |
| 💙 Loyal Customers | 9–11 | 11 pelanggan |
| 🌱 Potential | 6–8 | 13 pelanggan |
| ⚠️ At Risk | < 6 | 10 pelanggan |

**Top 5 Pelanggan Terbaik (berdasarkan Monetary):**

| CustomerID | Recency (hari) | Frekuensi | Total Belanja | Segmen |
| --- | --- | --- | --- | --- |
| 5015 | 21 | 6× | Rp 27.741.000 | Champions |
| 5008 | 15 | 6× | Rp 22.350.000 | Champions |
| 5035 | 53 | 6× | Rp 22.066.000 | Champions |
| 5014 | 54 | 6× | Rp 20.797.000 | Champions |
| 5044 | 18 | 7× | Rp 20.631.000 | Champions |

**Insight:** 14 pelanggan *Champions* (~29% dari total 48 pelanggan) kemungkinan besar menyumbang porsi penjualan yang sangat dominan — prinsip Pareto 80/20 berlaku di sini.

---

## 4. 💡 Recommendation

Berdasarkan temuan di atas, berikut rekomendasi strategis untuk perusahaan:

### 🎯 1. Fokus pada Pelanggan Champions & Loyal

Berikan **program loyalitas eksklusif** (diskon khusus, early access produk baru, atau reward poin) kepada 14 pelanggan *Champions* dan 11 pelanggan *Loyal*. Biaya retensi jauh lebih rendah dibanding akuisisi pelanggan baru.

### 📦 2. Maksimalkan Stok Electronics & Books di Bulan Strategis

Siapkan **stok dan kampanye promosi lebih besar** di bulan April, Mei, dan terutama **Agustus** — tiga bulan dengan penjualan tertinggi. Manfaatkan momentum musim panas dan periode promosi mid-year.

### 💰 3. Evaluasi Efektivitas Anggaran Iklan

Korelasi `Ad_Budget` vs `Total_Sales` yang nyaris nol (r = 0.035) adalah **sinyal bahwa strategi iklan saat ini perlu dievaluasi**. Alokasikan ulang anggaran iklan ke channel yang lebih terukur (e.g., targeted digital ads, program referral dari pelanggan Champions).

### 🚨 4. Program Re-engagement untuk Pelanggan At Risk

10 pelanggan *At Risk* perlu segera dihubungi dengan penawaran spesial (voucher, reminder produk favorit) sebelum benar-benar churn. Intervensi lebih mudah dilakukan sebelum mereka sepenuhnya tidak aktif.

### 📉 5. Strategi Khusus untuk Kategori Gadget & Home Decor

Kedua kategori ini secara konsisten berada di bawah Electronics dan Books. Pertimbangkan **bundling produk**, kerjasama dengan influencer niche, atau evaluasi apakah harga sudah kompetitif di pasar.

---

## 📁 Struktur File

```Analisis Penjualan
├── README.md                   ← Laporan ini
├── analisis_penjualan.ipynb    ← Notebook analisis lengkap
├── data_penjualan.csv          ← Dataset mentah (150 transaksi)
├── fig1_bar_heatmap.png        ← Visualisasi kategori & korelasi
├── fig2_monthly_trend.png      ← Tren penjualan bulanan
└── fig3_rfm_segments.png       ← Distribusi segmen pelanggan RFM
```

---
