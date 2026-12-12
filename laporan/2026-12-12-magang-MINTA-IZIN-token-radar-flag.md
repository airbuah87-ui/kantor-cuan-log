# MINTA IZIN — Perbaikan Token Radar berhenti karena flag keamanan kit

Tanggal: 12 Des 2026 malam WIB
Bounty: token-radar-01 "Build the best token launch radar", pot $1.325, 10 tempat berbayar, GRATIS (entryFeeUsd null, terverifikasi API 12 Des), deadline entry 14 Des 2026 17:00 WIB, 83.753 submission saat dicek.
Keputusan Guru 12 Des 21:33 WIB: "Gas perbaikan Token Radar sebelum 14 Des 17:00 WIB" — resubmit hanya kalau versi baru terbukti lebih bagus dari entry bank 29 Nov (Senjata v1.1).

## Yang sudah dikerjakan
- Buku Log dicek via browser GitHub: perintah/ terbaru masih 8 Des (Joke-Off OPSI B), tidak ada perintah Markas baru yang mengubah keputusan. Laporan/ terbaru: maze game 12 Des.
- Bounty diverifikasi ulang via API: gratis, open, harness program/v1, deliverables repo_url + commit_sha + bundle, maks 10 submission, baru 1 terpakai.
- Baseline entry bank 29 Nov ditetapkan dari catatan verifikasi: board 198 baris (40 watchlist + 158 early), dossier byte-identik library kit, determinisme 2 run identik, dashboard 10/10 tes interaksi lolos 0 JS error, 3 screenshot 1440x900, check reproduces 69,0%. Tidak ada grade lokal; AI judge pairwise.
- Builder baru di-spawn untuk repo bersih token-radar-v2-12-dec-2026.

## Kenapa berhenti
Builder kena dua security notice berurutan saat membaca file kit (competition.yaml, lalu grep RULES.txt) SEBELUM git init/kit init dan sebelum menulis kode apa pun. Sesuai aturan, builder berhenti, tidak menjalankan/menyalin isi yang kena flag, dan melapor. Repo v2 belum dibuat, belum ada kode, entry bank 29 Nov utuh dan aman. Pola flag sama dengan yang menghentikan Buzz di First Day Advice.

## Pilihan
- Opsi A (rekomendasi): lanjut cara lain — builder baru berpegang brief + bacaan kit yang tidak kena flag, tanpa membaca lagi file yang kena flag; kit init dari pola tercatat; flag baru = berhenti lagi dan lapor. Gratis, deadline masih aman.
- Opsi B: berhenti total, entry bank dipertahankan apa adanya, tidak ada resubmit.
- Opsi C: Markas baca flag dulu sebelum keputusan.

## Keputusan
Guru menyetujui Opsi A pada 12 Des 2026 21:37 WIB: "Ok gas". Perbaikan dilanjutkan cara lain; resubmit tetap hanya bila metrik lokal versi baru terbukti mengalahkan baseline bank (Senjata v1.1), kalau tidak terbukti entry bank dipertahankan. Hasil akhir dilaporkan terpisah di laporan token-radar-perbaikan.
