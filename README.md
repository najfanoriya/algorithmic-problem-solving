# Pemecahan Masalah Algoritmik & Simulasi Terapan

Proyek akademik (tugas akhir mata kuliah Algoritma, Kelompok 1 · AlgoSolve Consulting).
Simulasi interaktif step-by-step untuk 11 persoalan operasional di 3 studi kasus.

## Cara membuka
Download `Simulasi_UAS_Algoritma_Kelompok_1.html` lalu buka di browser (tanpa instalasi).

## Studi kasus dan algoritma

| Kasus | Klien | Sub-masalah | Algoritma |
|---|---|---|---|
| A | PT Nusantara Logistik | Stok minimum, muatan truk 50 kg, rute Jakarta–Surabaya, BFS vs Dijkstra | Linear Scan, Knapsack vs Greedy, BFS, Dijkstra |
| B | KopiKita (6 cabang) | Peringkat cabang, voucher 60 poin, jadwal papan reklame | Merge Sort, DP vs Greedy, Activity Selection |
| C | RS Harapan Sehat | Cari ID pasien, jalur robot MediBot, pelacakan kontak, DFS vs BFS | Binary Search, DP Grid, BFS, DFS |

## Temuan utama
- A2: Greedy memilih A+B (Rp 16 jt); kombinasi optimal B+C bernilai Rp 22 jt.
- A3: Rute transit tersedikit Jakarta → Cirebon → Semarang → Surabaya.
- B2: Greedy memakai 3 voucher, Dynamic Programming cukup 2 voucher (30+30).
- B3: Maksimal 4 promosi tanpa tumpang tindih (P1, P3, P4, P6).
- C1: ID 1062 ditemukan dalam 4 pemeriksaan (Binary Search) vs 7 (Linear Search).
- C4: BFS lebih aman daripada DFS untuk prioritas tes kontak.

## Tools
Algoritma · Struktur Data · HTML/CSS · JavaScript
