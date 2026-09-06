# Perintah & Administrasi (MC 26.1.2)

Dokumen ini menjelaskan administrasi server, tingkat izin, sintaks perintah, dan verifikasi Kebijakan Ketiadaan untuk **Item Clumps** di **Minecraft 26.1.2**.

---

## 📊 Kotak Info Administrasi

| Properti | Nilai |
| :--- | :--- |
| **Mesin Perintah** | GameRules Vanilla Asli Minecraft (`/gamerule`) |
| **Tingkat Izin Diperlukan** | Tingkat 2 (OP / Administrator Server / Cheat Singleplayer Aktif) |
| **Subtree Perintah Kustom** | **Tidak Ada** (Kebijakan Ketiadaan terverifikasi: mengandalkan `/gamerule`) |
| **Sisi Eksekusi** | Sisi Server / Konsol Server Terpadu & Obrolan Game |

---

## 📜 Kebijakan Ketiadaan & Pemberitahuan Arsitektur

> 📌 **Verifikasi Kebijakan Ketiadaan**: Item Clumps sengaja menghilangkan subtree perintah kustom Brigadier (misalnya tidak ada perintah `/itemclumps`). Semua fitur administrasi 100% terintegrasi ke dalam mesin `GameRules` vanilla.

---

## 🛠️ Sintaks Perintah & Kueri

### 1. Menanyakan Nilai Aktif
```text
/gamerule item_clumps:enable_clumping
/gamerule item_clumps:max_clump_size
/gamerule item_clumps:merge_radius
/gamerule item_clumps:render_labels
```

### 2. Mengubah Nilai
```text
/gamerule item_clumps:enable_clumping <true|false>
/gamerule item_clumps:max_clump_size <integer>
/gamerule item_clumps:merge_radius <integer (1-10)>
/gamerule item_clumps:render_labels <true|false>
```

---

## 🔗 Dokumentasi Terkait (MC 26.1.2)
* [[26.1.2 Tabel GameRules|id_id-26.1.2-GameRules]]
* [[26.1.2 Konfigurasi & GUI|id_id-26.1.2-Configuration]]
* [[26.1.2 FAQ & Diagnostik|id_id-26.1.2-Troubleshooting-and-FAQ]]
