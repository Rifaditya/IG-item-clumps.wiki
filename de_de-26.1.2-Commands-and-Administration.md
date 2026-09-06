# Befehle & Administration (MC 26.1.2)

Dieses Dokument beschreibt die Serveradministration, Berechtigungsknoten, Befehlssyntax und Absence-Prüfung für **Item Clumps** auf **Minecraft 26.1.2**.

---

## 📊 Administrations-Infobox

| Eigenschaft | Wert |
| :--- | :--- |
| **Befehls-Engine** | Native Minecraft Vanilla GameRules (`/gamerule`) |
| **Erforderliche Berechtigungsstufe** | Stufe 2 (OP / Server-Administrator / Cheats aktiviert) |
| **Eigene Brigadier-Befehle** | **Keine** (Absence-Richtlinie verifiziert: nutzt Vanilla `/gamerule`) |
| **Ausführungsseite** | Serverseitig / Integrierte Serverkonsole & Chat |

---

## 📜 Absence-Richtlinie & Architektur-Hinweis

> 📌 **Überprüfung der Absence-Richtlinie**: Item Clumps verzichtet bewusst auf eigene Brigadier-Befehlsbäume (kein `/itemclumps`-Befehl). Alle Administrationsfunktionen sind zu 100 % in die nativen `GameRules` von Minecraft integriert.

---

## 🛠️ Befehlssyntax & Abfragen

### 1. Aktive Werte abfragen
```text
/gamerule item_clumps:enable_clumping
/gamerule item_clumps:max_clump_size
/gamerule item_clumps:merge_radius
/gamerule item_clumps:render_labels
```

### 2. Werte ändern
```text
/gamerule item_clumps:enable_clumping <true|false>
/gamerule item_clumps:max_clump_size <integer>
/gamerule item_clumps:merge_radius <integer (1-10)>
/gamerule item_clumps:render_labels <true|false>
```

---

## 🔗 Verwandte Dokumentation (MC 26.1.2)
* [[26.1.2 GameRules-Referenztabelle|de_de-26.1.2-GameRules]]
* [[26.1.2 Konfiguration & GUI|de_de-26.1.2-Configuration]]
* [[26.1.2 FAQ & Diagnose|de_de-26.1.2-Troubleshooting-and-FAQ]]
