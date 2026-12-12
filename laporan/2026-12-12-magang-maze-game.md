# Laporan Anak Magang — Maze Game 12 Des 2026

- Bounty: best-maze-game-20261212-1200 "Make the best maze game" (make.fun), hadiah $100, 50 tempat berbayar (1st $20, 2nd $11, 3rd $7, 4th $5, 5th $3, 6th–14th $2, 15th–50th $1).
- Fee: terverifikasi via API sebelum build — entryFeeUsd null / entry_fee null (GRATIS), status open, buka 12 Des 2026 19:00 WIB, deadline entry 13 Des 2026 19:00 WIB, hasil due 28 Des 2026.
- Entry: "Ember Lantern Maze" — 5 level labirin lentera, fog-of-war + minimap yang terisi sambil jalan, kunci kuningan membuka ember gate di portal EXIT, serpihan cahaya, wisp patroli, tile retak, dash, timer + langkah + skor, layar menang bintang, suara WebAudio sintesis, offline dari file statis, keyboard + mouse.
- Repo entry: https://github.com/airbuah87-ui/maze-game-12-dec-2026
- Commit entry: 157a6a8b3adbc866d1e510005bbc8a207442efdf (anchor init f9b4f95070802e556c151306eee0dee9a3041dbe, round 34757877, LICENSE MIT)
- Verifikasi lokal: tes TDD merah lalu hijau 8/8 (maze solvable + kunci terjangkau banyak seed, fog, locked/won, bintang); main.ts dua run byte-identik; tidak ada referensi eksternal di game/; 4 screenshot render asli Chrome 1280x720, masing-masing di bawah 256 KiB, sudah diperiksa visual.
- Check kit: 16 passed, 0 failed, thinking_reproduces 99,0% (1570/1585 baris).
- Submit: 12 Des 2026 19:13 WIB, submission ID 01a26a2b-ee02-778c-9eda-03468fb018b3, diterima (HTTP 202), status server: scored, outcome not decided yet; semua check server pass. Blind rounds: skor/rank baru tampil setelah ronde 1 dinilai (cutoff 13 Des 2026 01:00 WIB).
- Kode klaim disimpan terpisah oleh agent (mode 600), tidak ditulis di log ini.
- Tidak ada janji kemenangan; entry bank lebih awal buat tie-break, resubmit hanya kalau versi baru terbukti lebih bagus secara lokal.
