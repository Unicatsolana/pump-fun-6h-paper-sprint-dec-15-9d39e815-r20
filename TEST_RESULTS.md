# Test results — entry 20 (e20), lolos ship rule, gap cutoff belum tutup

Verdict: **lolos ship rule worker, tetap jauh dari paid.** Dev
grade-local resmi **+89,673417534 SOL**, di atas incumbent e16
+89,532, rolling med **+15,30** q3 +19,69 identik e16 di empat
failed-tx key. Gap ke cutoff paid-10 live +109,871 masih
**-20,20 SOL**. Prediksi rank dev **~15, luar paid** (rank14
+91,82). Perbaikan kecil terukur, bukan penutup gap. Worker
yang memutuskan antre/submit; builder tidak submit/push.

## Audit lawan cutoff

- Bounty u-bryanphan-pump-fun-6h-paper-sprint-dec-15-9d39e815,
  deadline 2026-12-17T10:40Z, paid 10. Cutoff rank10 +109,871
  (fills 768, mints 30), rank1 +430,720 (fills 10823, mints
  141). Incumbent e16 dev resmi +89,532, med +15,30 q3 +19,69,
  dev 8-key +80,14.
- Baseline direproduksi persis: salinan e16 med 15,30 q3 19,69
  dev sim 2-key 89,43 fills 2591 mints 107.

## Diagnosis mint runner terlewat (diag1-diag5)

- Dari 52 mint peak/base >=5x di dev, 39 tidak dimasuki e16.
  **20 bundle satu slot langsung graduation** reserve 85 di
  slot lahirnya, mustahil dimasuki causal. Angka runner
  terlewat ronde sebelumnya mencampur mint mustahil ini.
- Slot tidak mengikat: posisi rata-rata **0,21 dari 5**, tidak
  pernah 4+, kas rata-rata 40 SOL. Preemption slot tidak akan
  menyala; lane baru merusak urutan kas/seed dan reroll
  failed-tx, bukan slot.
- Runner addressable terlewat gagal gate **ret200 di semua
  momen terbaiknya**. Di penyeberangan reserve 25: median
  trades 18, buyers 18, share 1,00, avgBuy 1,46, sellFrac
  0,00. Runner yang dimasuki e16: trades 83, share 0,69,
  avgBuy 0,89, sellFrac 0,34. Pembedanya kecepatan reserve
  dengan trade sedikit dan buy besar.
- Sinyal bersih di cross pertama reserve >=25 (trades <=40,
  share >=0,85, avgBuy >=0,8, sellFrac <=0,15): 44 mint, 82%
  peak/base >=3x. Strict (trades <=25, share >=0,95, avgBuy
  >=1,2, sellFrac <=0,05): 28 mint, futMax median 1,66,
  min200 median 0,98. Di reserve 12 presisi 31%, sebab lane
  clean e17 adverse.
- Sinyal kelanjutan flow>=5/sellFrac<=0,25/reserve>=15 di
  age ~50 futMax median 1,62 di kertas, sebagai lane entry
  runtuh di semua ukuran.

## Yang dibangun

Basis e16. Lane probe 5 satu-satunya perubahan perilaku:
trigger cross pertama reserve >=25 snapshot strict, <=60 slot
sesudah cross, reserve <=45, age <=600, sekali per mint.
Probe 1% equity, hanya equity >=30, hanya kas idle (free
sesudah probe >35% equity), maks 1 konkuren, cooldown 300
slot, tidak makan kuota breadth. Keluar bank penuh mark 1,5,
stop 0,82, time stop 120 di bawah mark 1,1, tanpa add di atas
cap. Preemption seed momentum atas probe/guard terlemah kalau
>=4 slot terisi terpasang, tidak pernah menyala di tes.
Promosi pyramid mark 1,3/1,6/2,0 selalu kalah dari bank 1,5.

## Turnamen (rolling 7x6h key 11, dev sim 2-key)

Lawan e16 med 15,30 q3 19,69 dev sim 89,43. Tools diag1-6,
b1-b6 di ~/workspace/makefun-pump-dec15-e20-tools.

| Struktur | Roll med | Roll q3 | Pass | Dev sim |
|---|---|---|---|---|
| **e16 incumbent** | **15,30** | **19,69** | **7/7** | **89,43** |
| Mode2 continuation f.005-.03 | 6,18-10,18 | 13,46-14,23 | 7/7 | 25,16-35,07 |
| Mode2 dip .8-.92 f.01 | 7,38 | 12,72 | 7/7 | 44,74 |
| Mode2 strict flow10 sell.15 px.95 | 10,23 | 15,70 | 7/7 | 69,82 |
| Mode2 f.01 eq>=40 neverPromote | 15,30 | 19,69 | 7/7 | 60,39 |
| Mode1 cross25 f.01 promosi1,3 | 13,62 | 21,37 | 7/7 | 67,99 |
| Mode1 f.01 neverPromote bank1,5 | 14,10 | 20,24 | 7/7 | 85,32 |
| Mode1 f.02 neverPromote bank1,5 | 15,30 | 20,22 | 7/7 | 85,64 |
| Mode1 f.01 eq>=25 promosi1,6 size.5 | 15,30 | 19,69 | 7/7 | 89,75 |
| **Mode1 f.01 eq>=30 neverPromote bank1,5 (defaults)** | **15,30** | **19,69** | **7/7** | **89,70** |

## Multi-key dan grade resmi

| Kandidat | Roll med 11/22/33/44 | Dev 8-key | Worst |
|---|---|---|---|
| e16 | 15,30/13,37/15,67/13,10 | 80,14 | 55,31 |
| **e20 defaults** | **15,30/13,37/15,67/13,10** | **80,40** | **55,59** |
| Mode1 eq>=25 promosi1,6 | sama e16 | 81,49 | 56,55 |
| Mode1 f.02 neverPromote | sama e16 | 80,51 | 61,62 |

Grade-local resmi (kit CLI, process, worktree) tiga kandidat:
eq>=25 promosi **87,877**, f.02 neverPromote **87,624**,
defaults e20 **89,673417534** (fills 2675, coins 124, round
trips 127, win rate 0,3701, max drawdown 0,1292, ex-top3
46,80, fees 7,076 + 0,287, guardrails met, action_log_sha256
ad63cdb6a786dd4c1a0f2eb3b5c6d73aa452ffec2e1dc6af300669c47fca7327,
L1 reproduced). Sim 2-key tidak memprediksi urutan grade
resmi: satu probe 0,17 SOL mengubah seed berikutnya dan
reroll failed-tx.

## Kenapa gap belum tutup

Probe aman hanya menyala equity >=30 ukuran 1%, sumbangan
+0,14 resmi. Probe lebih awal/besar/promosi menukar cascade
seed e16 dengan entry peak wave pertama, dev 25-68. Gap
-20,20 dibawa bundle satu slot yang mustahil dan runner
addressable dengan upside tersisa median 1,66x sesudah sinyal
causal. Lane entry baru habis di mesin ini (e17, e18, e20
mode2); sizing juga habis (e19).
