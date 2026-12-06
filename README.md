# Daftar Tugas Kuliah

Aplikasi web sederhana untuk mencatat, mengelola, dan memantau daftar tugas kuliah berbasis **TypeScript** dan **Vite**, dengan penyimpanan data otomatis di browser menggunakan `localStorage`.

## Tautan

- **Live Web (Deploy):** [daftartugas.nugasgas.my.id](https://daftartugas.nugasgas.my.id)
- **Website Pribadi:** [nugasgas.my.id](https://nugasgas.my.id)

## Fitur Utama

- Tambah, edit, dan hapus tugas kuliah (judul tugas, mata kuliah, dan tanggal deadline).
- Ubah status tugas antara `Belum Selesai` dan `Selesai` beserta ringkasan progres tugas.
- Filter daftar tugas (`Semua`, `Belum Selesai`, `Selesai`).
- Penyimpanan data persisten di browser melalui `localStorage`.
- Tombol **Penjelasan Singkat** yang membuka dialog ringkasan teknis langsung di dalam aplikasi.

## Screenshot Halaman Web

### 1. Halaman Utama (`docs/beranda.webp`)

Menampilkan form tambah/edit tugas, tombol filter status, ringkasan jumlah tugas selesai, daftar tugas, versi aplikasi dari environment variable, serta tombol **Penjelasan Singkat** di pojok kanan bawah.

![Tampilan Halaman Utama Daftar Tugas Kuliah](docs/beranda.webp)

### 2. Dialog Penjelasan Singkat (`docs/penjelasan.webp`)

Menampilkan modal dialog berisi rangkuman penerapan Git & GitHub, npm, TypeScript, Vite, compiler/transpiler/bundler, dan environment variables pada proyek ini.

![Tampilan Dialog Penjelasan Singkat](docs/penjelasan.webp)

## Struktur Folder

```text
daftar-tugas-kuliah/
├── docs/                   # Dokumentasi & screenshot halaman web
│   ├── beranda.webp
│   └── penjelasan.webp
├── public/                 # Aset statis yang disalin langsung ke root build
│   ├── favicon.svg
│   └── icons.svg
├── src/                    # Kode sumber utama (TypeScript & CSS)
│   ├── assets/             # Aset gambar/ikon internal proyek
│   │   ├── hero.png
│   │   ├── typescript.svg
│   │   └── vite.svg
│   ├── main.ts             # Logika utama aplikasi (CRUD, filter, render DOM)
│   ├── penjelasan.css      # Styling dialog Penjelasan Singkat
│   ├── penjelasan.ts       # Event handler buka/tutup dialog Penjelasan Singkat
│   ├── storage.ts          # Helper generic loadData<T> & saveData<T> (localStorage)
│   ├── style.css           # Styling halaman utama aplikasi
│   ├── types.ts            # Definisi interface & type alias TypeScript
│   └── vite-env.d.ts       # Deklarasi tipe environment variables Vite
├── .env.example            # Contoh template konfigurasi environment variables
├── .gitignore              # Daftar file/folder yang diabaikan Git (.env, node_modules, dist)
├── index.html              # Entry HTML & markup dialog Penjelasan Singkat
├── package.json            # Metadata proyek, npm scripts, dan devDependencies
├── package-lock.json       # Lockfile versi dependensi npm
├── README.md               # Dokumentasi proyek
└── tsconfig.json           # Konfigurasi compiler TypeScript
```

## Penjelasan Singkat Teknologi & Alur Kerja

### Git & GitHub

- **Git** mencatat riwayat perubahan kode melalui commit, sedangkan **GitHub** menyimpan repositori secara daring (`origin`).
- Pengembangan fitur/dokumentasi dipisahkan ke branch tersendiri (misalnya `feature/readme`), lalu digabungkan kembali ke `main` melalui **Pull Request** (`#1`) dan `merge`.
- Ketika dua perubahan menyentuh baris yang sama pada file yang sama, terjadi *merge conflict* yang diselesaikan secara manual (tercatat pada commit `merge: resolve README conflict`).
- File `.gitignore` memastikan file lokal dan hasil build seperti `.env`, `node_modules`, dan `dist` tidak ikut terunggah ke repositori.

### npm

- **npm** mengelola paket serta skrip proyek melalui `package.json` dan mengunci versi pasti paket di `package-lock.json`.
- Pada proyek ini hanya digunakan `devDependencies`—yaitu `typescript` (`~7.0.2`, pembaruan patch) dan `vite` (`^8.3.6`, pembaruan minor dan patch)—tanpa `dependencies` runtime karena hasil build berupa aplikasi statis.
- Skrip yang tersedia di `package.json`:
  - `npm run dev` — menjalankan `vite` untuk development server lokal.
  - `npm run build` — menjalankan `tsc && vite build` untuk memeriksa tipe dan membangun bundle produksi.
  - `npm run preview` — menjalankan `vite preview` untuk meninjau hasil build di folder `dist/`.

### TypeScript

- **TypeScript** menambahkan pemeriksaan tipe statis di atas JavaScript sehingga potensi kesalahan tipe terdeteksi sebelum kode dijalankan di browser.
- Penerapan di proyek ini meliputi:
  - **Primitive types:** `string`, `number`, dan `boolean` (misalnya `animasiAwal: boolean` di `src/main.ts`).
  - **Array:** `string[]` dan `Tugas[]`.
  - **Interface:** `interface Tugas` pada `src/types.ts` (`id`, `judul`, `matkul`, `deadline`, `status`).
  - **Type alias & union type:** `Status = 'Belum Selesai' | 'Selesai'` dan `FilterType = 'Semua' | Status`.
  - **Generics:** `loadData<T>(key: string, fallback: T): T` dan `saveData<T>(key: string, data: T): void` di `src/storage.ts`.

### Vite

- **Vite** menyediakan development server lokal yang cepat saat menjalankan `npm run dev` dan membangun paket produksi statis ke folder `dist/` melalui `npm run build` (yang kemudian di-deploy di Vercel).

### Peran Compiler, Transpiler, dan Bundler

1. **Compiler (`tsc`):** Pada perintah `npm run build` (`tsc && vite build`), TypeScript compiler memeriksa seluruh tipe kode berdasarkan `tsconfig.json`. Karena `"noEmit": true` diaktifkan, `tsc` hanya melakukan *type-checking* tanpa menghasilkan file JavaScript terpisah.
2. **Transpiler:** Mengubah sintaks TypeScript menjadi JavaScript standar yang dapat dijalankan oleh browser saat Vite memproses modul-modul di `src/`.
3. **Bundler (`vite build`):** Menggabungkan modul JavaScript/TypeScript, CSS, dan aset menjadi berkas produksi yang lebih ringkas, terpecah rapi, dan teroptimasi di folder `dist/`.

### Environment Variables

- File `.env` menyimpan konfigurasi per lingkungan dan diabaikan oleh `.gitignore`, sedangkan `.env.example` menjadi templat aman tanpa data sensitif.
- Di Vite, hanya variabel dengan awalan `VITE_` yang diekspos ke kode frontend melalui `import.meta.env` (sehingga kredensial rahasia atau API key privat tidak boleh diletakkan di variabel `VITE_*`).
- Proyek ini menggunakan dua variabel non-rahasia, yaitu `VITE_APP_NAME` dan `VITE_APP_VERSION`, yang deklarasi tipenya didaftarkan pada `src/vite-env.d.ts`.

## Cara Menjalankan Secara Lokal

1. Clone repositori ini:
   ```bash
   git clone https://github.com/MAFK7/daftar-tugas-kuliah.git
   cd daftar-tugas-kuliah
   ```
2. Pasang dependensi:
   ```bash
   npm install
   ```
3. Salin `.env.example` menjadi `.env`:
   ```bash
   cp .env.example .env
   ```
   *(Di Windows PowerShell/CMD, Anda juga bisa menyalin file secara manual atau menggunakan `Copy-Item .env.example .env`.)*
4. Jalankan server pengembangan:
   ```bash
   npm run dev
   ```
5. Untuk build produksi dan pratinjau lokal:
   ```bash
   npm run build
   npm run preview
   ```
