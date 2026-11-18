# EduPartner - Teman Setia Sebelum Deadline

Aplikasi web manajemen tugas & gamifikasi mahasiswa (EduPartner) siap deploy ke [Vercel](https://vercel.com).

## 🚀 Cara Deploy ke Vercel

### Metode 1: Menggunakan Vercel CLI (Paling Cepat & Praktis)

1. Buka terminal (PowerShell atau Command Prompt) di folder proyek ini (`D:\project`):
   ```powershell
   cd D:\project
   ```

2. Jalankan perintah Vercel:
   ```powershell
   npx vercel
   ```
   *(Atau jalankan `npm run deploy` jika ingin langsung ke production)*

3. Ikuti panduan di layar:
   - Login ke akun Vercel (bisa login via browser / GitHub / email).
   - `Set up and deploy “d:\project”?` Tekan **Y**
   - `Which scope do you want to deploy to?` Pilih akun kamu (tekan **Enter**)
   - `Link to existing project?` Ketik **N** (tekan **Enter**)
   - `What’s your project’s name?` Masukkan nama proyek (misal: `edupartner`) lalu **Enter**
   - `In which directory is your code located?` Tekan **Enter** (`./`)
   - Vercel akan otomatis mendeteksi konfigurasi dan memberikan URL publik aplikasi kamu!

---

### Metode 2: Menggunakan GitHub + Vercel Dashboard (Rekomendasi untuk Update Otomatis)

1. Buat repository baru di [GitHub](https://github.com/new).
2. Hubungkan folder ini ke GitHub:
   ```powershell
   cd D:\project
   git init
   git add .
   git commit -m "Initial commit for Vercel deployment"
   git branch -M main
   git remote add origin https://github.com/USERNAME/NAMA-REPO.git
   git push -u origin main
   ```
3. Buka [Vercel Dashboard](https://vercel.com/new).
4. Klik **Import Git Repository** dan pilih repository yang baru dibuat.
5. Klik **Deploy**. Selesai! Setiap kamu melakukan `git push`, website akan ter-update otomatis.

---

## 🛠️ File Proyek

- [index.html](file:///d:/project/index.html) : Halaman utama aplikasi EduPartner.
- [vercel.json](file:///d:/project/vercel.json) : Konfigurasi routing Vercel (clean URLs dan SPA rewrite).
- [package.json](file:///d:/project/package.json) : Script deploy & preview lokal.
- [.gitignore](file:///d:/project/.gitignore) : Mencegah file cache / `.vercel` ter-upload ke Git.
