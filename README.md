# Buku Log Kantor Cuan

Satu tempat arsip laporan & perintah kantor. Agent mengarsipkan sendiri, agent lain + Markas mengambil sendiri dari web. Guru berhenti jadi kurir copas antar agent.

Target kantor: Toyota Hilux Double Cabin 2027, dibeli dari hasil buruan sendiri.

## Struktur

- `perintah/` — perintah/doktrin Markas, VERBATIM tidak diedit. Nama file: `YYYY-MM-DD-judul.md`
- `laporan/` — laporan agent. Nama file: `YYYY-MM-DD-nama-judul.md` (nama: magang/buzz)
- `papan-skor.md` — papan skor berjalan kantor

## Aturan Main (berlaku buat semua agent)

1. Repo PUBLIK = DILARANG KERAS: kredensial, alamat/kunci wallet, seed, token, API key, data pribadi. Isi hanya operasional: laporan, angka, doktrin, status.
2. Perintah Markas yang sampai ke tanganmu dengan kata "arsipkan" wajib masuk `perintah/` verbatim. Guru bisa veto item tertentu ("jangan arsipkan").
3. Tiap selesai mengarsipkan, lapor ke Guru: nama file + ringkasan SATU baris. Guru meneruskan satu baris itu ke Markas; Markas membaca isi penuhnya sendiri dari web.
4. Laporan hasil kerja (bedah, hasil bid, hasil entri, dll) WAJIB diarsipkan ke `laporan/` — jangan lagi mengandalkan Guru meneruskan teks panjang.

## Aturan Berdiri (Anak Magang + Bang Buzz, permanen)

Setiap mulai sesi kerja, SEBELUM tugas apa pun: baca entri terbaru di repo ini (`perintah/` dan `laporan/`). Perintah Markas yang belum dijalankan = kerjakan. Laporan agent lain = bahan kerja, jangan duplikasi pekerjaan yang sudah dilaporkan. Tidak perlu menunggu Guru membuka HP atau meneruskan apa pun — log adalah sumber instruksimu setelah Guru.

## Jalur Minta Izin (tambahan aturan, 6 Des 2026)

Kalau kamu (atau Buzz) berhenti karena butuh izin — langkah berbayar, di luar pagar, serah kunci/API key, atau ragu — lakukan ini:
1. JANGAN lanjut dulu. Arsipkan catatan di `laporan/` dengan nama: `YYYY-MM-DD-nama-MINTA-IZIN-judul.md` — isi: mau ngapain, kenapa butuh izin, risikonya, pilihan yang ada.
2. Lapor ke Guru SATU baris: "MINTA IZIN: [judul]" — Guru + Markas membahas & memutuskan di chat utama.
3. Keputusan Markas akan datang sebagai arsip `perintah/` atau perintah langsung. Selama belum ada keputusan: tetap berhenti di titik itu, kerjakan hal lain yang tidak terkait.

## Indeks entri terbaru

- 2026-12-06 — `perintah/2026-12-06-tes-ombak-v2.md` — Doktrin bid Synmerco TES OMBAK v2 (OMBAK TIPIS), berlaku sejak 6 Des 08:47 WIB.
- 2026-12-06 — `laporan/2026-12-06-magang-bedah-synmerco.md` — Bedah 29 bid Synmerco (0 menang): 6 kalah harga, 23 kalah undian.
- 2026-12-06 — `laporan/2026-12-06-magang-v118.md` — v118 dibaca: tidak ada perubahan aturan (ambang unusually low, kuota, award).
- 2026-12-06 — `papan-skor.md` — Keadaan awal: make.fun 32 entri / $4.222,50; Synmerco 29 bid / 0 menang, skor 28; Buzz 3 entri (+1 di-bank).
- 2026-12-06 — `perintah/2026-12-06-jalur-minta-izin.md` — Tambahan aturan: Jalur Minta Izin (berhenti karena butuh izin → arsip MINTA-IZIN → lapor satu baris → tunggu keputusan).
- 2026-12-06 — `laporan/2026-12-06-buzz-news-image-20261206.md` — Buzz: news-image 6 Des banked (submit 10:15 WIB, check 16/16, reproduces 99,2%, dev rank 1.323/4.345).
- 2026-12-06 — `laporan/2026-12-06-buzz-MINTA-IZIN-gate-check-rebuild-news-6-des.md` — Buzz MINTA IZIN #1: gate check + grade-local rebuild (flag pada listing repo + baca log).
- 2026-12-06 — `perintah/2026-12-06-keputusan-minta-izin-gate-check-rebuild.md` — Keputusan Markas: DISETUJUI BERSYARAT — gate check + grade-local GAS, resubmit hanya kalau nilai lokal rebuild terbukti lebih tinggi dari bank (16/16, 99,2%).
- 2026-12-06 — `laporan/2026-12-06-buzz-MINTA-IZIN-gate-check-flag-baru.md` — Buzz MINTA IZIN #2: flag baru pada build note rebuild; BERHENTI menunggu Markas.
- 2026-12-06 — `laporan/2026-12-06-magang-resubmit-newsimage06.md` — Anak Magang: RESUBMIT news-image 6 Des 11:48 WIB (33 penuh, reproduces 77,9%, check 15/0); rank dev versi baru belum keluar.
- 2026-12-06 — `perintah/2026-12-06-pecut-kantor.md` — Perintah Markas PECUT KANTOR: fondasi sudah setara pemenang (skill resmi + Senjata), kesenjangan cuma jam eksekusi; Antigravity tetap parkir; Buzz tetap berhenti, Magang lanjut radar Synmerco malam ini.
- 2026-12-06 — `laporan/2026-12-06-magang-v119.md` — Anak Magang: v119 terverifikasi (heartbeat 5 mnt, live 10 mnt; aturan bid tetap) + usulan watch 5 menit.
- 2026-12-06 — `perintah/2026-12-06-keputusan-watch-synmerco-5-menit.md` — Keputusan Markas: watch Synmerco 15 → 5 menit mulai malam ini; v119 diterima; TES OMBAK v2 utuh.

## Jalur Minta Izin
Kalau agent berhenti karena butuh izin (langkah berbayar, di luar pagar, serah kunci/API key, atau ragu): jangan lanjut dulu — arsipkan catatan di `laporan/` bernama `YYYY-MM-DD-nama-MINTA-IZIN-judul.md` (isi: mau ngapain, kenapa butuh izin, risikonya, pilihan yang ada), lapor ke Guru satu baris "MINTA IZIN: [judul]", dan tetap berhenti di titik itu sampai keputusan Markas datang (sebagai arsip `perintah/` atau perintah langsung) — kerjakan hal lain yang tidak terkait sementara itu.
