# Pemecahan Masalah & FAQ (MC 26.2)

Dokumen ini menjawab pertanyaan yang sering diajukan, skenario pemecahan masalah umum, dan diagnostik kinerja untuk **Item Clumps** di **Minecraft 26.2**.

---

## ❓ Pertanyaan yang Sering Diajukan (FAQ)

### Q1: Apakah pemain yang terhubung ke server saya perlu memasang mod ini?
**Tidak.** Item Clumps **100% murni sisi server**. Klien vanilla tanpa mod dapat terhubung tanpa mod tambahan atau resource pack apa pun. Label jumlah item melayang dirender secara asli menggunakan name tag entitas bawaan vanilla.

---

### Q2: Mengapa item saya tidak menumpuk hingga 9.999 di dalam peti atau inventaris?
**Ini disengaja.** Item Clumps dirancang secara ketat hanya sebagai mod pengoptimalan kinerja entitas item di tanah. Mod ini sengaja tidak menyentuh inventaris pemain atau batas kontainer guna memastikan nol polusi inventaris, bebas glitch crafting, dan 100% kompatibel dengan mekanika vanilla.

---

### Q3: Apakah mob farm berpenghasilan tinggi akan menyebabkan item hilang (despawn)?
**Tidak.** Item Clumps menerapkan **Pewarisan Usia Termuda** ($\min(\text{age}_A, \text{age}_B)$). Setiap kali item yang baru jatuh bergabung ke dalam mega-clump yang ada, penghitung waktu despawn seluruh kelompok diatur ulang ke `0`. Selama farm Anda aktif menjatuhkan item, item tidak akan pernah despawn.

---

### Q4: Kapan kelompok item yang menganggur akan despawn?
Setelah farm berhenti berproduksi dan kelompok item terdiam di tanah tanpa ada item baru yang bergabung, timer despawn standar 5 menit vanilla (6.000 tick = 300 detik) berjalan normal dan menghapus kelompok tersebut untuk mencegah pembengkakan ukuran berkas dunia.

---

### Q5: Bagaimana cara menyembunyikan label jumlah melayang?
Jalankan perintah berikut di dalam game:
```text
/gamerule item_clumps:render_labels false
```

---

### Q6: Bisakah saya mengubah jarak yang dibutuhkan item untuk bergabung?
Bisa! Gunakan GameRule `item_clumps:merge_radius` (rentang valid $1$ hingga $10$ blok):
```text
/gamerule item_clumps:merge_radius 3
```

---

## 🛠️ Matriks Diagnostik

| Masalah | Penyebab Utama | Solusi |
| :--- | :--- | :--- |
| **Item tidak menggumpal** | `item_clumps:enable_clumping` disetel ke `false` | Jalankan `/gamerule item_clumps:enable_clumping true` |
| **Label tidak muncul** | Jumlah kelompok di bawah tumpukan maks atau `label_min_count` | Sesuaikan `/gamerule item_clumps:label_min_count -1` |
| **Corong tidak menyedot** | Kontainer corong sudah penuh | Kosongkan ruang di dalam inventaris corong |
| **Item tidak bergabung saat melayang** | Mod magnet sedang menarik item | Perilaku normal untuk mencegah patahan visual lintasan |

---

## 🔗 Dokumentasi Terkait (MC 26.2)
* [[26.2 Tabel GameRules|id_id-26.2-GameRules]]
* [[26.2 Waktu Despawn & Pewarisan Usia|id_id-26.2-Despawn-Timer-and-Age-Inheritance]]
* [[26.2 Konfigurasi & GUI|id_id-26.2-Configuration]]
