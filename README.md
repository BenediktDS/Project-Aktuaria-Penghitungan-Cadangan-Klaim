# Project Aktuaria: Penghitungan Cadangan Klaim (Mack Chain Ladder + Inflation Adjustment)

Proyek portofolio aktuaria untuk mengestimasi cadangan klaim (*claims reserves*) per tahun kejadian (*accident year*) menggunakan **Mack Chain Ladder** yang dilengkapi **penyesuaian inflasi (inflation adjustment)**, serta mengevaluasi ketidakpastian cadangan (*standard error* / *reserve risk*).

> **Status:** Fase 1 (In Progress) — Fokus pada fondasi segitiga klaim, estimasi cadangan berbasis Mack Chain Ladder, dan kerangka penyesuaian inflasi.

---

## Ringkasan Tujuan & Nilai Bisnis
- Mengestimasi kewajiban klaim yang masih berjalan (*outstanding claim liabilities*) per *accident year*.
- Mengukur volatilitas/ketidakpastian estimasi cadangan melalui pendekatan stokastik Mack (bukan sekadar *point estimate*).
- Menguji sensitivitas cadangan terhadap asumsi inflasi klaim (*claims inflation*) dan membandingkan hasilnya dengan *PostedReserves2007*.
- Menyusun *case study / pitch deck* singkat agar mudah dipahami oleh praktisi aktuaria dan *hiring manager*.

---

## Dataset & Variabel Kunci
File `data/workers_compensation.csv` berisi **12.100 baris** dan **13 kolom** mencakup **132 grup asuransi** (termasuk `Allstate Ins Co Grp`), tanpa *missing values*.
- **Rentang waktu:** `AccidentYear` 1998–2007, `DevelopmentYear` 1998–2016, `DevelopmentLag` 1–10.
- **Identitas & indikator:** `GRCODE`, `GRNAME`, `Single`.
- **Kerugian & cadangan:** `IncurredLosses`, `CumPaidLoss`, `BulkLoss`, `PostedReserves2007`.
- **Premi:** `EarnedPremDIR`, `EarnedPremCeded`, `EarnedPremNet`.

> **Catatan Kualitas Data & Lisensi:** Terdapat nilai negatif pada beberapa baris kerugian dan premi (perlu ditinjau sebelum/saat menyusun *cumulative loss triangle* agar tidak mendistorsi *link ratio* secara tidak sengaja), serta `PostedReserves2007` menjadi pembanding cadangan berbasis posisi 2007. Pastikan asal dataset dan syarat lisensi distribusinya telah diverifikasi sebelum publikasi luas atau penggunaan komersial.

---

## Fokus Portofolio (Fase 1)
- Fokus awal pada portofolio **`Allstate Ins Co Grp`** (`GRCODE` 86) untuk membangun *baseline* yang rapi.
- Setelah *pipeline* stabil, hasil cadangan dan pola *development lag* akan dibandingkan dengan grup/benchmark lain pada dataset yang sama.

---

## Metodologi (Fase 1)
1. **Data Cleaning & Triangle Construction**
   - Validasi tipe data, nilai negatif/anomali, dan kelengkapan `AccidentYear` × `DevelopmentLag`.
   - Penyusunan *cumulative loss triangle* berbasis `CumPaidLoss` dan/atau `IncurredLosses`.
2. **Inflation Adjustment (Kerangka Awal)**
   - Menyelaraskan nilai historis ke basis tingkat harga yang konsisten atau menguji skenario *severity trend* / inflasi kalender secara eksplisit.
   - Mendokumentasikan risiko *double-counting* inflasi yang sudah tercermin di *triangle*.
3. **Mack Chain Ladder**
   - Menghitung *age-to-age link ratios* ($f_j$) dan proyeksi *ultimate claims* per `AccidentYear`.
   - Menghitung estimasi cadangan per tahun ($\hat{R}_i$) serta *Mack standard error* ($\text{s.e.}(\hat{R}_i)$) dan *total reserve risk*.
4. **Diagnostic & Comparison**
   - Uji asumsi Mack (independensi antar *accident year*, stabilitas *link ratio*, dan *calendar year effect*).
   - Perbandingan hasil terhadap `PostedReserves2007` dan rasio premi (`EarnedPremNet` / `EarnedPremDIR`).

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
