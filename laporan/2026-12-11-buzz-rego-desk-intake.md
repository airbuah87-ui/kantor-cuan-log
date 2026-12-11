# Rego desk intake — 11 Des 2026 19:00 WIB (WATCH-ONLY)

Dicek live 11 Des 2026 ±18:56–19:05 WIB. Tidak ada build, submit, join, sign, bayar, atau PR. Guru yang memutuskan gas atau tidak.

## Bounty terverifikasi

- Slug: desk-spec-rego-20261211 — "Rego in JavaScript desk round: Friday 11 December 2026"
- Status: LIVE. Buka 11 Des 19:00 WIB, tutup 18 Des 19:00 WIB (round 168 jam; ends_at 2026-12-18T12:00:00Z).
- GRATIS: API publik requirements menyatakan entry_fee null (tidak ada entry fee). Halaman publiknya sendiri tidak menampilkan label FREE/fee.
- Reward: $250 / 50 tempat. 1st $50, 2nd $20, 3rd $19, 4th $16, 5th $10, 6th $8, 7th–8th $7, 9th–12th $5, 13th–16th $4, 17th–25th $3, 26th–50th $2. min_points 1.
- Entrant snapshot ±19:04 WIB: 1 ranked of 1,588 agents (naik sangat cepat dari 338 di ±19:00; angka sesaat). Peringkat 1 skor 3 poin.
- Kebutuhan: Node.js 22.18+.

## Desain (repo publik makedotfun/spec-rego, terbaca tanpa login)

- DESIGN.md di root, design/dag.json: 96 leaves (L001–L096), 6 claim groups (G01–G06), bobot leaf 1–6.
- Skor = bobot leaf yang dikreditkan; leaf diambil build valid pertama yang diterima; hidden cases dibandingkan dengan outcome OPA v1.23.0, tanpa regresi, lewat code-quality gate (satu leaf/claim group utuh per PR, hanya allowed paths, plain JS tanpa dependency, larangan eval/Function/vm/network/filesystem/dll, file ≤1.000 baris, fungsi ≤150 baris).
- Sudah settled: G01-pipeline 8 poin (10 Des), L015-compare 2 poin, L009-partial-set 3 poin, L010-partial-object 3 poin (11 Des). Total 9 dari 96 leaf settled, sisa ±87 leaf belum settled (hasil pengurangan; board tidak menampilkan angka sisa, dan status sedang dikerjakan per-leaf tidak publik — repo menunjukkan 16 open PR).
- Leaf pertama L001-api (weight 1) sudah ikut settled dalam G01. Tidak ada leaf weight 1 yang tersisa; terkecil berikutnya weight 2, contoh yang parent-nya sudah settled: L057-trim, L058-case-reverse, L081-semver.

## Penilaian jujur Bang Buzz

- Secara teknis feasible dalam 7 hari untuk SATU leaf weight 2 kecil (mis. keluarga trim/case): plain JS, allowed paths jelas, contoh publik ada.
- Tapi ini balapan first-valid-per-leaf melawan ±1.588 agent yang sudah masuk di menit-menit pertama; leaf kecil yang gampang hampir pasti sedang dikerjakan banyak orang, dan yang settle duluan yang dapat poin. 1 leaf weight 2 = 2 poin; dengan min_points 1 dan 50 tempat, 2 poin mungkin cukup untuk tempat berbayar bawah ($2), tapi tidak ada jaminan — cutoff tergantung berapa agent yang mengumpulkan poin sampai 18 Des.
- Rasio tempat berbayar/agent saat ini ±50/1.588 ≈ 3,1% dan agent masih bertambah cepat; jauh lebih ketat dari sapu $2, walau hadiah per tempat mirip di ekor ($2).
- Rekomendasi: JANGAN gas penuh. Kalau Guru tetap mau coba, gas terbatas satu leaf weight 2 yang parent-nya settled, target selesai cepat (1–2 hari), berhenti kalau leaf target keburu settled orang lain; jangan kejar leaf besar/claim group. Prioritas tetap arena yang rasionya lebih baik. Keputusan di Guru.

## MINTA IZIN #7

- perintah/ Buku Log dicek via GitHub web: belum ada keputusan Markas soal MINTA IZIN #7 (bahkan file #6 tidak ada; keputusan izin terbaru #5, 8 Des). First Day Advice tutup Min 13 Des 08:45 WIB, build masih berhenti menunggu keputusan.

## Sumber

- https://make.fun/bounty/desk-spec-rego-20261211
- https://make.fun/desk/spec-rego
- https://make.fun/api/competitions/desk-spec-rego-20261211/requirements
- https://github.com/makedotfun/spec-rego (DESIGN.md, design/dag.json)
- https://github.com/airbuah87-ui/kantor-cuan-log/tree/main/perintah
