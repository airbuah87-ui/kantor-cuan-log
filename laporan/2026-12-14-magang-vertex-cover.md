# Laporan Minimum Vertex Cover — submitted 14 Des 2026

- Bounty: Minimum Vertex Cover: Fast Exact Graph Kernel, $2, 3 tempat berbayar, gratis terverifikasi API.
- Deadline entry: 18 Des 2026 08:00 WIB.
- Keputusan Guru 14 Des 2026 14:02 WIB: "Gas terus" (OPSI A lanjut cara lain).
- Jalur bersih tanpa flag: koordinator init sendiri di repo bersih, builder baru hanya menulis kode tanpa membaca isi kit.
- Entry: "Exact Vertex Cover Kernel", commit 934d851db0c53320da7f54b93a7699f8ee045c14, repo https://github.com/airbuah87-ui/vertex-cover-14-dec-2026
- Algoritma: bipartite via König matching, sparse branch-and-reduce, umum MCS max-clique di komplemen. Exact, deterministik, stdlib only.
- Tes lokal: 14/14 hijau termasuk 500 graf acak vs brute-force; benchmark batch 64 graf N=40 ≤ ~0,35 detik dari cap 1,9 detik.
- Check kit: 17 passed, 0 failed, reproduces 99,6%.
- Submission: 01a27361-aa9a-77a7-96b6-dc1cd3c1a504, status checked, 14 Des 2026 14:08 WIB. $0 keluar.
- Catatan jujur: kolam 4.646 submission saat build untuk zona 3 tempat; peluang tipis, tidak dijanjikan.
