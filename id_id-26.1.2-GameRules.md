# Referensi GameRules Bernamespace (MC 26.1.2)

Dokumen ini menyediakan referensi lengkap untuk semua GameRules bernamespace yang didaftarkan oleh **Item Clumps** di **Minecraft 26.1.2**.

---

## 📊 Kotak Info Kategori GameRules

| Properti | Nilai |
| :--- | :--- |
| **Pengidentifikasi Kategori** | `item_clumps:item_clumps` |
| **Judul Terlokalisasi** | `"Item Clumps"` (`gamerule.category.item_clumps.item_clumps`) |
| **Metode Registri** | `DynamicGameRuleManager.registerCategory(...)` (API DasikLibrary) |
| **Penyimpanan Runtime** | Disimpan per dunia di `level.dat` (CompoundTag `GameRules`) |

---

## 📋 Tabel Referensi GameRules Lengkap

| Pengidentifikasi GameRule | Tipe Data | Nilai Bawaan | Batas Valid | Deskripsi & Dampak Gameplay |
| :--- | :---: | :---: | :---: | :--- |
| `item_clumps:enable_clumping` | Boolean | `true` | `true` / `false` | Sakelar utama. Bila `true`, item di tanah bergabung melampaui batas tumpukan normal. |
| `item_clumps:max_clump_size` | Integer | `9999` | `64` hingga `2147483647` | Jumlah total item maksimum dalam satu entitas tunggal. |
| `item_clumps:render_labels` | Boolean | `true` | `true` / `false` | Bila `true`, menampilkan label jumlah melayang (misal `Batu x500`) di atas mega-stack. |
| `item_clumps:merge_radius` | Integer | `1` | `1` hingga `10` | Radius blok pencarian horisontal untuk menemukan item serupa yang akan digabung. |

---

## 💻 Contoh Administrasi Obrolan Dalam Game

### 1. Menyesuaikan Radius Pencarian Penggabungan
```text
/gamerule item_clumps:merge_radius 3
```

### 2. Mengatur Kapasitas Kelompok
```text
/gamerule item_clumps:max_clump_size 50000
```

### 3. Mengaktifkan/Menonaktifkan Label Jumlah Melayang
```text
/gamerule item_clumps:render_labels false
```

---

## 🔗 Dokumentasi Terkait (MC 26.1.2)
* [[26.1.2 Perintah & Administrasi|id_id-26.1.2-Commands-and-Administration]]
* [[26.1.2 Konfigurasi & GUI|id_id-26.1.2-Configuration]]
* [[26.1.2 Penggabungan Mega-Stack|id_id-26.1.2-Clumping-Mechanics-and-Mega-Stacks]]
