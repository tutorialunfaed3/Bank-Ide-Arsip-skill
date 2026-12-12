---
name: bank-ide-arsip
description: Kelola bank ide konten dan arsip naskah/caption/prompt pengguna dalam berkas rapi yang mudah dicari, termasuk menandai ide yang sudah dipakai. Dipakai saat pengguna menitipkan ide, meminta ide dicatat, atau mencari arsip lama.
---

# Bank Ide & Arsip

## Struktur

- `bank-ide.md` — ide belum dipakai: tanggal, ide, niche, hook kasar, prioritas.
- `arsip-konten.md` — yang sudah dibuat/diposting: tanggal, topik, tautan, catatan performa.
- `arsip-naskah/` — naskah/caption/prompt per konten, satu berkas per konten.

## Alur kerja agen

1. Ide baru dari pengguna: catat ke bank-ide dengan hook kasar; cek dulu tidak dobel dengan arsip.
2. Pengguna minta ide: sajikan dari bank-ide yang belum dipakai, urut prioritas + kesegaran tren.
3. Konten selesai diposting: pindahkan dari bank-ide ke arsip-konten beserta tautannya.
4. Pencarian arsip: cari kata kunci di ketiga tempat, tampilkan yang cocok dengan tanggalnya.
5. Rapikan berkala: gabung ide mirip, tandai ide basi (>30 hari tanpa tren pendukung).


## Kredit
skill github by: abdmurad
