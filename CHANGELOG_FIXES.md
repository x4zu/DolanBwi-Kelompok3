# CHANGELOG_FIXES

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
