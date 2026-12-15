# cloud-pc

Desktop Linux ringan (desktop-lite) yang dijalankan lewat GitHub Codespaces, dikonfigurasi di `.devcontainer/devcontainer.json`.

## Cara membuka Codespace

1. Buka repository ini di GitHub.
2. Klik tombol hijau **Code**.
3. Buka tab **Codespaces**.
4. Klik **Create codespace on main**.
5. Bila ditanya pilihan mesin, pilih mesin **4-core**.
6. Tunggu sampai Codespace selesai dibuat dan editor terbuka. Proses pertama bisa memakan beberapa menit.

## Cara membuka desktop

1. Di dalam Codespace, buka panel **Ports** (di bagian bawah editor, sejajar dengan Terminal).
2. Cari port **6080** dengan label **Desktop**.
3. Klik ikon **globe** pada baris port 6080 untuk membuka desktop di tab browser baru.
4. Klik **Connect**.
5. Bila diminta password, masukkan password bawaan: `vscode`

## Peringatan kuota dan keamanan

- Akun GitHub Free mendapat kuota **120 core-hours per bulan**. Di mesin 4-core, kuota itu setara sekitar **30 jam** pemakaian per bulan.
- Storage **15 GB-month** tetap terhitung selama Codespace masih ada, walaupun sedang berhenti. Hapus Codespace yang sudah tidak dipakai agar storage tidak terus terhitung.
- Codespace yang tidak aktif akan berhenti otomatis setelah idle sekitar **30 menit**, tetapi tetap memakan kuota storage sampai dihapus.
- **Jangan** mengubah port 6080 menjadi public. Biarkan visibility port tetap private agar desktop tidak bisa diakses orang lain.
- **Jangan** memakai Codespace untuk mining atau hosting produksi.
- Setelah selesai, **hapus Codespace** (bukan hanya menghentikannya) supaya kuota tidak terbuang.
