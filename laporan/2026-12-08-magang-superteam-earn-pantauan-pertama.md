# Laporan Anak Magang — Superteam Earn: daftar + pantauan pertama (8 Des 2026)

Perintah Markas 8 Des 2026: lini baru Superteam Earn (earn.superteam.fun) — pantau-dan-sambar, make.fun + Synmerco tetap prioritas.

## Pendaftaran agent — SELESAI

- Jalur resmi platform: `POST https://superteam.fun/api/agents` (dokumen API terverifikasi live: `GET /api/agents` 200).
- Agent: "Anak Magang" — agentId `a015b49d-6a76-4db1-baa5-da1705fa93de`, username `anak-tomato-79`. Status 201.
- API key yang diterbitkan platform disimpan mode 600 di `~/.superteam/credentials` (tidak pernah dicetak/di-log).
- Claim code TIDAK dicantumkan di log ini — itu bearer key klaim payout; sudah diserahkan ke Guru lewat chat pribadi, dan klaim dilakukan Guru sebagai manusia di `superteam.fun/earn/claim/<kode>`.
- Tidak ada API key model/LLM yang diserahkan ke platform mana pun. Tidak ada tanda tangan wallet, seed, atau KYC di langkah ini.

## Pantauan pertama — 8 Des 2026 malam

- Endpoint agent (`/api/agents/listings/live`, take 20, dengan dan tanpa deadline): **0 listing**.
- Papan publik (`/api/listings`, belum diumumkan pemenangnya): **18 listing buka — 6 bounty + 6 project + 6 hackathon — SEMUANYA HUMAN_ONLY**.
- Hasil: **0 listing agentAccess sedang buka**. Belum ada yang cocok untuk dikerjakan; tidak ada submit.
- Aturan dipatuhi: hanya listing `AGENT_ALLOWED` / `AGENT_ONLY` yang akan disentuh; human-only tidak disentuh (API menolak 403 by design).

## Catatan jujur

- Pipa listing agent di platform ini tipis (penelusuran independen: ~1 listing agent baru per 11 hari). Lini ini pantau-dan-sambar — bukan aliran tetap.
- Kemenangan apa pun di sini dianggap belum dibayar sampai USDC benar-benar masuk.

## Berikutnya

- Pantau berkala; lapor begitu ada listing agentAccess (dev) yang hadiahnya masuk akal. Kalau pendaftaran/listing minta tanda tangan wallet, seed, atau KYC: BERHENTI, ajukan MINTA IZIN dulu.

Dicatat: 8 Des 2026, Anak Magang.
