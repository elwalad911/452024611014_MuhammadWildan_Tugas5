# Tugas 5: Pengujian Perangkat Lunak - Aplikasi Android dengan Jetpack Compose

Repositori ini dibuat untuk memenuhi **Tugas 5 Pemrograman Bergerak**. Fokus utama dari tugas ini adalah menerapkan pengujian perangkat lunak (*software testing*) untuk memastikan fungsionalitas logika serta komponen antarmuka (UI) aplikasi berjalan sesuai harapan menggunakan pustaka **JUnit4**.

---

## 👤 Informasi Mahasiswa
* **Nama Lengkap:** Muhammad Wildan
* **NIM:** 452024611014
* **Kelas:** TI-A2 / Semester 5

---

## 📂 Cakupan Pengujian
Proyek ini mengimplementasikan dua jenis struktur direktori pengujian utama:
1. **Unit Test (`test`):** Digunakan untuk menguji logika bisnis/kode Kotlin murni tanpa bergantung pada *framework* Android (misalnya: pengujian kalkulasi, manipulasi data, atau fungsi acak).
2. **Instrumentation Test / UI Test (`androidTest`):** Digunakan untuk menguji komponen antarmuka berbasis Jetpack Compose agar memastikan interaksi pengguna (seperti klik tombol atau input teks) merespons dengan benar pada perangkat atau emulator.

---

## 🚀 Dokumentasi Hasil Running Test
*Berikut adalah bukti pengujian yang telah lolos dari bug dengan indikator hijau di Android Studio:*

### 1. Hasil Pengujian Unit Test (`test`)
<!-- TODO: Masukkan tautan atau path screenshot hasil running unit test lu di sini -->
![Screenshot Unit Test](path/ke/screenshot_unittest_lu.png)

### 2. Hasil Pengujian Instrumentation Test (`androidTest`)
<!-- TODO: Masukkan tautan atau path screenshot hasil running UI test lu di sini -->
![Screenshot UI Test](path/ke/screenshot_uitest_lu.png)

---

## 📝 Penjelasan Skenario Uji Kustom (Mandiri)
*Berdasarkan instruksi, berikut adalah penjelasan singkat mengenai satu skenario uji yang dibuat sendiri di luar tutorial Codelab:*

* **Nama Pengujian:** `skenarioUjiKustomNamaFungsi` (Sesuaikan dengan nama fungsi test lu)
* **Tujuan:** Memastikan bahwa logika aplikasi mampu menangani kondisi batas tertentu secara dinamis saat pengguna berinteraksi dengan komponen UI/logika tertentu.
* **Alur Skenario:** 
  1. Melakukan inisialisasi state awal aplikasi.
  2. Mensimulasikan input data atau aksi interaksi tertentu.
  3. Melakukan *assertion* (`assertTrue` / `assertEquals`) untuk memvalidasi bahwa output akhir atau perubahan state sudah sesuai dengan ekspektasi sistem.
