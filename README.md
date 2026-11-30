# Sistem Pendukung Keputusan Pemilihan Program Studi (CRITIC–WASPAS)

Aplikasi web interaktif berbasis Sistem Pendukung Keputusan (SPK) untuk membantu calon mahasiswa mengevaluasi dan membandingkan kelayakan program studi perguruan tinggi secara objektif. Proyek ini mengintegrasikan metode **CRITIC** (*Criteria Importance Through Intercriteria Correlation*) untuk pembobotan kriteria secara statistik dan **WASPAS** (*Weighted Aggregated Sum Product Assessment*) untuk perankingan alternatif.

Studi kasus pada repositori ini mencakup **50 program studi jenjang Sarjana rumpun Saintek di Universitas Gadjah Mada (UGM)** berdasarkan data acuan UTBK 2024.

---

## Fitur Utama Aplikasi Web

- **Simulasi 2 Pilihan Prodi:** Meniru skema pemilihan maksimal 2 program studi agar pengguna dapat membandingkan dua opsi jurusan secara berdampingan.
- **Evaluasi Skor Target UTBK:** Menandai status kelayakan setiap program studi secara otomatis (*Aman*, *Mendekati*, atau *Tidak memenuhi*) berdasarkan perbandingan nilai UTBK pengguna terhadap *passing grade* dan skor minimum.
- **Filter & Pencarian Cepat:** Memudahkan eksplorasi 50 program studi berdasarkan kata kunci nama prodi maupun status kelayakan.
- **Simulasi Eksplorasi Otomatis:** Opsi untuk meranking seluruh program studi yang skor minimumnya tidak melebihi target nilai UTBK pengguna (ketika belum ada slot prodi yang dipilih).
- **Transparansi Bobot & Skor Utilitas ($Q$):** Menampilkan bobot objektif hasil perhitungan CRITIC serta skor akhir WASPAS ($\lambda = 0{,}5$) untuk setiap alternatif.

---

## Metodologi & Kriteria Penilaian

### 1. Kriteria Evaluasi
Sistem mengevaluasi setiap alternatif program studi ($A_i$) menggunakan lima kriteria kuantitatif:

| Kode | Nama Kriteria | Atribut | Bobot CRITIC ($w_j$) | Persentase |
| :--- | :--- | :---: | :---: | :---: |
| **C1** | Daya Tampung / Kuota (*Quota*) | *Benefit* | `0,355152` | 35,52% |
| **C2** | Jumlah Peminat (*Applicants*) | *Cost* | `0,169607` | 16,96% |
| **C3** | Rasio Keketatan (*Competition Ratio*) | *Cost* | `0,128666` | 12,87% |
| **C4** | Skor Rata-rata Ujian (*Passing Grade*) | *Cost* | `0,187297` | 18,73% |
| **C5** | Skor Minimum Ujian (*Min Score*) | *Cost* | `0,159277` | 15,93% |

### 2. Alur Perhitungan
1. **Pembobotan Objektif (CRITIC):** Menghitung simpangan baku ($\sigma_j$) dari matriks normalisasi min–max serta derajat konflik antar kriteria melalui matriks korelasi Pearson ($r_{jk}$) untuk memperoleh bobot tanpa bias subjektif.
2. **Perankingan Alternatif (WASPAS):** Menggabungkan pendekatan *Weighted Sum Model* ($Q_i^{(1)}$) dan *Weighted Product Model* ($Q_i^{(2)}$) pada matriks normalisasi rasio dengan koefisien $\lambda = 0{,}5$:
   $$Q_i = \lambda Q_i^{(1)} + (1 - \lambda) Q_i^{(2)}$$

---

## Struktur Repositori

```text
├── index.html                                    # Aplikasi web simulasi (HTML, CSS, JS mandiri)
├── Perhitungan_CRITIC_WASPAS_Saintek_UGM.ipynb   # Notebook Python untuk prapemrosesan & validasi model
├── Perhitungan_CRITIC_WASPAS_Saintek_UGM.xlsx    # Workbook acuan perhitungan manual
└── README.md                                     # Dokumentasi proyek
```

*(Catatan: Jika file web masih bernama `prodi-selection.html`, ubah namanya menjadi `index.html` sebelum dipublikasikan ke GitHub Pages.)*

---

## Cara Menjalankan & Deploy ke GitHub Pages

### Menjalankan Secara Lokal
Aplikasi web ini berjalan sepenuhnya di sisi klien (*client-side*) tanpa memerlukan server backend:
1. Unduh atau *clone* repositori ini.
2. Buka file `index.html` langsung menggunakan peramban (*browser*) modern (Chrome, Edge, Firefox, atau Safari).

### Deploy ke GitHub Pages
1. Pastikan file utama web di direktori *root* bernama `index.html`.
2. Unggah (*push*) seluruh berkas ke repositori GitHub bersifat **Public**.
3. Buka tab **Settings** $\rightarrow$ **Pages** pada repositori Anda.
4. Pada bagian **Build and deployment**, pilih **Source: Deploy from a branch**, atur cabang ke `main` dan folder `/ (root)`, lalu klik **Save**.
5. Tunggu beberapa saat hingga tautan situs aktif muncul di halaman tersebut.

---

## Sumber Data & Tim Peneliti

- **Sumber Dataset:** Repository publik *Dataset Program Studi Indonesia* (`program-studi-indonesia-rapi.csv`).
- **Tim Peneliti:**
  - Samy Zakwan Syahlan
  - Dimas Rizqulloh
  - Yasrin
