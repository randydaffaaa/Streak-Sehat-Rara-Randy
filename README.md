# Streak Sehat

Kalender kebiasaan sehat untuk dua orang. Datanya tersinkron lewat Firebase Firestore (gratis).

## 1. Siapkan Firebase (sekali saja)

1. Buka https://console.firebase.google.com, klik **Create a project** (Google Analytics boleh dimatikan).
2. Menu **Build > Firestore Database > Create database**. Pilih lokasi `asia-southeast2 (Jakarta)`, lalu mode **production**.
3. Di Firestore, buka tab **Rules**, hapus isinya, tempel isi file `firestore.rules`, lalu klik **Publish**.
4. Klik ikon gerigi > **Project settings** > bagian **Your apps** > ikon **</>** (Web). Beri nama bebas, tidak perlu Firebase Hosting.
5. Salin isi `firebaseConfig` yang muncul (apiKey, authDomain, projectId, dst.).

## 2. Isi pengaturan di `index.html`

Buka `index.html`, cari bagian `PENGATURAN` di paling atas:

- Tempel nilai dari `firebaseConfig` ke `firebase: { ... }`.
- Ganti `room` dengan kode acak yang sulit ditebak, misalnya `rara-randy-7k2q9x`.

`apiKey` Firebase memang boleh terlihat publik. Yang menjaga data adalah aturan di `firestore.rules` dan kode ruang yang sulit ditebak.

## 3. Upload ke GitHub

1. Buat repository baru di GitHub (boleh private).
2. Upload `index.html`, `firestore.rules`, dan `README.md` (tombol **Add file > Upload files**).

## 4. Deploy ke Netlify

1. Masuk ke https://app.netlify.com, pilih **Add new site > Import an existing project > GitHub**, lalu pilih repository tadi.
2. Kosongkan **Build command**, isi **Publish directory** dengan `.` (titik), lalu **Deploy**.
3. Bagikan link Netlify ke pasangan. Masing-masing memilih profilnya sekali di device sendiri.

Setiap kali file di GitHub diubah, Netlify memperbarui situsnya otomatis.

## Catatan

- Jika pengaturan Firebase belum diisi, aplikasi tetap jalan tetapi data hanya tersimpan di device itu (label "Hanya di device ini").
- Data lama dari versi di Claude tidak ikut pindah. Centangan mulai dari awal di situs baru.
- Siapa pun yang tahu link situs (kode ruang ada di dalam file) bisa melihat dan mengubah data kalian. Untuk tracker berdua ini biasanya cukup. Kalau repository dibuat publik, kode ruang ikut terlihat, jadi sebaiknya repository dibuat private.
