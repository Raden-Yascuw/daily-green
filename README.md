# Daily Green

Repo ringan untuk menjaga aktivitas harian di GitHub via GitHub Actions.

## Cara Pakai

1. Push repo ini ke GitHub (branch `main`).
2. Pastikan email commit cocok dengan akun GitHub kamu:
   - Default workflow memakai `<id>+<username>@users.noreply.github.com`.
   - Jika kotak hijau belum muncul setelah test run, tambahkan **Repository Secret** bernama `GIT_EMAIL` berisi email utama akun GitHub kamu (`Settings` -> `Secrets and variables` -> `Actions`).
3. Jika repo **Private**, aktifkan **Include private contributions on my profile** di pengaturan profil GitHub.
4. Untuk tes langsung tanpa menunggu jadwal, buka tab **Actions** -> **Daily Green** -> **Run workflow**.
