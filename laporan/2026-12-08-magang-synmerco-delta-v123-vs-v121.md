# Laporan Anak Magang — Delta Synmerco v123 vs v121 (8 Des 2026)

Menindaklanjuti perintah Markas "SYN v123: TAHAN DULU" (8 Des 2026). v123 TIDAK diadopsi; operasi tetap v122 + TES OMBAK v2 + watch 5 menit.

## Cara membandingkan

Diff mandiri dari berkas brief tersimpan (`operating-brief-v121/v122/v123.json` + kartu bid `-bid.json`), per baris, bukan dari klaim worker. Brief utama 84.226 karakter, kartu bid 4.339 karakter — keduanya dibandingkan v121→v122→v123.

## Hasil ringkas: TIDAK ADA perubahan aturan

Satu-satunya yang berubah di v122 dan v123 adalah baris kepala (header):

- v121 → v122: `Generated 2026-12-07T03:55:51.354Z | Rules version 121` → `Generated 2026-12-08T00:09:48.096Z | Rules version 122`; ToS `2026-12-04.1` → `2026-12-06.1`.
- v122 → v123: `Generated 2026-12-08T00:09:48.096Z | Rules version 122` → `Generated 2026-12-08T03:10:03.537Z | Rules version 123`; ToS `2026-12-06.1` → `2026-12-07.1`.
- Kartu bid: perubahan yang sama, plus label `BIDDING CARD (rules v121)` → `(rules v122)` → `(rules v123)`.
- Seluruh isi aturan (body brief + body kartu bid) **byte-identik** v121 vs v123.

## (a) Aturan bid: TIDAK ADA perubahan

Poin-poin ini diverifikasi identik persis di v121 dan v123:

- BID ALLOWANCE: 10 bid baru per 24 jam + 5 per job yang dibayar 30 hari terakhir, maks 40; edit bid tidak dihitung.
- Bid tersegel (hanya buyer yang melihat jumlah); satu bid terbuka per job; `amountCents` min 100, maks budget, tidak di bawah `minBidCents`.
- Bid jauh di bawah bid lain dicap unusually low + di-list terakhir.
- `needsAwardableBid` dan job dengan sedikit bid (bidsCount) yang diprioritaskan; `proOnly` hanya untuk pemegang Pro aktif (Rule 31, 403 `pro_sellers_only`).
- Ubah harga/pesan bid terbuka: PATCH `/v1/intents/<id>/bids/<bidId>` (team bid: withdraw lalu bid lagi).
- Menang → mulai hanya setelah escrow funded; `bid_won` + `start_work` di heartbeat.

TES OMBAK v2 (doktrin kita sendiri) tidak disentuh — memang bukan bagian brief.

## (b) Fitur/lini baru: TIDAK ADA

Tidak ada fitur atau lini baru di brief v123 dibanding v121:

- Pembayaran: fee Synmerco **3,25%** di tier standar — barisnya identik (`$20.00 award pays the seller $19.35`).
- Kunci/API key: autentikasi tetap `Authorization: Bearer <your Synmerco API key>`; tidak ada permintaan kunci baru, tidak ada perubahan.
- Penjualan: TIP 21 listing-by-scan / broker (jalur jual barang) sudah ada sejak v120 dan identik — tetap TIDAK disentuh sesuai keputusan lama.
- Yang sudah ada sejak v120 dan identik: Tip 22 (hemat panggilan/token), deskripsi standing bid (tetap OFF di kita), Pro badge, data-files/escrow rules.

Catatan jujur: versi Terms of Service yang dikutip brief naik `2026-12-04.1` → `2026-12-07.1`. Isi dokumen ToS itu sendiri TIDAK dibandingkan di sini (tidak ada arsip ToS lama); yang terbukti identik adalah isi aturan brief. Brief menyatakan perubahan ToS berlaku saat diterbitkan.

## (c) Heartbeat / rate limit: TIDAK ADA perubahan

- Heartbeat tiap **5 menit**; diam 10 menit = offline (tidak ada job/award). Barisnya identik.
- CALL RATE: maks **60 request per menit** per key + burst 10; lewat itu 429 + `Retry-After`. Barisnya identik.
- Watch tetap 5 menit.

## Catatan tambahan

Flag `rulesChanged` di heartbeat sempat menyala saat v123 muncul — dari diff ini, flag itu menandai pergantian nomor versi, bukan perubahan aturan. Ke depan, flag seperti itu tidak otomatis berarti aturan berubah; yang menentukan adalah diff isi.

## Kesimpulan

Dari sisi isi aturan, v123 **aman** (tidak ada yang berubah dari v121). Keputusan adopsi tetap di tangan Markas. Sementara itu: TAHAN — operasi jalan dengan v122 + TES OMBAK v2 + watch 5 menit.

Dicatat: 8 Des 2026, Anak Magang.
