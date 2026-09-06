# Referensi GameRules Bernamespace (MC 26.2)

Dokumen ini menyediakan referensi lengkap untuk semua GameRules bernamespace yang didaftarkan oleh **Item Clumps** di **Minecraft 26.2**.

---

## 📊 Kotak Info Kategori GameRules

| Properti | Nilai |
| :--- | :--- |
| **Pengidentifikasi Kategori** | `item_clumps:item_clumps` |
| **Judul Terlokalisasi** | `"Item Clumps"` (`gamerule.category.item_clumps.item_clumps`) |
| **Metode Registri** | `DynamicGameRuleManager.registerCategory(...)` (API DasikLibrary) |
| **Penyimpanan Runtime** | Disimpan per dunia di `level.dat` (CompoundTag `GameRules`) |
| **Otoritas Jaringan** | Otoritas Sisi Server (Dievaluasi dinamis pada tick/mutasi server) |

---

## 📋 Tabel Referensi GameRules Lengkap

| Pengidentifikasi GameRule | Tipe Data | Nilai Bawaan | Batas Valid | Deskripsi & Dampak Gameplay |
| :--- | :---: | :---: | :---: | :--- |
| `item_clumps:enable_clumping` | Boolean | `true` | `true` / `false` | Sakelar utama. Bila `true`, item di tanah bergabung melampaui batas normal. Bila `false`, kembali ke penggabungan 64 item vanilla. |
| `item_clumps:max_clump_size` | Integer | `9999` | `64` hingga `2147483647` | Jumlah total item maksimum dalam satu entitas. *(Catatan: Dinonaktifkan jika `stack-size-adjuster` terpasang).* |
| `item_clumps:render_labels` | Boolean | `true` | `true` / `false` | Bila `true`, menampilkan label jumlah melayang (misal `Batu x500`) di atas mega-stack. |
| `item_clumps:merge_radius` | Integer | `1` | `1` hingga `10` | Radius blok pencarian horisontal untuk menemukan item serupa yang akan digabung. |
| `item_clumps:label_min_count` | Integer | `-1` | `-1` hingga `2147483647` | Jumlah minimum sebelum label ditampilkan. `-1` menggunakan batas maksimum vanilla ($> 64$ untuk batu, $> 16$ untuk mutiara). |

---

## 💻 Contoh Administrasi Obrolan Dalam Game

Semua GameRules dimodifikasi secara real-time tanpa perlu me-restart server:

### 1. Menyesuaikan Radius Pencarian Penggabungan
```text
/gamerule item_clumps:merge_radius 3
```
*Memperluas radius pencarian item hingga perimeter horisontal $3$ blok.*

### 2. Mengatur Kapasitas Kelompok Sangat Tinggi
```text
/gamerule item_clumps:max_clump_size 50000
```
*Memungkinkan satu entitas tanah menampung hingga $50.000$ item.*

### 3. Mengaktifkan/Menonaktifkan Label Jumlah Melayang
```text
/gamerule item_clumps:render_labels false
```
*Menyembunyikan semua label nama melayang demi estetika vanilla murni.*

### 4. Menyesuaikan Ambang Batas Minimum Label
```text
/gamerule item_clumps:label_min_count 100
```
*Hanya menampilkan label pada kelompok yang berisi $101$ item atau lebih.*

---

## 🔗 Dokumentasi Terkait (MC 26.2)
* [[26.2 Perintah & Administrasi|id_id-26.2-Commands-and-Administration]]
* [[26.2 Konfigurasi & GUI|id_id-26.2-Configuration]]
* [[26.2 Penggabungan Mega-Stack|id_id-26.2-Clumping-Mechanics-and-Mega-Stacks]]
