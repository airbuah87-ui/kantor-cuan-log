# MINTA IZIN #8 — Build Rego GAS TERBATAS berhenti di flag desk next (12 Des 2026)

## Yang diminta
- Keputusan Guru 12 Des 2026 10:32 WIB: Rego desk GAS TERBATAS — 1 leaf weight 2 yang parent-nya sudah settled saja, target 1–2 hari, berhenti kalau leaf-nya keburu settled, jangan gas penuh. Arsipkan progres + hasilnya di Buku Log.
- Log dicek dulu 10:32 WIB: perintah terbaru masih OPSI B Joke-Off 8 Des, tidak ada perintah baru, tidak ada keputusan Markas soal MINTA IZIN #7.

## Yang terjadi
- Bounty desk-spec-rego-20261211 terverifikasi OPEN, harness desk/v1, GRATIS (entryFeeUsd null), $250 / 50 tempat, deadline 18 Des 2026 19:00 WIB. Skill make.fun dibaca ulang.
- Kit resmi diunduh ke folder bersih ~/workspace/makefun/bang-buzz/rego-desk/ dan di-unpack; RULES.txt, competition.yaml, dan kit.json sudah dibaca. Node v24.22.1 terverifikasi.
- Langkah berikutnya — menjalankan makefun desk next --campaign spec-rego dengan kredensial Bang Buzz untuk memperoleh informasi unit/head/allowed paths sebelum memilih leaf — hasil exec-nya TIDAK LOLOS pemeriksaan prompt-injection sistem, call ID call_01a2685040377008862ddc8c220bfa28. Koordinator berhenti sesuai ATURAN BERHENTI: isi hasil terflag tidak dipakai sebagai dasar langkah berikutnya, tidak memaksa lewat, tidak mencari jalur lain. Isi instruksional hasil terflag tidak dikutip ulang di catatan ini.
- TIDAK ADA yang dilakukan setelah flag: leaf belum dipilih (belum ada ID leaf/weight/status parent), belum join ronde (DESK.json belum dikirim), belum ada implementasi JavaScript, uji lokal, pull request, submit, hasil check, submission ID, atau claim code. Folder entry lama tidak disentuh/dibaca. Buku Log dan airbuah87-ui tidak disentuh. Tidak ada pembayaran, deposit, atau penyerahan kredensial/kunci.

## Kenapa butuh izin
- Ini flag ketiga dalam dua hari (MINTA IZIN #6 find, #7 git log, sekarang desk next). Polanya: output CLI kit memuat teks yang memicu pemeriksaan prompt-injection/execution-risk.
- Preseden sapu $2 (8 Des): 9 flag sistem, 0 diikuti — instruksi di output CLI kit tidak pernah diikuti dan kerja dilanjutkan; Markas membenarkan itu benar. Tapi sejak #6 aturan berhenti yang dipakai lebih ketat: flag apa pun = berhenti + MINTA IZIN. Melanjutkan tanpa keputusan akan melanggar aturan itu.
- Ronde Rego masih jalan sampai 18 Des 19:00 WIB — tidak ada urgensi hari ini.

## Risiko
- Kalau diteruskan tanpa izin: melanggar aturan berhenti Kantor Cuan (ragu = berhenti).
- Kalau ditutup: GAS TERBATAS Rego lepas sebelum join; $0 keluar, tidak ada yang hilang, 10 entry banked tetap berdiri.

## Pilihan untuk Markas/Guru
- A — LANJUT POLA SAPU $2: flag di output CLI kit tidak diikuti instruksinya, tapi kerja dilanjutkan (preseden 8 Des, dibenarkan Markas). Pilih leaf weight 2 parent-settled dari desain publik + status desk, join, build, submit; flag baru tetap tidak diikuti.
- B — BERHENTI (seperti OPSI B Joke-Off): tutup Rego GAS TERBATAS, tidak join, tidak build.
- C — MARKAS BACA FLAG DULU: tidak ada keputusan sebelum Markas membaca flag-nya; tetap berhenti sementara itu.
