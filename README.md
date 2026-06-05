# 🌿 Website Karang Taruna Desa Pangauban
**Sistem Informasi Kegiatan Berbasis Website**

---

## 📁 Struktur Folder

```
karang-taruna/
├── index.html              ← Halaman Login
├── README.md
├── css/
│   ├── style.css           ← Stylesheet utama (semua halaman admin)
│   └── login.css           ← Stylesheet halaman login
├── js/
│   ├── firebase-config.js  ← Konfigurasi Firebase ⚠️ EDIT INI DULU
│   ├── auth.js             ← Fungsi login, logout, auth guard
│   └── main.js             ← Fungsi CRUD Firestore (anggota, kegiatan, dll)
└── pages/
    ├── dashboard.html      ← Halaman Dashboard + statistik
    ├── anggota.html        ← Halaman Data Anggota
    ├── kegiatan.html       ← Halaman Jadwal Kegiatan
    ├── pengumuman.html     ← Halaman Pengumuman
    └── iuran.html          ← Halaman Iuran Kas
```

---

## 🔥 Setup Firebase

### 1. Buat Project Firebase
1. Buka [https://console.firebase.google.com](https://console.firebase.google.com)
2. Klik **"Add project"** → beri nama, misal: `karang-taruna-pangauban`
3. Ikuti wizard sampai selesai

### 2. Aktifkan Authentication
1. Di sidebar Firebase, klik **Authentication** → **Get Started**
2. Pilih tab **Sign-in method**
3. Aktifkan **Email/Password**
4. Buat akun admin: klik tab **Users** → **Add user**
   - Email: `admin@karangtaruna.com` (atau email bebas)
   - Password: buat password yang kuat

### 3. Aktifkan Firestore
1. Di sidebar Firebase, klik **Firestore Database** → **Create database**
2. Pilih **Start in test mode** (sementara, nanti atur rules)
3. Pilih region terdekat (asia-southeast2 untuk Jakarta)

### 4. Isi Konfigurasi di js/firebase-config.js
1. Di Firebase Console, klik ⚙️ **Project Settings**
2. Scroll ke bawah, di bagian **Your apps** → klik icon **</>** (Web)
3. Daftarkan app, lalu copy konfigurasi
4. Buka file `js/firebase-config.js` dan ganti:

```javascript
const firebaseConfig = {
  apiKey: "AIzaSy...",           ← Ganti
  authDomain: "nama-project.firebaseapp.com",
  projectId: "nama-project",
  storageBucket: "nama-project.appspot.com",
  messagingSenderId: "123456789",
  appId: "1:123456789:web:abc..."
};
```

### 5. Atur Firestore Security Rules (Setelah Development)
Di **Firestore → Rules**, ganti dengan:
```
rules_version = '2';
service cloud.firestore {
  match /databases/{database}/documents {
    match /{document=**} {
      allow read, write: if request.auth != null;
    }
  }
}
```
Ini memastikan hanya user yang sudah login bisa akses data.

---

## 🚀 Cara Menjalankan

Karena menggunakan ES Modules (import/export), website **tidak bisa** dibuka langsung via `file://`.
Gunakan web server lokal:

### Opsi 1: VS Code Live Server
1. Install extension **Live Server** di VS Code
2. Klik kanan `index.html` → **Open with Live Server**

### Opsi 2: Python
```bash
cd karang-taruna
python -m http.server 8000
```
Buka: `http://localhost:8000`

### Opsi 3: Node.js (npx)
```bash
cd karang-taruna
npx serve .
```

---

## ✨ Fitur Website

| Fitur | Deskripsi |
|-------|-----------|
| 🔐 Login | Autentikasi menggunakan Firebase Auth |
| 📊 Dashboard | Statistik total anggota, kegiatan, pengumuman, saldo kas |
| 👥 Data Anggota | CRUD data anggota (nama, JK, alamat, HP, jabatan, status) |
| 📅 Jadwal Kegiatan | CRUD jadwal (nama, tanggal, waktu, lokasi, PJ, status) |
| 📢 Pengumuman | CRUD pengumuman dengan prioritas (info/penting/mendesak) |
| 💰 Iuran Kas | Pencatatan pemasukan & pengeluaran + ringkasan saldo |

---

## 🛠️ Teknologi

- **HTML5** — Struktur halaman
- **CSS3** — Tampilan & styling (tanpa framework)
- **JavaScript (ES6+)** — Interaktivitas & logika
- **Firebase Authentication** — Login/logout
- **Firebase Firestore** — Database real-time

---

## 📞 Bantuan

Jika ada pertanyaan, silakan hubungi pengembang.
Website ini dibuat untuk mendukung pengelolaan Karang Taruna Desa Pangauban secara digital.
