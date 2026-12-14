# Tubes Struktur Data – Topik 5: Distribusi Paket Kurir (C++)

Program konsol C++ untuk perusahaan logistik yang menugaskan paket ke kurir.
Memakai dua struktur data wajib: **Multi Linked List model MLL-00** (Kurir–Paket)
dan **Binary Search Tree** (pelacakan paket, key = nomor resi).

## Penjelasan singkat tiap bagian

| Berkas | Isi |
|---|---|
| `src/bst.h/.cpp` | ADT BST: insert, cari, hapus (daun / satu anak / dua anak), traversal in/pre/post-order, min, max, tinggi, jumlah node. |
| `src/mll.h/.cpp` | ADT MLL-00: list **Kurir** (parent) dan list **Paket** (child) terpisah; tiap paket punya pointer `kurir` ke pembawanya. Insert kurir = *insert last*, insert paket = *insert first*. Cari, cek relasi, tampil, hitung. |
| `src/mll_hapus.h/.cpp` | Hapus kurir (paketnya hanya diputus relasinya), hapus paket, hapus relasi. |
| `src/fitur.h/.cpp` | Fitur khusus topik 5: lacak resi, ubah status (+ hapus paket yang diterima), alihkan paket kurir berhalangan, kurir dengan berat terbesar. |
| `src/saran.h/.cpp` | Fitur opsional: ongkos kirim, rekap kinerja kurir. |
| `src/input.h/.cpp` | Pembaca input teks dan angka yang aman (input salah diulang). |
| `src/data_contoh.h/.cpp` | Mengisi 3 kurir dan 5 paket contoh untuk demo. |
| `src/menu.h/.cpp` | Menu interaktif; menampilkan pesan dari hasil tiap fitur. |
| `src/main.cpp` | Membuat struktur data kosong, menjalankan menu. |

## Gaya kode (supaya mudah dijelaskan)

- Fungsi yang bisa gagal **mengembalikan `bool`** (true = berhasil), contoh `insertBST`, `hapusPaket`.
- Fitur dengan beberapa kemungkinan hasil mengembalikan **`enum` bernama**, contoh `STATUS_TIDAK_MAJU`, bukan angka misterius.
- Parameter yang diubah memakai `&` (`BinTree &T`, `ListPaket &Lp`); yang hanya dibaca dikirim biasa.
- Satu fungsi satu pekerjaan, dan tiap fungsi punya komentar I.S./F.S. di file header.
- Batasan tugas dipenuhi: tanpa variabel global, tanpa `break`/`continue`/`return` di dalam perulangan, library hanya `iostream` dan `string`.
- Paket **diterima** dihapus dari daftar kurir, tetapi node BST-nya tetap ada sebagai riwayat. Status paket tersimpan di dua tempat (MLL dan BST), jadi `ubahStatusPaket` memperbarui keduanya.
- Status hanya boleh maju: diproses → dikirim → diterima.
- Model MLL-00 tidak didefinisikan di PDF topik; diasumsikan = contoh 1-ke-N di slide Multi Linked List (dua list + pointer di child). Cocokkan dengan ketentuan dosen.

## Cara build & jalan

```
g++ -std=c++11 -Wall src/*.cpp -o paket_kurir
./paket_kurir
```
Di menu utama, pilih **6** untuk memuat data contoh.

## Langkah commit (8 commit, tiap commit bisa dikompilasi sendiri)

Mulai dari folder ini:

```
git init
git branch -M main
```

Saran ritme: bagi jadi 4 sesi kerja, jangan dikebut dalam satu menit, dan jangan mengubah tanggal commit.

| Sesi | Commit | Berkas yang di-commit | Isi commit |
|---|---|---|---|
| 1 | 1 | `.gitignore` `README.md` | Kerangka proyek dan dokumentasi |
| 1 | 2 | `src/bst.h` `src/bst.cpp` | Struktur data BST lengkap |
| 2 | 3 | `src/mll.h` `src/mll.cpp` | MLL-00: tipe data, insert, cari, relasi, tampil |
| 2 | 4 | `src/mll_hapus.h` `src/mll_hapus.cpp` | Penghapusan kurir, paket, relasi |
| 3 | 5 | `src/fitur.h` `src/fitur.cpp` | Empat fitur khusus topik 5 |
| 3 | 6 | `src/saran.h` `src/saran.cpp` | Fitur opsional ongkir dan rekap |
| 4 | 7 | `src/input.h` `src/input.cpp` `src/data_contoh.h` `src/data_contoh.cpp` | Helper input dan data contoh |
| 4 | 8 | `src/menu.h` `src/menu.cpp` `src/main.cpp` | Menu dan program utama |

Rentang: commit 1–2 fondasi, 3–4 struktur MLL, 5–6 logika fitur, 7–8 antarmuka sehingga program bisa jalan.

```
# Commit 1
git add .gitignore README.md
git commit -m "docs: tambah README dan .gitignore proyek paket kurir"

# Commit 2
git add src/bst.h src/bst.cpp
git commit -m "feat(bst): ADT BST pelacakan resi (insert, cari, hapus, traversal, statistik)"

# Commit 3
git add src/mll.h src/mll.cpp
git commit -m "feat(mll): ADT MLL-00 kurir dan paket (insert, cari, relasi, tampil, hitung)"

# Commit 4
git add src/mll_hapus.h src/mll_hapus.cpp
git commit -m "feat(mll): hapus kurir, hapus paket, dan hapus relasi"

# Commit 5
git add src/fitur.h src/fitur.cpp
git commit -m "feat: fitur khusus lacak resi, ubah status, alihkan paket, kurir terberat"

# Commit 6
git add src/saran.h src/saran.cpp
git commit -m "feat: ongkos kirim dan rekap kinerja kurir"

# Commit 7
git add src/input.h src/input.cpp src/data_contoh.h src/data_contoh.cpp
git commit -m "feat: helper input aman dan data contoh"

# Commit 8
git add src/menu.h src/menu.cpp src/main.cpp
git commit -m "feat(ui): menu interaktif dan main program"
```

Cek dengan `git status` dan `git log --oneline` setelah tiap commit. Sebelum commit 8,
tiap berkas bisa dicek terpisah: `g++ -std=c++11 -c src/<nama>.cpp`.
Setelah commit 8, `g++ -std=c++11 src/*.cpp -o paket_kurir` harus sukses.

Opsional, hubungkan ke GitHub:

```
git remote add origin <url-repo>
git push -u origin main
```
