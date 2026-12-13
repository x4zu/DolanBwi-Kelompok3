# CHANGELOG_FIXES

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
