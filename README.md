<div align="center">

<img src="HAMZORA-icon.png" width="128" alt="Ikon HAMZORA" />

# HAMZORA

**Pemutar musik dengan nuansa piringan hitam untuk iPhone dan Android**

![Platform](https://img.shields.io/badge/Platform-iOS%20%7C%20Android-1f1f1f?style=for-the-badge)
![Expo](https://img.shields.io/badge/Expo-SDK%2058-000020?style=for-the-badge&logo=expo&logoColor=white)
![React Native](https://img.shields.io/badge/React%20Native-0.88-20232a?style=for-the-badge&logo=react&logoColor=61DAFB)
![Status](https://img.shields.io/badge/Status-Uji%20Coba-8B5A2B?style=for-the-badge)

[Fitur](#-fitur) • [Build](#-build) • [Pemasangan](#-pemasangan) • [Lisensi](#-lisensi)

</div>

---

## ✨ Fitur

| | Fitur | Keterangan |
|:-:|---|---|
| 💿 | **Pemutar Vinyl** | Sampul album berputar di atas piringan hitam |
| 🎨 | **Tema Bergerak** | Smoke, Snow, Sakura, Aurora, Rain, Neon, Starry, dan lainnya |
| 🧊 | **Dock Kaca** | Tampilan menyesuaikan posisi tegak dan mendatar |
| 🎤 | **Lirik** | Lihat lirik sambil mendengarkan |
| 📥 | **Offline** | Unduh album atau playlist |

## 🛠️ Teknologi

**Expo** · **React Native** · **TypeScript**

## 🚀 Build

Build dijalankan melalui **GitHub Actions**.

1. Buka tab **Actions**.
2. Pilih workflow yang tersedia, misalnya **Build IPA**.
3. Tekan **Run workflow**.
4. Setelah selesai, unduh hasilnya di bagian **Artifacts**.

> Untuk Android, tambahkan terlebih dahulu workflow **Build APK** jika belum ada.

## 📲 Pemasangan

<details>
<summary><b>iPhone</b></summary>

<br>

File IPA yang belum ditandatangani dapat dipasang dengan alat sideload seperti **SideStore**.

1. Ekstrak artifact sampai muncul file `.ipa`.
2. Buka SideStore, lalu pilih **My Apps → +**.
3. Pilih file IPA.

Dengan Apple ID gratis, aplikasi perlu di-refresh sebelum 7 hari.

</details>

<details>
<summary><b>Android</b></summary>

<br>

1. Ekstrak artifact sampai muncul file `.apk`.
2. Buka file APK, lalu izinkan pemasangan jika diminta.

APK yang ditandatangani dengan kunci debug hanya untuk uji coba.

</details>

## 📌 Catatan

- Proyek ini masih dalam **tahap uji coba**, sehingga sebagian fitur mungkin belum berjalan.
- Gunakan **mode tamu**. Fitur akun dan komunitas memerlukan server Supabase sendiri.
- Update otomatis tidak aktif. Versi baru perlu di-build dan dipasang ulang.
- Musik berasal dari layanan pihak ketiga. Proyek ini tidak berafiliasi dengan layanan tersebut dan tidak memberikan hak atas konten musiknya.

## 📄 Lisensi

HAMZORA dibuat oleh **Farham (Hamzzpedia86)**, dikembangkan dari **ZYX** karya **Henry Wizzrd** di bawah lisensi MIT. Pemberitahuan hak cipta asli wajib tetap disertakan.

Copyright (c) 2026 Hamzz0123. Teks lisensi lengkap ada di file `LICENSE`, dan wajib disertakan pada setiap salinan proyek.
