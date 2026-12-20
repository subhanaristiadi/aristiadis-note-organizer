# Setup Firebase (Google sign in + sync)

Tujuan: catatan tersimpan di cloud, jadi bisa dibuka di browser atau perangkat lain setelah sign in dengan akun Google yang sama.

Aplikasi tetap bisa dipakai tanpa Firebase (mode lokal), tapi sign in tidak aktif.

## 1. Buat project Firebase

1. Buka https://console.firebase.google.com
2. **Add project** → beri nama (mis. `note-organizer`) → lanjutkan sampai selesai.

## 2. Aktifkan Google sign in

1. Menu **Build → Authentication → Get started**.
2. Tab **Sign-in method** → pilih **Google** → **Enable**.
3. Isi **Project support email** → **Save**.

## 3. Buat Firestore

1. Menu **Build → Firestore Database → Create database**.
2. Pilih lokasi (mis. `asia-southeast2` Jakarta) → **Next**.
3. Pilih **Start in production mode** → **Create**.

## 4. Pasang security rules

Tab **Rules** di Firestore, ganti isinya dengan:

```
rules_version = '2';
service cloud.firestore {
  match /databases/{database}/documents {
    match /users/{uid}/notes/{noteId} {
      allow read, write: if request.auth != null && request.auth.uid == uid;
    }
  }
}
```

Klik **Publish**. Aturan ini membuat setiap user hanya bisa membaca/menulis catatannya sendiri.

## 5. Ambil config web app

1. Klik ikon gear → **Project settings** → tab **General**.
2. Bagian **Your apps** → klik ikon Web `</>` → daftarkan app (nama bebas) → **Register app**.
3. Salin objek `firebaseConfig` yang muncul.
4. Tempel ke `index.html`, bagian `const firebaseConfig = { ... }` di dalam `<script type="module">`.

Contoh bentuknya:

```js
const firebaseConfig = {
  apiKey: "AIza...",
  authDomain: "note-organizer-xxxx.firebaseapp.com",
  projectId: "note-organizer-xxxx",
  storageBucket: "note-organizer-xxxx.appspot.com",
  messagingSenderId: "1234567890",
  appId: "1:1234567890:web:abcdef"
};
```

`apiKey` aman ditaruh di file client karena memang dipakai browser. Yang melindungi data adalah security rules di langkah 4. Tetap disarankan membatasi API key (langkah 6) supaya tidak dipakai dari situs lain.

## 6. Batasi API key (disarankan)

Firebase web `apiKey` bukan password, tapi bisa disalahgunakan kalau tidak dibatasi.

1. Buka [Google Cloud Console → APIs & Services → Credentials](https://console.cloud.google.com/apis/credentials).
2. Pilih key **Browser key (auto created by Firebase)**.
3. **Application restrictions → Websites**, lalu tambahkan:
   - `https://<username>.github.io/*`
   - `https://<project>.firebaseapp.com/*`
   - `https://<project>.web.app/*`
   - `http://localhost:8080/*`
4. **API restrictions**: biarkan daftar API Firebase yang sudah dipilih. Kalau ingin lebih ketat, pilih hanya API yang dipakai (Identity Toolkit, Token Service, Cloud Firestore, Firebase Installations). Jangan hapus API yang masih dibutuhkan.
5. **Save**. Perubahan bisa memakan waktu sampai 5 menit.

Kalau muncul error `requests-from-referer ... are blocked`, tambahkan origin yang disebut di pesan error ke daftar **Websites**.

## 7. Jalankan lewat local server

Google sign in butuh `http://` atau `https://`, tidak bisa dari `file://`.

PowerShell, dari folder proyek:

```powershell
python -m http.server 8080
```

Lalu buka http://localhost:8080

`localhost` sudah termasuk authorized domain secara default. Kalau nanti di-hosting, tambahkan domainnya di **Authentication → Settings → Authorized domains**.

## 8. Coba

1. Klik **Sign in with Google**, pilih akun.
2. Kalau akun belum punya catatan dan browser ini punya catatan lokal, muncul konfirmasi untuk menyalinnya ke akun. Pilih OK.
3. Buka browser lain (atau incognito), buka URL yang sama, sign in dengan akun yang sama. Catatan akan muncul.
4. Perubahan (tambah/edit/hapus) langsung tersinkron lewat Firestore realtime listener.

## Catatan teknis

- Path data: `users/{uid}/notes/{noteId}`. ID catatan dipakai sebagai ID dokumen, jadi salin-impor tidak menghasilkan duplikat.
- Sign out mengembalikan tampilan ke catatan lokal browser tersebut. Catatan cloud tidak dihapus.
- Tanpa sign in, aplikasi memakai `localStorage` seperti sebelumnya.
- Kalau muncul `auth/unauthorized-domain`, tambahkan domain di **Authentication → Settings → Authorized domains**.
- Kalau muncul `permission-denied`, cek ulang security rules (langkah 4) dan pastikan `request.auth.uid == uid`.

## Yang perlu diverifikasi

- Config Firebase asli dari console Anda (saya tidak bisa membuatkannya tanpa akses akun Anda).
- Region Firestore dan apakah project memakai mode production.
- Perilaku popup sign in di browser yang dipakai (blokir popup harus diizinkan).
