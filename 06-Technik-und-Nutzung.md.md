---
title: Technik und Nutzung.md
---
# ⚙️ 06 – Technik & Nutzung

> **Ziel:** Dieses Kapitel beschreibt die technischen Grundlagen, die Installation und die Nutzung von **EOLA – Virtueller Entdeckungsort Lehramt**.  
> **Stand:** November 2025  

---

## 🧩 Überblick

**EOLA** wurde mit der **Unity Engine** entwickelt und nutzt das Netzwerkframework **Mirror**, um Mehrspieler-Sitzungen in Echtzeit zu ermöglichen.  
Die Anwendung ist für **Windows** und **macOS** verfügbar und bietet eine gemeinsame, interaktive 3D-Umgebung für Lehramtsstudierende und Lehrende.  

Auch nach Abschluss des Projekts kann EOLA weiterhin genutzt werden – es erfolgt jedoch keine aktive Weiterentwicklung mehr.  

---

## 🧱 Technische Grundlage

| Komponente | Beschreibung |
|-------------|---------------|
| **Engine** | Unity (LTS-Version) |
| **Netzwerk-Framework** | Mirror (Open Source Multiplayer-System für Unity) |
| **Voice Chat** | Dissonance Voice Chat mit Spatial Audio |
| **Scripting** | C# |
| **Render Pipeline** | Universal Render Pipeline (URP) |
| **Plattformen** | Windows, macOS |
| **Entwicklungszeitraum** | 2022–2025 im Rahmen des Projekts CoLaB (EhLSa Q1) |

---

## 💻 Systemanforderungen

| Komponente | Mindestanforderung |
|-------------|--------------------|
| **Betriebssystem** | Windows 10/11 oder macOS 12+ |
| **Prozessor** | Dual-Core CPU (Intel i5 oder Apple M1 empfohlen) |
| **Arbeitsspeicher** | 8 GB RAM |
| **Grafik** | Integrierte oder dedizierte GPU |
| **Speicherplatz** | ca. 3 GB freier Speicher |
| **Netzwerk** | Stabile Internetverbindung (mind. 10 Mbit/s) |
| **Audio** | Mikrofon & Lautsprecher oder Headset empfohlen |

> 💡 Hinweis: Für eine flüssige Nutzung werden ein Headset und eine kabelgebundene Netzwerkverbindung empfohlen.  

---

## 🧑‍💻 Installation & Start

### 🔹 Windows
1. Lade die **EOLA.exe** aus der bereitgestellten Quelle herunter.  
2. Da EOLA keine signierte Anwendung ist, erscheint beim Start möglicherweise eine Sicherheitswarnung.  
   - Wähle **„Weitere Informationen“ → „Trotzdem ausführen“**, um die Anwendung zu starten.  
3. Beim ersten Start wird EOLA entpackt und initialisiert (dies kann einige Sekunden dauern).

### 🔹 macOS
1. Lade die **EOLA.app** herunter und verschiebe sie in den **Programme-Ordner**.  
2. Beim ersten Start kann macOS eine Sicherheitswarnung anzeigen, da die App nicht aus dem App Store stammt.  
   - Öffne in diesem Fall:  
     **Systemeinstellungen → Datenschutz & Sicherheit → App trotzdem öffnen**  
3. Danach lässt sich EOLA normal starten.

---

## 🔑 Registrierung & Login

Beim ersten Start wird der **Login-Bildschirm** angezeigt.

- Wähle **„Registrieren“**, um ein neues Konto anzulegen.  
  - Es werden ein Benutzername, Passwort und eine gültige E-Mail-Adresse benötigt.  
- Nach erfolgreicher Registrierung kannst du dich über **„Anmelden“** einloggen.  
- Beim nächsten Start reicht die **Anmeldung** – das Konto bleibt erhalten.  
- Nach dem Login wird dein **Avatar** geladen oder kann über **„Avatar erstellen“** neu erstellt werden.

---

## 🌐 Netzwerk & Kommunikation

EOLA nutzt das **Mirror Framework** für die Verbindung zwischen Server und Teilnehmenden.

- **Server/Host**: verwaltet Räume und synchronisiert Positionen, Objekte und Chat.  
- **Clients**: stellen die 3D-Welt dar und senden Aktionen, Sprach- und Textdaten.  
- **Voice Chat**: integriert über **Dissonance Voice Chat** mit räumlicher Audiowiedergabe (Spatial Audio).  
- **Text Chat**: unten links im Bildschirm; ermöglicht schriftliche Kommunikation im Raum.

---

## 🎧 Audio & Performance

- **3D-Audio:** Stimmen werden lauter oder leiser je nach räumlicher Entfernung.  
- **Headset-Empfehlung:** für klare Sprachübertragung und weniger Echo.  
- **Optimierte Darstellung:** EOLA verwendet statische Beleuchtung und optimierte Modelle für stabile Framerates auf Standardgeräten.  

> 💬 Falls Audio oder Mikrofon nicht funktionieren, überprüfe bitte die Systemberechtigungen für EOLA in Windows oder macOS.

---

## ⚙️ Bekannte Hinweise

- Beim ersten Start kann das Laden der Avatare und Umgebungen einige Sekunden dauern.  
- Auf manchen Geräten kann beim Wechseln zwischen Fenstern die Maussteuerung kurzzeitig deaktiviert sein (ESC-Taste drücken, um sie zu reaktivieren).  
- EOLA benötigt während der Nutzung eine stabile Internetverbindung.  

---

## 🧭 Zusammenfassung

EOLA bietet eine leicht zugängliche, technisch stabile Umgebung für digitale Lehr-Lern-Szenarien.  
Dank Unity und Mirror funktioniert das System plattformübergreifend, ohne komplexe Installation oder zusätzliche Software.  

---

## 🔗 Weiterführend

➡ Weiter zu [**07 – Zukunft & Weiterentwicklung**](./07-Zukunft-Weiterentwicklung.md)  
⬅ Zurück zu [**05 – Avatare & Interaktion**](./05-Avatare-Interaktion.md)