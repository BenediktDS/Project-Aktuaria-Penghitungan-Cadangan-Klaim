# Project Aktuaria: Penghitungan Cadangan Klaim (Mack Chain Ladder + Inflation Adjustment)

Proyek portofolio aktuaria untuk mengestimasi cadangan klaim (*claims reserves*) per tahun kejadian (*accident year*) menggunakan **Mack Chain Ladder** yang dilengkapi **penyesuaian inflasi (inflation adjustment)**, serta mengevaluasi ketidakpastian cadangan (*standard error* / *reserve risk*).

> **Status:** Fase 1 (In Progress) — Fokus pada fondasi segitiga klaim, estimasi cadangan berbasis Mack Chain Ladder, dan kerangka penyesuaian inflasi.

---

## Ringkasan Tujuan & Nilai Bisnis
- Mengestimasi kewajiban klaim yang masih berjalan (*outstanding claim liabilities*) per *accident year*.
- Mengukur volatilitas/ketidakpastian estimasi cadangan melalui pendekatan stokastik Mack (bukan sekadar *point estimate*).
- Menguji sensitivitas cadangan terhadap asumsi inflasi klaim (*claims inflation*) dan membandingkan hasilnya dengan *posted reserves* (jika tersedia di dataset).
- Menyusun *case study / pitch deck* singkat agar mudah dipahami oleh praktisi aktuaria dan *hiring manager*.

---

## Dataset & Variabel Kunci
Analisis ini merujuk pada struktur data perkembangan klaim asuransi umum historis lintas *accident year* dan periode pengembangan (*development lag*), dengan variabel utama:
- Identitas & waktu: `Insurance Group Code`, `Insurance Group Name`, `Accident Year`, `Development Year`, `Development Lag`
- Kerugian, premi & cadangan: `Incurred Losses`, `Cumulative Paid Losses`, `Bulk Losses`, `Earned Premium`, `Posted Reserves`

> **Catatan Data:** Pastikan asal dataset (`workers_compensation.csv` / sumber hulu) dan syarat lisensi distribusinya telah diverifikasi sebelum publikasi luas atau penggunaan komersial.

---

## Metodologi (Fase 1)
1. **Data Cleaning & Triangle Construction**
   - Validasi tipe data, nilai negatif/anomali, dan kelengkapan *accident year* × *development lag*.
   - Penyusunan *cumulative loss triangle* (berbasis *paid* dan/atau *incurred* losses).
2. **Inflation Adjustment (Kerangka Awal)**
   - Menyelaraskan nilai historis ke basis mata uang/tingkat harga yang konsisten (atau memisahkan asumsi inflasi *on-level* / *severity trend*) sebelum/sesudah proyeksi *development factor*, lalu mendokumentasikan risiko *double-counting* inflasi yang sudah tercermin di *triangle*.
3. **Mack Chain Ladder**
   - Menghitung *age-to-age link ratios* ($f_j$) dan proyeksi *ultimate claims* per *accident year*.
   - Menghitung estimasi cadangan per tahun ($\hat{R}_i$) serta *Mack standard error* ($\text{s.e.}(\hat{R}_i)$) dan *total reserve risk*.
4. **Diagnostic & Comparison**
   - Uji asumsi Mack (independensi antar *accident year*, stabilitas *link ratio*, dan *calendar year effect* yang sering berkaitan dengan inflasi).
   - Perbandingan hasil terhadap *posted reserves* dan *loss ratio* (`Earned Premium`).

---

## Roadmap Proyek
- [x] **Fase 1 (Aktif):** *Setup* repo, `README.md`, *loss triangle*, Mack Chain Ladder + *inflation adjustment*, dan *diagnostic checks*.
- [ ] **Fase 2:** Perbandingan metode lanjutan (mis. *Bornhuetter-Ferguson* / *Cape Cod* atau segmentasi grup/lini usaha).
- [ ] **Fase 3:** *Pitch deck* / *executive summary* (PDF/slides) + ringkasan temuan untuk aplikasi magang.

---

## Struktur Repositori (Rencana)
```text
├── data/                  # Dataset (cek izin distribusi sebelum upload)
├── notebooks/             # Eksplorasi & eksperimen modeling
├── src/                   # Modul Python (triangle, mack, inflation adjustment)
├── outputs/               # Tabel cadangan, metrik error, ringkasan sensitivitas
├── visualizations/        # Grafik triangle, tren inflasi, distribusi cadangan
├── pitch_deck/            # Ringkasan slide/PDF untuk praktisi
├── LICENSE                # Lisensi proyek / referensi
└── README.md
