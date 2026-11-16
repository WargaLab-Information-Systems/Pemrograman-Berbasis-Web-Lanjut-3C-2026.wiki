# Panduan Git dan Sinkronisasi Upstream

Panduan ini bertujuan membantu mahasiswa menjaga repositori fork lokal tetap sinkron dengan repositori utama WargaLab serta memperbaiki kekeliruan umum pada alur Git.

---

## 1. Menghubungkan Remote Upstream
Agar fork lokal dapat mengambil pembaruan terbaru dari repositori utama, daftarkan remote `upstream` satu kali saja:

```bash
git remote add upstream https://github.com/WargaLab-Information-Systems/Pemrograman-Berbasis-Web-Lanjut-3C-2026.git
```

Pastikan remote telah terhubung dengan memeriksa:
```bash
git remote -v
```
Output harus memuat `origin` (menunjuk ke akun GitHub Anda) dan `upstream` (menunjuk ke akun WargaLab).

---

## 2. Sinkronisasi Fork (Mengatasi "Branch is behind")
Sebelum mulai mengerjakan modul baru atau sebelum membuat Pull Request, selalu tarik pembaruan terbaru dari WargaLab:

```bash
git checkout main
git pull upstream main
git push origin main
```

---

## 3. Mengubah Pesan Commit Terakhir (Jika Salah Format)
Jika pengujian Pull Request otomatis gagal karena format pesan commit tidak sesuai aturan, ubah pesan commit terakhir Anda:

```bash
git commit --amend -m "NIM_NamaLengkap_MODUL<X>_NamaAsprak"
git push --force origin main
```
Contoh:
```bash
git commit --amend -m "250441100096_FahiraAnnisa_Modul3_KakEdi"
git push --force origin main
```
Pull Request Anda di GitHub akan otomatis ter-update dan pengujian CI akan dijalankan ulang secara otomatis.