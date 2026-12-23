# Project Aktuaria: Penghitungan Cadangan Klaim (Mack Chain Ladder + Inflation Adjustment)

Proyek portofolio aktuaria untuk mengestimasi kewajiban klaim yang masih berjalan (*outstanding claim liabilities* / cadangan klaim) per tahun kejadian (*accident year*) menggunakan dataset *workers compensation* historis, dengan fokus awal pada **Mack Chain Ladder + inflation adjustment**, lalu diperluas ke perbandingan metode aktuaria (*Chain Ladder*, *Bornhuetter-Ferguson*, *Cape Cod*), validasi model, dan *pitch deck* untuk kebutuhan magang.

> **Status:** Fase 1–9 Terencana (End-to-End Portfolio Workflow) — Fokus awal pada *project brief*, audit data `workers_compensation.csv`, segitiga klaim, dan estimasi cadangan berbasis Mack Chain Ladder dengan penyesuaian inflasi.

---

## Ringkasan Tujuan & Nilai Bisnis
- Mengestimasi cadangan klaim per *accident year* dan membandingkannya dengan `PostedReserves2007`.
- Mengukur ketidakpastian cadangan (*standard error* / *reserve risk*) serta sensitivitas terhadap asumsi inflasi klaim.
- Membandingkan beberapa pendekatan *reserving* agar praktisi dan *hiring manager* dapat menilai *trade-off* model secara transparan.
- Menyajikan hasil dalam bentuk *repository* yang rapi, laporan teknis, dan *case study / pitch deck* singkat.

---

## Dataset & Variabel Kunci
File `data/workers_compensation.csv` memuat **12.100 baris** dan **13 kolom** mencakup **132 grup asuransi** (termasuk `Allstate Ins Co Grp`), tanpa *missing values*:
- **Rentang waktu:** `AccidentYear` 1998–2007, `DevelopmentYear` 1998–2016, `DevelopmentLag` 1–10.
- **Identitas & indikator:** `GRCODE`, `GRNAME`, `Single`.
- **Kerugian & cadangan:** `IncurredLosses`, `CumPaidLoss`, `BulkLoss`, `PostedReserves2007`.
- **Premi:** `EarnedPremDIR`, `EarnedPremCeded`, `EarnedPremNet`.

> **Catatan Kualitas Data & Lisensi:** Terdapat nilai negatif pada beberapa baris kerugian dan premi (perlu diaudit sebelum membentuk *cumulative loss triangle* agar tidak mendistorsi *link ratio*). Pastikan asal dataset dan syarat lisensi distribusinya telah diverifikasi sebelum publikasi luas atau penggunaan komersial.

---

## Project Development Workflow (Fase 1 – Fase 9)

### Fase 1 — Project Definition
- Menentukan masalah bisnis, tujuan proyek, ruang lingkup portofolio (fokus awal `Allstate Ins Co Grp` / `GRCODE` 86, lalu komparasi grup), serta metode aktuaria yang dievaluasi.
- **Output:** `docs/project_brief.md`

### Fase 2 — Data Acquisition
- Mengumpulkan dan memverifikasi asal dataset (`workers_compensation.csv`), jenis data (sekunder/historis industri), serta memisahkan data mentah dari hasil olahan.
- **Output:** `data/`

### Fase 3 — Data Understanding & Audit
- Menjalankan *notebook* awal untuk memeriksa dimensi, *missing values*, duplikasi, distribusi variabel, dan anomali (termasuk nilai negatif dan struktur `PostedReserves2007`).
- **Output:** `docs/data_audit_report.md`, `docs/data_dictionary.md`

### Fase 4 — Data Cleaning & Preparation
- Merapikan tipe data, menangani/mendokumentasikan nilai negatif & anomali, memvalidasi konsistensi tahun/lag serta nilai klaim, dan membentuk dataset analisis siap *triangle*.
- **Output:** Dataset bersih dan tervalidasi di `data/processed/` (atau `outputs/`)

### Fase 5 — Exploratory Data Analysis (EDA)
- Menganalisis distribusi klaim, frekuensi/indikator, tren per `AccidentYear`, pola *development lag*/*reporting delay*, dan karakteristik *severity* serta rasio premi.
- **Output:** Grafik EDA di `visualizations/`

### Fase 6 — Actuarial Modelling
- Membangun *cumulative loss triangle*, memilih *development factor*, menerapkan **Mack Chain Ladder + inflation adjustment**, serta membandingkan dengan *Chain Ladder*, *Bornhuetter-Ferguson*, dan *Cape Cod*.
- **Output:** Tabel hasil perhitungan, cadangan, dan *standard error* di `outputs/`

### Fase 7 — Model Validation
- Membandingkan hasil antar metode, menguji akurasi bila menggunakan validasi/data sintetis, menganalisis residual & ketidakpastian, serta menjalankan *sensitivity analysis* (termasuk skenario inflasi).
- **Output:** Ringkasan validasi dan grafik perbandingan di `outputs/` & `visualizations/`

### Fase 8 — Interpretation & Reporting
- Menjelaskan perbedaan hasil antar metode, penyebabnya, implikasi terhadap cadangan klaim & *adequacy* (`PostedReserves2007`), serta keterbatasan model.
- **Output:** Laporan akhir di `reports/`

### Fase 9 — Publication & Presentation
- Merapikan struktur *repository*, melengkapi `README.md`, menyiapkan visualisasi utama & *pitch deck* (PDF/slides), mendokumentasikan instalasi/cara menjalankan kode, dan memublikasikan ke GitHub.
- **Output:** Repository portofolio di `https://github.com/BenediktDS/Project-Aktuaria-Penghitungan-Cadangan-Klaim` & `pitch_deck/`

---

## Struktur Repositori
```text
├── data/                  # Data mentah (workers_compensation.csv) & data tervalidasi
├── docs/                  # project_brief.md, data_audit_report.md, data_dictionary.md
├── notebooks/             # Notebook audit, EDA, modelling, dan validasi
├── src/                   # Modul Python (cleaning, triangle, inflation, reserving models)
├── outputs/               # Tabel cadangan, metrik validasi, sensitivitas
├── reports/               # Laporan akhir (Fase 8)
├── visualizations/        # Grafik EDA, triangle, tren inflasi, perbandingan model
