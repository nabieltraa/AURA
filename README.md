# AURA — Aplikasi Rekomendasi Outfit Berbasis AI

**AURA (AI-based Outfit Recommendation Application)** merupakan aplikasi Android yang dikembangkan menggunakan Kotlin dan Jetpack Compose untuk membantu pengguna dalam mengelola koleksi pakaian digital serta mendapatkan rekomendasi kombinasi outfit berdasarkan aktivitas dan kesesuaian warna.

Proyek ini dikembangkan sebagai bagian dari **pemenuhan tugas Praktikum Pengembangan Aplikasi Bergerak (PAPB)** oleh mahasiswa Teknik Informatika.

AURA juga dirancang dengan memperhatikan aspek aksesibilitas, khususnya bagi pengguna tunanetra dan pengguna dengan gangguan persepsi warna, melalui dukungan interaksi suara, Text-to-Speech, Speech Recognition, serta umpan balik audio dan haptic.

---

## Fitur Utama

- **Onboarding:** Pengenalan aplikasi dan panduan penggunaan.
- **Pick Outfit:** Rekomendasi kombinasi pakaian berdasarkan aktivitas dan kesesuaian warna.
- **Project Harmony:** Sistem penilaian keharmonisan warna menggunakan model AI berbasis LiteRT.
- **Manage Clothes:** Pengelolaan koleksi pakaian melalui kamera, RFID, dan input manual.
- **History & Outfit Rotation:** Pencatatan riwayat penggunaan pakaian dan analisis rotasi pemakaian selama 30 hari.
- **Voice Interaction:** Interaksi menggunakan perintah suara, Speech Recognition, dan Text-to-Speech.
- **Accessibility:** Dukungan audio, haptic feedback, dan komponen antarmuka yang memperhatikan aksesibilitas.

## Teknologi yang Digunakan

| Teknologi | Kegunaan |
|---|---|
| Kotlin | Bahasa pemrograman utama |
| Jetpack Compose | Pengembangan antarmuka |
| Material 3 | Komponen desain UI |
| MVVM | Pola arsitektur aplikasi |
| Clean Architecture | Pemisahan tanggung jawab kode |
| Room Database | Penyimpanan data lokal |
| CameraX | Pengambilan dan analisis gambar |
| LiteRT | Inferensi model AI |
| Gemini Vision | Klasifikasi gambar berbasis API |
| NFC | Pembacaan RFID |
| Android Speech Recognition | Pengenalan perintah suara |
| Android Text-to-Speech | Keluaran suara |

## Arsitektur Proyek

AURA menggunakan pendekatan Clean Architecture dengan pola MVVM dan pembagian menjadi tiga layer utama.

```text
com.zuhdiarifazizi.projectakhirpapb/
│
├── domain/
│   ├── model/
│   ├── repository/
│   └── usecase/
│
├── data/
│   ├── device/
│   ├── harmony/
│   ├── local/
│   ├── remote/
│   └── repository/
│
└── ui/
    ├── components/
    ├── history/
    ├── home/
    ├── manageclothes/
    ├── navigation/
    ├── onboarding/
    ├── pickoutfit/
    ├── theme/
    └── voice/
```

**Pembagian tanggung jawab:**
- `domain`: Model, kontrak repository, dan business logic.
- `data`: Implementasi repository, database, AI, serta integrasi perangkat.
- `ui`: Antarmuka aplikasi, ViewModel, UiState, dan navigasi.

## Anggota Kelompok

| Nama | NIM | Tanggung Jawab |
|---|---|---|
| Khansa Nabilah Sukendro | 225150207111078 | Voice Interaction System dan UI/UX |
| Nabiel Tatra Edy Firdaus | 235150207111059 | Pick Outfit, History & Outfit Rotation, UI/UX |
| Alif Kusuma Fauzan | 245150201111051 | Voice Interaction System dan Perancangan |
| Zuhdi Arif Azizi | 245150207111095 | Manage Clothes dan Arsitektur Proyek |

## Persyaratan

Sebelum menjalankan proyek, pastikan perangkat pengembangan telah memiliki:

- Android Studio.
- Android SDK.
- JDK yang sesuai dengan konfigurasi Gradle proyek.
- Git.

## Cara Menjalankan Proyek

**1. Clone repository**

```bash
git clone https://github.com/nabieltraa/AURA.git
```

**2. Masuk ke direktori proyek**

```bash
cd AURA
```

**3. Buka proyek menggunakan Android Studio**

Tunggu hingga proses Gradle Sync selesai.

**4. Jalankan aplikasi**

Pilih emulator atau perangkat Android yang tersedia, kemudian klik tombol Run.

Untuk melakukan build melalui terminal Windows:

```powershell
.\gradlew.bat assembleDebug
```

## Kontribusi dan Kolaborasi

Proyek ini dikerjakan secara berkelompok menggunakan Git dan GitHub.

Untuk menjaga keteraturan pengembangan:

1. Gunakan branch terpisah untuk setiap fitur dengan format `feat/nama-fitur`.
2. Hindari melakukan perubahan langsung pada branch `main`.
3. Lakukan commit dengan pesan yang menjelaskan perubahan.
4. Push perubahan ke branch masing-masing.
5. Ajukan Pull Request untuk menggabungkan perubahan ke `main`.
6. Pastikan perubahan telah diperiksa dan build berhasil sebelum proses merge.

Contoh pembuatan branch:

```bash
git checkout -b feat/pick-outfit
```

Contoh menyimpan perubahan:

```bash
git add .
git commit -m "feat: implement pick outfit"
git push -u origin feat/pick-outfit
```

## Konfigurasi API

Beberapa fitur klasifikasi gambar dapat menggunakan Gemini Vision API.

Apabila ingin mengaktifkannya, tambahkan konfigurasi API Key melalui `local.properties` sesuai konfigurasi proyek.

```properties
GEMINI_API_KEY=your_api_key
```

**Catatan:** Jangan pernah mengunggah API Key pribadi ke repository publik.

## Tujuan Pengembangan

Pengembangan AURA bertujuan untuk menerapkan konsep pengembangan aplikasi Android, integrasi teknologi AI, pengelolaan database lokal, arsitektur perangkat lunak, serta implementasi aksesibilitas dalam sebuah aplikasi mobile.

Proyek ini sekaligus menjadi implementasi dan pemenuhan tugas mata kuliah **Praktikum Pengembangan Aplikasi Bergerak (PAPB)**.

---

**AURA — Making Outfit Selection Smarter and More Accessible.**
