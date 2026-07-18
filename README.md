# 🫁 Simulasi Sistem Pernapasan Manusia

![Banner](banner.svg)

![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=flat&logo=html5&logoColor=white)
![CSS3](https://img.shields.io/badge/CSS3-1572B6?style=flat&logo=css3&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=flat&logo=javascript&logoColor=black)
![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)

Simulasi interaktif berbasis web untuk mempelajari sistem pernapasan manusia — mulai dari anatomi, mekanisme bernapas, pertukaran gas, struktur mikroskopis, hingga perbandingan cara hewan lain bernapas. Dikemas sebagai **satu file HTML mandiri**: tanpa instalasi, tanpa build tool, tinggal dibuka di browser.

## 🔗 Demo

- **Buka langsung:** download/clone repo ini lalu buka `index.html` di browser mana pun.
- **Lewat web (opsional):** aktifkan GitHub Pages di repo ini (*Settings → Pages → Deploy from branch* `main`, folder `/root`), nanti bisa diakses lewat `https://dhany-ai.github.io/simulasi-sistem-pernapasan/`.

## ✨ Apa Saja yang Ada di Dalamnya

Navigasi aplikasi dibagi jadi beberapa modul lewat sidebar:

**Dasar**
- **Anatomi** — diagram interaktif tampak depan sistem pernapasan; klik tiap organ (hidung, trakea, bronkus, paru-paru, diafragma, dst.) untuk membaca penjelasannya, lengkap dengan tombol "Ikuti Alur Udara" yang menganimasikan perjalanan udara masuk.
- **Mekanisme Napas** — animasi proses inspirasi & ekspirasi beserta pergerakan diafragma dan rongga dada, dengan kontrol kecepatan animasi.
- **Pertukaran Gas** — penjelasan visual bagaimana O₂ dan CO₂ berpindah lewat difusi di unit alveolus-kapiler, termasuk peran hemoglobin sebagai "kurir oksigen".

**Mendalam**
- **Struktur Mikroskopis** — tampilan detail struktur alveolus dan jaringan di sekitarnya.
- **Kontrol Napas** — simulasi perubahan laju napas sesuai aktivitas (istirahat ±14x/menit, jalan kaki ±22x/menit, olahraga berat ±38x/menit), plus 3 teknik pernapasan terpandu: Pernapasan Kotak, Pernapasan Diafragma, dan Teknik 4-7-8.

**Eksplorasi**
- **Pernapasan Hewan** — perbandingan 6 sistem pernapasan di dunia hewan: ikan (insang), serangga (trakea), burung (kantung udara), amfibi (kulit & paru-paru), mamalia laut (adaptasi selam), dan mamalia darat (alveolus).
- **Latihan & Kesehatan** — tips menjaga kesehatan paru-paru serta latihan pernapasan terpandu dengan animasi *breathing circle*.

**Referensi**
- **Data & Fakta** — grafik volume & kapasitas paru-paru, daftar istilah penting, fakta menarik, dan ringkasan gangguan pernapasan umum (asma, bronkitis, pneumonia, PPOK).
- **Uji Pemahaman** — kuis interaktif 10 soal pilihan ganda lengkap dengan pembahasan tiap jawaban dan skor akhir.

Tampilan sudah responsif untuk mobile, dengan sidebar yang bisa disembunyikan lewat tombol menu.

## 🛠️ Dibuat dengan Claude

Seluruh kode (HTML, CSS, JavaScript), struktur navigasi, materi penjelasan sistem pernapasan, hingga interaktivitas dan animasi di simulasi ini disusun dengan bantuan **[Claude](https://claude.ai)**, asisten AI dari Anthropic. Berkas-berkas pendukung repo ini — README, banner, `.gitignore`, dan pemilihan lisensi — juga disiapkan lewat Claude.

## 📁 Struktur Proyek

```
simulasi-sistem-pernapasan/
├── index.html    # Aplikasi simulasi (single-file: HTML + CSS + JS)
├── banner.svg    # Banner repo ini
├── README.md     # Dokumen yang sedang kamu baca
├── LICENSE       # Lisensi MIT
└── .gitignore
```

## ⚙️ Teknologi

- **HTML5 + CSS3** (custom properties/CSS variables untuk tema warna) **+ JavaScript murni** — tanpa framework, tanpa dependency build.
- Font [IBM Plex Sans & IBM Plex Mono](https://fonts.google.com/specimen/IBM+Plex+Sans) dari Google Fonts — satu-satunya resource eksternal, dan tetap punya fallback font jika sedang offline.

## 📄 Lisensi

Proyek ini dilisensikan di bawah [Lisensi MIT](LICENSE) — bebas digunakan, dimodifikasi, dan dibagikan untuk keperluan apa pun, termasuk untuk belajar atau tugas kelas.

---

Dibuat oleh [@dhany-ai](https://github.com/dhany-ai)
