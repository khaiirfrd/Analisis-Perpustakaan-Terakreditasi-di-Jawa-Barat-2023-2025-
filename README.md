# Analysis of Accredited Libraries in West Java (2023–2025)

Proyek analisis data dan pembuatan *dashboard* dengan menggunakan **Microsoft Excel** dan **Power Query** dari data jumlah perpustakaan terakreditasi di Jawa Barat tahun 2023–2025.

## Dashboard Preview
![Dashboard Preview](dashboard-preview.png)

## Key Insights
- **Ketimpangan Wilayah:** Terdapat ketimpangan jumlah perpustakaan terakreditasi antara Kabupaten Pangandaran dan Kota Bandung, yaitu 300 perpustakaan dengan rasio ketimpangan sebesar 17,67%.
- **Dominasi Jenis Perpustakaan:** Perpustakaan sekolah mendominasi sebaran perpustakaan terkareditasi di Jawa Barat.
- **Status Akreditasi:** Perpustakaan terakreditasi dengan predikat A hanya sebesar 11,3% dari total keseluruhan, sedangkan predikat C mendominasi sebaran.

## Tools & Features Used
- **Power Query:** Menggabungkan dan membersihkan data tahunan (`2023`–`2025`) secara otomatis.
- **Pivot Table & Slicer:** Agregasi berdasarkan kabupaten/kota dan predikat akreditasi.
- **Data Visualization:** Bar chart perbandingan peringkat daerah dan donut chart komposisi jenis perpustakaan.

## Repository Structure
- `Analisis3.xlsx` — File utama berisi query Power Query, Pivot Table, dan Dashboard.
- `dashboard-preview.png` — Tampilan statis dashboard.
- `dataset/` — Data mentah tahunan Perpustakaan Jawa Barat (2023–2025).
