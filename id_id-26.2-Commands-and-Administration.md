# Perintah & Administrasi (MC 26.2)

Dokumen ini menjelaskan administrasi server, tingkat izin, sintaks perintah, dan verifikasi Kebijakan Ketiadaan untuk **Item Clumps** di **Minecraft 26.2**.

---

## 📊 Kotak Info Administrasi

| Properti | Nilai |
| :--- | :--- |
| **Mesin Perintah** | GameRules Vanilla Asli Minecraft (`/gamerule`) |
| **Tingkat Izin Diperlukan** | Tingkat 2 (OP / Administrator Server / Cheat Singleplayer Aktif) |
| **Subtree Perintah Kustom** | **Tidak Ada** (Kebijakan Ketiadaan terverifikasi: mengandalkan `/gamerule`) |
| **Sisi Eksekusi** | Sisi Server / Konsol Server Terpadu & Obrolan Game |
| **Sinkronisasi Langsung** | Seketika (Tidak memerlukan restart server) |

---

## 📜 Kebijakan Ketiadaan & Pemberitahuan Arsitektur

> 📌 **Verifikasi Kebijakan Ketiadaan**: Item Clumps sengaja menghilangkan subtree perintah kustom Brigadier (misalnya, tidak ada perintah root kustom `/itemclumps`). Semua fitur administratif 100% terintegrasi ke dalam mesin `GameRules` bawaan Minecraft. Hal ini memastikan kompatibilitas penuh dengan command block vanilla, plugin izin (LuckPerms), dan wrapper server (Pterodactyl, AMP).

---

## 🛠️ Sintaks Perintah & Kueri

Administrator dapat melihat nilai saat ini atau menerapkan perubahan menggunakan sintaks standar:

### 1. Menanyakan Nilai Aktif
```text
/gamerule item_clumps:enable_clumping
/gamerule item_clumps:max_clump_size
/gamerule item_clumps:merge_radius
/gamerule item_clumps:render_labels
/gamerule item_clumps:label_min_count
```

### 2. Mengubah Nilai
```text
/gamerule item_clumps:enable_clumping <true|false>
/gamerule item_clumps:max_clump_size <integer>
/gamerule item_clumps:merge_radius <integer (1-10)>
/gamerule item_clumps:render_labels <true|false>
/gamerule item_clumps:label_min_count <integer (-1 to max)>
```

---

## 🖥️ Layar Game Rules Grafis

Di dunia singleplayer atau LAN:
1. Buka **Menu Game** $\rightarrow$ **Edit Dunia** (atau **Buat Dunia Baru** $\rightarrow$ **Game Rules**).
2. Gulir ke kategori kustom berjudul **"Item Clumps"**.
3. Ubah status boolean dengan kotak centang atau masukkan nilai batas angka langsung ke kolom teks.

---

## 🔗 Dokumentasi Terkait (MC 26.2)
* [[26.2 Tabel GameRules|id_id-26.2-GameRules]]
* [[26.2 Konfigurasi & GUI|id_id-26.2-Configuration]]
* [[26.2 FAQ & Diagnostik|id_id-26.2-Troubleshooting-and-FAQ]]
