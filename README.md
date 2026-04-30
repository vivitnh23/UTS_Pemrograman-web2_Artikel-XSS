# UTS_Pemrograman-web2_Artikel-XSS

# Web Security Lab: XSS Vulnerability & Prevention

Proyek ini adalah sebuah laboratorium eksperimen sederhana yang dirancang untuk membuktikan bahaya **Cross-Site Scripting (XSS)** dan bagaimana cara menangkalnya. Proyek ini didasarkan pada penelitian mengenai bagaimana penanganan data pengguna yang tidak aman dapat dieksekusi oleh browser sebagai kode.

## Daftar Isi
* [Pendahuluan](#pendahuluan)
* [Apa itu XSS?](#apa-itu-xss)
* [Analisis Eksperimen](#analisis-eksperimen)
* [Cara Pencegahan](#cara-pencegahan)
* [Demo Penggunaan](#demo-penggunaan)
* [Referensi](#referensi)

---

## Pendahuluan
Keamanan web sering kali terancam ketika konten berbahaya berhasil "dimasukkan" ke dalam situs dan dieksekusi oleh browser sebagai kode alih-alih teks biasa.Eksperimen ini menunjukkan perbedaan nyata antara implementasi yang rentan dan yang aman dalam pengembangan web sehari-hari.

## Apa itu XSS?
XSS (Cross-Site Scripting) adalah jenis serangan injeksi yang terjadi ketika skrip berbahaya tertanam di situs tepercaya dan dijalankan di browser pengguna. Serangan ini dapat muncul dalam beberapa wujud:
* **XSS Reflektif**.
* **XSS Tersimpan**.
* **XSS berbasis DOM**.

Dampaknya sangat serius, mulai dari pencurian sesi cookie, perubahan penampilan halaman, hingga pengalihan ke situs palsu.

---

## Analisis Eksperimen
Dalam eksperimen ini, dilakukan perbandingan dua metode utama dalam menampilkan input pengguna:

### 1. Skenario Rentan (`innerHTML`)
Celah ini muncul ketika pengembang menampilkan data pengguna tanpa sanitasi atau encoding yang benar. Menggunakan properti `innerHTML` membuat browser menganggap konten input sebagai HTML aktif.
* **Contoh Kode Rentan:**
  ```javascript
  document.getElementById("output").innerHTML = user_input;
  ```

### 2. Skenario Aman (`textContent`)
Langkah perlindungan paling vital adalah memastikan data pengguna ditampilkan sebagai teks biasa[cite: 44]. Dengan `textContent`, browser memperlakukan masukan sebagai teks sederhana sehingga skrip tidak dapat dijalankan.
* **Contoh Kode Aman:**
  ```javascript
  document.getElementById("output").textContent = user_input;
  ```

---

## Cara Pencegahan
Berdasarkan rekomendasi **OWASP**, pencegahan XSS membutuhkan pendekatan berlapis:
* **Gunakan API Aman:** Gunakan `textContent` untuk menampilkan masukan pengguna.
* **Hindari innerHTML:** Jangan gunakan `innerHTML` untuk data yang berasal dari pengguna jika tidak benar-benar diperlukan.
* **Encoding Output:** Lakukan pengkodean output sesuai konteks sebelum mengirimkan data.
* **Content Security Policy (CSP):** Terapkan CSP untuk membatasi sumber skrip yang diizinkan.
* **Validasi Masukan:** Lakukan validasi sebagai lapisan tambahan, namun bukan satu-satunya perlindungan.

---

## Demo Penggunaan
1. Buka file `index.html` di browser Anda.
2. Masukkan payload eksperimen pada kolom input, contohnya:
   ```html
   <img src=x onerror=alert('Terkena_XSS!')>
   ```
3. Perhatikan bagian **Vulnerable**: Browser akan mengeksekusi skrip dan memunculkan *alert*.
4. Perhatikan bagian **Secure**: Browser hanya akan menampilkan kode tersebut sebagai teks murni tanpa mengeksekusinya.

---
## OUTPUT DEMO

<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/b730da73-c347-4b6e-8f37-8df1fe7a3196" />
<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/e85185d4-6808-4b59-a6bf-2c3dc6b5f9e3" />



---
## 📚 Referensi
* Pebrianto, J., Susanto, R., & Prasetyo, T. (2025). *Implementasi dan pengujian teknik preventif Cross-Site Scripting (XSS) pada aplikasi PHP berdasarkan XSStrike*.
* Nastiti, V. R. S., Akbi, D. R., & rekan-rekan. (2025).*Analisis keamanan website berbasis black-box fuzzing*.
* PortSwigger.*What is cross-site scripting (XSS) and how to prevent it?*.

---
