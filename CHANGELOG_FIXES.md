# CHANGELOG_FIXES

### Fix #3 — Foto PNG tidak muncul di Vercel: PNG disimpan via Git LFS, Vercel serve file pointer

| | |
|---|---|
| Tanggal | 2026-12-13 |
| File | `.gitattributes` (dihapus), 36 file `public/assets/*.png` |
| Masalah | Di https://dolanbwikel03.vercel.app foto PNG (mis. splash `24487e2751dd6f60.png`) tidak tampil; SVG tampil normal. |
| Akar | `.gitattributes` bawaan Figma Make men-track `*.png` (dan biner lain) lewat Git LFS. Vercel tidak menarik objek LFS (default off), jadi `/assets/*.png` berisi teks pointer `version https://git-lfs.github.com/spec/v1 ...`, bukan gambar. Kemungkinan juga penyebab gejala splash kosong di Fix #2 saat dibuka dari Vercel. |
| Fix | Hapus `.gitattributes` root, `git rm --cached` 36 PNG LFS lalu `git add` ulang sebagai blob git biasa. Commit `e91f1b1`. |
| Verifikasi | Sebelum: `curl .../assets/24487e2751dd6f60.png` → teks pointer LFS. Sesudah deploy: `Content-Type: image/png`, `Content-Length: 440761`, header byte `\x89PNG`. |
| Pelajaran | Project hasil export Figma Make yang di-deploy ke Vercel: jangan pakai LFS untuk asset web. Alternatif: aktifkan "Git LFS" di Vercel Project Settings > Git. |
| Log Keyword | lfs, git-lfs, png, gambar, foto, vercel, pointer, assets, gitattributes |
| Deploy | ✅ LIVE 2026-12-13 (Vercel, auto-deploy dari `main`) |

### Fix #2 — Splash kosong hijau tanpa foto: keyframe `splash` berakhir di opacity 0 (PENDING verifikasi)

| | |
|---|---|
| Tanggal | 2026-12-13 |
| File | `src/index.css` (`@keyframes splash`) |
| Masalah | Splash screen hanya menampilkan latar `#e6faf4` hijau muda, foto `24487e2751dd6f60.png` tidak terlihat. |
| Akar | Animasi baru `animate-splash` (fill `both`) punya frame 100% `opacity: 0`. Rule `prefers-reduced-motion` di `index.css` memaksa `animation-duration: 0.01ms`, jadi animasi langsung selesai dan frame terakhir (transparan) ditahan. Windows dengan "Animation effects" mati memicu ini. Asset ada di `public/assets`. |
| Fix | Hapus fade-out di akhir keyframe; frame 100% sekarang `opacity: 1`. Pergantian ke intro tetap via `setTimeout` 1900ms. |
| Verifikasi | PENDING — belum dicek di browser user. |
| Pelajaran | Keyframe dengan fill `both`/`forwards` jangan berakhir tak terlihat; reduced-motion melompat langsung ke frame akhir. |
| Log Keyword | splash, hijau, kosong, opacity, animate-splash, prefers-reduced-motion |
| Deploy | Lokal (dev server Vite) |

### Fix #1 — Tombol back loop (Pilih Tiket ⇄ Pilih Jadwal), tak bisa kembali ke Home: back header mem-push halaman

| | |
|---|---|
| Tanggal | 2026-12-13 |
| File | `src/App.tsx` (fungsi `backTo` baru, header back, CodeScreen OTP, reset, success, search clear, bottom nav) |
| Masalah | Di halaman `date` (pilih jadwal) tombol back ke `ticket`, lalu back di `ticket` balik lagi ke `date` — loop, tak pernah sampai Home. Pola sama di contact/summary/pay/route/navigate/edit/settings/history/help/profile, OTP ⇄ reset. |
| Akar | Back header memakai `go(headerBack[page])` yang **menambah** halaman ke stack, bukan mundur. Setelah itu `back()` (pop) di halaman tanpa `headerBack` membuka lagi halaman yang baru ditinggalkan. Tab bar & tombol selesai di `success` juga push, sehingga stack menumpuk. |
| Fix | Tambah `backTo(target)`: potong stack ke kemunculan terakhir target; bila tak ada, ganti halaman aktif dengan target. Dipakai di back header, OTP, reset, dan clear pencarian. `success` (Tutup / Kembali ke beranda) → `setStack(['home'])`. Tab bar → `setStack(['home', id])`. |
| Verifikasi | `tsc --noEmit` 0 error, `vite build` sukses. Simulasi stack: sebelum = `date > ticket > date > ...` (loop); sesudah = `pay > summary > contact > date > ticket > detail > home` dan `history > profile > home`. Belum dites klik manual di browser. |
| Pelajaran | Tombol back jangan pernah memanggil `go()` (push). Gunakan `back()` / `backTo()`. |
| Log Keyword | back button, loop, headerBack, go(), stack, ticket, date |
| Deploy | Lokal (dev server Vite) |
