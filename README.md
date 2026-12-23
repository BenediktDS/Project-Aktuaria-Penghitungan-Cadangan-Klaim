![Repository Banner](visualizations/repository_banner.png)

# Project Aktuaria: Penghitungan Cadangan Klaim (Mack Chain Ladder + Inflation Adjustment)

![Python](https://img.shields.io/badge/Python-3.13-blue)
![Pandas](https://img.shields.io/badge/Pandas-Data%20Analysis-orange)
![Chain Ladder](https://img.shields.io/badge/Method-Chain%20Ladder-success)
![Mack Chain Ladder](https://img.shields.io/badge/Method-Mack%20Chain%20Ladder-success)
![Inflation Adjustment](https://img.shields.io/badge/Feature-Inflation%20Adjustment-informational)
![Status](https://img.shields.io/badge/Status-In%20Progress%20%28Fase%201%29-yellow)

## Executive Summary

Proyek portofolio aktuaria ini menyajikan alur kerja penghitungan cadangan klaim (*claims reserving*) berbasis Python secara menyeluruh, dengan menggabungkan pendekatan deterministik dan stokastik.

Menggunakan **Chain Ladder** serta **Mack Chain Ladder dengan penyesuaian inflasi (*inflation adjustment*)**, analisis ini mengestimasi kewajiban klaim yang masih berjalan (*outstanding claim liabilities*), mengukur ketidakpastian cadangan (*reserve uncertainty*), dan membandingkan hasilnya terhadap *Bornhuetter-Ferguson* serta *Cape Cod* pada fase lanjutan.

Dirancang menyerupai *engagement* aktuaria di dunia nyata, repositori ini menyatukan audit data, pembersihan, eksplorasi, pemodelan, validasi, dan interpretasi bisnis ke dalam proses yang transparan serta dapat direproduksi.

## Business Problem

Perusahaan asuransi wajib mengestimasi nilai klaim yang sudah terjadi tetapi belum sepenuhnya diselesaikan. Estimasi ini, yang disebut **cadangan klaim**, sangat krusial untuk menjaga stabilitas keuangan, memenuhi ketentuan regulator, dan memastikan kewajiban kepada pemegang polis dapat dipenuhi.

Cadangan yang terlalu kecil (*under-reserving*) berisiko memicu tekanan solvensi, sedangkan cadangan yang terlalu besar (*over-reserving*) dapat menekan profitabilitas dan mendistorsi kinerja keuangan. Karena itu, proyek ini menunjukkan bagaimana teknik aktuaria di Python dapat menghasilkan estimasi cadangan yang terukur sekaligus transparan bagi pengambil keputusan.

## Business Questions

Proyek ini menjawab beberapa pertanyaan bisnis dan aktuaria utama:

- Berapa estimasi kewajiban klaim yang masih berjalan (*outstanding claim liabilities*) per tahun kejadian (*accident year*)?
- Tahun kejadian mana yang paling besar menyumbang risiko cadangan?
- Seberapa andal estimasi cadangan deterministik dibandingkan `PostedReserves2007`?
- Bagaimana **Mack Chain Ladder + inflation adjustment** memperbaiki penilaian cadangan dengan mengukur ketidakpastian dan sensitivitas tren harga?
- Bagaimana perbedaan hasil antar metode (*Chain Ladder*, *Bornhuetter-Ferguson*, *Cape Cod*, dan *Mack Chain Ladder*) memengaruhi keputusan aktuaria?

## Business Objectives

Proyek ini bertujuan mendukung keputusan *reserving* dengan:

- Mengestimasi cadangan klaim per *accident year* dan mengevaluasi kecukupannya terhadap `PostedReserves2007`.
- Menganalisis pola perkembangan klaim historis serta anomali data (termasuk nilai negatif pada kerugian/premi).
- Menyusun *cumulative loss triangle* (`CumPaidLoss` dan/atau `IncurredLosses`).
- Menghitung *age-to-age development factors*, *selected factors*, dan *cumulative development factors* (CDFs).
- Menerapkan kerangka penyesuaian inflasi (*inflation adjustment*) dan menguji sensitivitas skenario inflasi.
- Mengestimasi *ultimate losses* dan *outstanding reserves*.
- Mengukur ketidakpastian cadangan (*Mack standard error* & *total reserve risk*).
- Menyediakan alur kerja terdokumentasi dari Fase 1 hingga Fase 9 untuk portofolio dan kebutuhan magang.

## Dataset

Analisis menggunakan dataset historis perkembangan klaim asuransi umum (*workers compensation*) pada `data/workers_compensation.csv` (**12.100 baris**, **13 kolom**, mencakup **132 grup asuransi**, tanpa *missing values*).

Rentang waktu dan variabel utama pada dataset:

- **Periode:** `AccidentYear` 1998–2007, `DevelopmentYear` 1998–2016, `DevelopmentLag` 1–10
- **Identitas & indikator:** `GRCODE`, `GRNAME`, `Single`
- **Kerugian & cadangan:** `IncurredLosses`, `CumPaidLoss`, `BulkLoss`, `PostedReserves2007`
- **Premi:** `EarnedPremDIR`, `EarnedPremCeded`, `EarnedPremNet`

Fokus awal proyek berada pada portofolio **`Allstate Ins Co Grp`** (`GRCODE` 86) sebagai *baseline*, sebelum diperluas ke perbandingan lintas grup.

> **Catatan Kualitas Data & Lisensi:** Terdapat nilai negatif pada beberapa baris kerugian dan premi yang perlu diaudit sebelum membentuk *triangle*. Pastikan asal dataset dan izin distribusinya terverifikasi sebelum publikasi luas atau penggunaan komersial.

## Analytical Methodology

Proyek ini mengikuti alur kerja aktuaria terstruktur yang selaras dengan praktik *reserving* asuransi umum sekaligus dipetakan ke **Fase 1–9**.

```text
                 HISTORICAL CLAIMS DATA
                          │
                          ▼
              Data Audit & Validation
                          │
                          ▼
              Portfolio Familiarisation
                          │
                          ▼
         Construction of Paid Loss Triangle
                          │
                          ▼
            Inflation Adjustment Check
                          │
                          ▼
         Age-to-Age Development Factors
                          │
                          ▼
        Selection of Development Factors
                          │
                          ▼
     Cumulative Development Factors (CDFs)
                          │
                          ▼
          Ultimate Loss Estimation
                          │
                          ▼
     Outstanding Reserve Estimation
                          │
                          ▼
   Mack Chain Ladder Uncertainty Analysis
                          │
                          ▼
  BF / Cape Cod Benchmark & Sensitivity
                          │
                          ▼
 Business Interpretation & Actuarial Report


### Workflow Stages

| Stage | Phase Mapping | Purpose |
|-------|---------------|---------|
| **Project Definition** | Fase 1 | Menentukan masalah, tujuan, ruang lingkup, dan metode (`docs/project_brief.md`). |
| **Data Acquisition** | Fase 2 | Mengumpulkan dan memverifikasi dataset mentah (`data/workers_compensation.csv`). |
| **Data Audit & Validation** | Fase 3 | Memeriksa dimensi, *missing values*, duplikasi, distribusi, dan anomali (`docs/data_audit_report.md`, `docs/data_dictionary.md`). |
| **Data Cleaning & Preparation** | Fase 4 | Merapikan format, menangani anomali/nilai negatif, dan menyiapkan dataset analisis. |
| **Exploratory Data Analysis (EDA)** | Fase 5 | Menganalisis distribusi, tren, *reporting delay*, dan *severity* (`visualizations/`). |
| **Actuarial Modelling** | Fase 6 | Menyusun *triangle*, memilih *development factors*, lalu menjalankan *Chain Ladder*, *Mack Chain Ladder + inflation adjustment*, *BF*, dan *Cape Cod*. |
| **Model Validation** | Fase 7 | Membandingkan metode, menganalisis residual/ketidakpastian, dan melakukan *sensitivity analysis*. |
| **Interpretation & Reporting** | Fase 8 | Menjelaskan perbedaan hasil, implikasi cadangan, dan keterbatasan model (`reports/`). |
| **Publication & Presentation** | Fase 9 | Merapikan repo, dokumentasi, visualisasi utama, dan *pitch deck* untuk rekruter/praktisi. |

## Actuarial Methods

### Deterministic Reserving

- Chain Ladder Method
- Bornhuetter–Ferguson (BF) Method *(Fase 6+)*
- Cape Cod Method *(Fase 6+)*

### Stochastic & Adjusted Reserving

- Mack Chain Ladder Method
- Inflation Adjustment / Sensitivity Framework

## Technologies Used

- Python
- Pandas
- NumPy
- Matplotlib
- Chainladder (Python Library)
- Jupyter Notebook

## Repository Structure

```text
Project-Aktuaria-Penghitungan-Cadangan-Klaim/
│
├── data/
├── docs/
├── notebooks/
├── src/
├── outputs/
├── reports/
├── visualizations/
├── pitch_deck/
├── LICENSE
├── README.md
└── requirements.txt

### Workflow Stages

| Stage | Phase Mapping | Purpose |
|-------|---------------|---------|
| **Project Definition** | Fase 1 | Menentukan masalah, tujuan, ruang lingkup, dan metode (`docs/project_brief.md`). |
| **Data Acquisition** | Fase 2 | Mengumpulkan dan memverifikasi dataset mentah (`data/workers_compensation.csv`). |
| **Data Audit & Validation** | Fase 3 | Memeriksa dimensi, *missing values*, duplikasi, distribusi, dan anomali (`docs/data_audit_report.md`, `docs/data_dictionary.md`). |
| **Data Cleaning & Preparation** | Fase 4 | Merapikan format, menangani anomali/nilai negatif, dan menyiapkan dataset analisis. |
| **Exploratory Data Analysis (EDA)** | Fase 5 | Menganalisis distribusi, tren, *reporting delay*, dan *severity* (`visualizations/`). |
| **Actuarial Modelling** | Fase 6 | Menyusun *triangle*, memilih *development factors*, lalu menjalankan *Chain Ladder*, *Mack Chain Ladder + inflation adjustment*, *BF*, dan *Cape Cod*. |
| **Model Validation** | Fase 7 | Membandingkan metode, menganalisis residual/ketidakpastian, dan melakukan *sensitivity analysis*. |
| **Interpretation & Reporting** | Fase 8 | Menjelaskan perbedaan hasil, implikasi cadangan, dan keterbatasan model (`reports/`). |
| **Publication & Presentation** | Fase 9 | Merapikan repo, dokumentasi, visualisasi utama, dan *pitch deck* untuk rekruter/praktisi. |

## Actuarial Methods

### Deterministic Reserving

- Chain Ladder Method
- Bornhuetter–Ferguson (BF) Method *(Fase 6+)*
- Cape Cod Method *(Fase 6+)*

### Stochastic & Adjusted Reserving

- Mack Chain Ladder Method
- Inflation Adjustment / Sensitivity Framework

## Technologies Used

- Python
- Pandas
- NumPy
- Matplotlib
- Chainladder (Python Library)
- Jupyter Notebook

## Repository Structure

```text
Project-Aktuaria-Penghitungan-Cadangan-Klaim/
│
├── data/
├── docs/
├── notebooks/
├── src/
├── outputs/
├── reports/
├── visualizations/
├── pitch_deck/
├── LICENSE
├── README.md
└── requirements.txt
```

> **Catatan GitHub:** Folder kosong tidak dilacak Git; direktori di atas dibuat bertahap seiring *commit* file pada tiap fase (saat ini `data/workers_compensation.csv` dan dokumentasi di `docs/` sudah tersedia).

## Key Analytical Outputs

Analisis pada proyek ini dirancang menghasilkan luaran utama berikut:

| Analytical Output | Business Purpose |
|-------------------|------------------|
| **Cumulative Paid Loss Triangle** | Dasar analisis pola perkembangan klaim historis per `AccidentYear` dan `DevelopmentLag`. |
| **Inflation-Adjusted Triangle / Factors** | Menguji dampak tren harga/inflasi dan mencegah *double-counting* asumsi. |
| **Age-to-Age Development Factors** | Mengukur kematangan klaim antar periode pengembangan. |
| **Selected Development Factors** | Merepresentasikan *actuarial judgement* dalam pemilihan asumsi. |
| **Cumulative Development Factors (CDFs)** | Memproyeksikan klaim berjalan ke nilai *ultimate*. |
| **Estimated Ultimate Losses** | Mengestimasi total biaya klaim akhir per tahun kejadian. |
| **Outstanding Claims Reserves** | Mengukur kewajiban pembayaran klaim masa depan dan membandingkannya dengan `PostedReserves2007`. |
| **Mack Chain Ladder Reserve Estimates** | Menghasilkan estimasi cadangan stokastik beserta ketidakpastiannya. |
| **Mack Standard Errors** | Mengukur variabilitas dan keandalan estimasi cadangan. |
| **Multi-Method & Sensitivity Comparison** | Membandingkan *Chain Ladder*, *BF*, *Cape Cod*, dan skenario inflasi untuk memperkuat keputusan. |

> **Note:** Tabel hasil disimpan di `outputs/`, laporan akhir di `reports/`, dan grafik utama di `visualizations/`.

## Business Impact

Pengelolaan cadangan klaim yang akurat menopang kesehatan finansial, kepatuhan regulasi, dan perencanaan modal perusahaan asuransi.

### Business Value Delivered

- Meningkatkan transparansi estimasi *outstanding claims reserves* per tahun kejadian.
- Mendukung evaluasi kecukupan cadangan historis (`PostedReserves2007`).
- Mengkuantifikasi risiko cadangan (*reserve risk*) untuk perencanaan modal dan solvensi.
- Menguji sensitivitas terhadap inflasi klaim agar *actuarial judgement* lebih terukur.
- Menyediakan alur kerja yang dapat direproduksi dari data mentah hingga *pitch deck* magang.

## Key Visualisations

Visualisasi utama yang akan disiapkan di `visualizations/` untuk merangkum temuan inti:

### 1. Latest Paid vs Ultimate Loss by Accident Year

![Latest Paid vs Ultimate Loss](visualizations/latest_paid_vs_ultimate_loss.png)

**Insight**

Memperlihatkan selisih antara klaim kumulatif terbayar (`CumPaidLoss`) dan proyeksi *ultimate loss* tiap *accident year* sebagai dasar perhitungan cadangan.

---

### 2. Outstanding Reserve by Accident Year

![Outstanding Reserve](visualizations/Outstanding_Reserve_by_Year.png)

**Insight**

Mengidentifikasi tahun kejadian dengan kebutuhan cadangan terbesar serta membandingkannya dengan `PostedReserves2007`.

---

### 3. Chain Ladder vs Mack Reserve Estimates (with Inflation Sensitivity)

![Chain Ladder vs Mack](visualizations/chainladder_vs_mack.png)

**Insight**

Menunjukkan perbedaan estimasi deterministik dan stokastik sekaligus rentang ketidakpastian (*standard error*) dan sensitivitas inflasi.

## Model Assumptions

- Pola perkembangan klaim historis cukup mewakili perkembangan klaim di masa depan.
- Pelaporan dan penyelesaian klaim relatif konsisten antar periode.
- Perubahan praktik penanganan klaim, *underwriting*, regulasi, dan inflasi dikaji secara eksplisit (tidak diabaikan mentah-mentah).
- *Development factors* relatif stabil antar *accident year*.

## Model Limitations

- Sensitif terhadap *outlier* dan nilai negatif/penyesuaian ekstrem.
- Mengasumsikan homogenitas *development* antar *accident year*.
- Memerlukan kehati-hatian pada *inflation adjustment* agar tidak terjadi *double-counting* inflasi yang sudah tercermin di *triangle*.
- Keterbatasan *tail* karena rentang `DevelopmentLag` terbatas pada 1–10 tahun.

## Skills Demonstrated

### Actuarial Skills

- Insurance Claims Reserving
- Chain Ladder, Bornhuetter–Ferguson & Cape Cod
- Mack Chain Ladder & Reserve Uncertainty Analysis
- Loss Development Triangle Analysis
- Inflation Sensitivity & Reserve Adequacy Review

### Technical Skills

- Python Programming & Modular Workflow
- Data Auditing, Cleaning & Validation
- Exploratory Data Analysis (EDA)
- Statistical & Sensitivity Analysis
- Data Visualisation & Actuarial Reporting

## Future Improvements

- Bootstrap Chain Ladder
- Generalised Linear Models (GLMs)
- Bayesian Reserving Techniques
- Dashboard interaktif menggunakan Streamlit atau Power BI
- *Pitch deck* PDF/slides ringkas (`pitch_deck/`) untuk aplikasi magang

## Conclusion

Proyek ini memadukan fondasi *reserving* aktuaria, penyesuaian inflasi, perbandingan metode, dan dokumentasi fase demi fase dalam repositori Python yang transparan untuk kebutuhan portofolio dan magang.

## Credits, Atribusi & Lisensi

- Referensi alur kerja dan kode aktuaria terinspirasi dari `Utulu1/Actuarial-Claims-Reserving-Workflow` (Copyright (c) 2026 Onyema Anthony Utulu, **MIT License**). Sertakan salinan lisensi/pemberitahuan hak cipta asli untuk bagian kode yang diadaptasi.
- Analisis lanjutan, penyesuaian inflasi, dokumentasi Fase 1–9, dan visualisasi orisinal: Copyright (c) 2026 BenediktDS.
- *Disclaimer:* Proyek ini dibuat untuk tujuan edukasi dan portofolio; bukan opini aktuaria resmi atau nasihat hukum.

## Author

# BenediktDS

**Actuarial & Data Analytics Portfolio (Internship Applicant)**

*Transforming Claims Data into Transparent Reserve Decisions*

🌐 **GitHub:** https://github.com/BenediktDS

💼 **LinkedIn:** *[Tambahkan tautan LinkedIn]*
