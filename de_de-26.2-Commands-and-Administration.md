# Befehle & Administration (MC 26.2)

Dieses Dokument beschreibt die Serveradministration, Berechtigungsknoten, Befehlssyntax und Absence-Prüfung für **Item Clumps** auf **Minecraft 26.2**.

---

## 📊 Administrations-Infobox

| Eigenschaft | Wert |
| :--- | :--- |
| **Befehls-Engine** | Native Minecraft Vanilla GameRules (`/gamerule`) |
| **Erforderliche Berechtigungsstufe** | Stufe 2 (OP / Server-Administrator / Cheats aktiviert) |
| **Eigene Brigadier-Befehle** | **Keine** (Absence-Richtlinie verifiziert: nutzt Vanilla `/gamerule`) |
| **Ausführungsseite** | Serverseitig / Integrierte Serverkonsole & Chat |
| **Live-Synchronisation** | Sofort (kein Serverneustart erforderlich) |

---

## 📜 Absence-Richtlinie & Architektur-Hinweis

> 📌 **Überprüfung der Absence-Richtlinie**: Item Clumps verzichtet bewusst auf eigene Brigadier-Befehlsbäume (z. B. kein eigener Befehl `/itemclumps`). Alle Administrationsfunktionen sind zu 100 % in das native `GameRules`-System von Minecraft integriert. Dies garantiert maximale Kompatibilität mit Befehlsblöcken, Berechtigungs-Plugins (LuckPerms) und Server-Webinterfaces (Pterodactyl, AMP).

---

## 🛠️ Befehlssyntax & Abfragen

Administratoren können aktuelle Werte einsehen oder Änderungen mit der Standardsyntax anwenden:

### 1. Aktive Werte abfragen
```text
/gamerule item_clumps:enable_clumping
/gamerule item_clumps:max_clump_size
/gamerule item_clumps:merge_radius
/gamerule item_clumps:render_labels
/gamerule item_clumps:label_min_count
```

### 2. Werte ändern
```text
/gamerule item_clumps:enable_clumping <true|false>
/gamerule item_clumps:max_clump_size <integer>
/gamerule item_clumps:merge_radius <integer (1-10)>
/gamerule item_clumps:render_labels <true|false>
/gamerule item_clumps:label_min_count <integer (-1 to max)>
```

---

## 🖥️ Grafischer Spielregeln-Bildschirm

In Einzelspieler- oder LAN-Welten:
1. Gehen Sie zu **Spielmenü** $\rightarrow$ **Welt bearbeiten** (oder **Neue Welt erstellen** $\rightarrow$ **Spielregeln**).
2. Scrollen Sie zur benutzerdefinierten Kategorie **"Item Clumps"**.
3. Schalten Sie Optionen über Kontrollkästchen um oder geben Sie Zahlenwerte direkt in die Textfelder ein.

---

## 🔗 Verwandte Dokumentation (MC 26.2)
* [[26.2 GameRules-Referenztabelle|de_de-26.2-GameRules]]
* [[26.2 Konfiguration & GUI|de_de-26.2-Configuration]]
* [[26.2 FAQ & Diagnose|de_de-26.2-Troubleshooting-and-FAQ]]
