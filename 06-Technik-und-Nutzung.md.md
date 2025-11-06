---
title: Technik und Nutzung.md
---
# 06 – Technik & Nutzung

## ⚙️ Überblick

Dieses Kapitel beschreibt die technischen Grundlagen von **EOLA – Virtueller Erlebnisort Lehramt**.  
EOLA basiert auf der **Unity-Engine** und nutzt moderne Netzwerktechnologien, um eine stabile, immersive und plattformübergreifende Mehrspieler-Erfahrung zu ermöglichen.  
Ziel ist es, Lehr- und Lernszenarien in einer performanten, sicheren und leicht zugänglichen 3D-Umgebung bereitzustellen.

---

## 🧩 Systemarchitektur

EOLA verwendet eine **Client-Server-Struktur** auf Basis von **Unity Mirror**, um die Kommunikation zwischen Teilnehmenden zu koordinieren.

### Architekturüberblick
- **Client:** Darstellung der virtuellen Welt, Steuerung, Interaktion  
- **Server:** Verwaltung von Sitzungen, Synchronisation, Datenhaltung  
- **Datenkommunikation:** Netzwerkpakete mit Bewegungsdaten, Chat, Voice und Objektzuständen  
- **Persistenz:** Benutzer- und Sitzungsdaten werden in einer zentralen Datenbank gespeichert  

### Plattformen
- Windows  
- macOS  
- (In Arbeit) Mobile Endgeräte (Android, iOS, Tablets)  
- (In Entwicklung) VR-Systeme (Meta Quest, Pico)

---

## 🧱 Technische Basis

| Komponente | Beschreibung |
|-------------|---------------|
| **Game Engine** | Unity (aktuelle LTS-Version) |
| **Netzwerk-Framework** | Mirror (Open Source Multiplayer Framework für Unity) |
| **Voice Chat** | Dissonance Voice Chat mit 3D-Audio |
| **Grafikpipeline** | Universal Render Pipeline (URP) |
| **Scripting Backend** | C# mit IL2CPP |
| **Versionierung** | Git mit GitHub Repository |
| **CI/CD** | GitHub Actions für automatisierte Builds und Tests |
| **Build-Ziele** | Windows, macOS, Android, iOS, VR (OpenXR) |

---

## 💻 Systemanforderungen

### Empfohlene Mindestanforderungen (Desktop)
| Komponente | Empfehlung |
|-------------|-------------|
| **Betriebssystem** | Windows 10/11 oder macOS 13+ |
| **Prozessor** | Quad-Core CPU (Intel i5 oder Apple M1) |
| **Arbeitsspeicher** | 8 GB RAM |
| **Grafik** | Dedicated GPU (z. B. NVIDIA GTX 1060 oder Apple M1) |
| **Netzwerk** | Breitbandverbindung mit stabiler Latenz <100 ms |

### Mobile & VR
- Optimiert für energieeffiziente Nutzung (30–60 FPS)
- Dynamische Anpassung von Texturqualität & Framerate
- Reduzierte Post-Processing-Effekte für schwächere Geräte

---

## 🌐 Netzwerk & Synchronisation

- **Mirror Networking:** sorgt für Synchronität zwischen allen Clients.  
- **Serversteuerung:** Der Host/Server synchronisiert Spielerbewegungen, Objekte und Voice-Daten.  
- **Interpolation & Prediction:**  
  - Bewegungsvorhersage (Dead Reckoning)  
  - Glättung von Spielerpositionen bei Netzwerklatenz  
- **Datensicherheit:** Verschlüsselte Verbindungen via SSL (bei Web-/Mobile-Verbindungen)  

---

## 🎮 Performance & Optimierung

EOLA setzt auf verschiedene Maßnahmen zur Performance-Steigerung:

- **Level of Detail (LOD):** Reduktion der Polygonzahl bei entfernten Objekten  
- **Baked Lighting:** vorab berechnete Lichtquellen zur Entlastung der GPU  
- **Texture Compression:** ASTC (Android) und PVRTC (iOS)  
- **Dynamic Resolution Scaling:** Anpassung der Auflösung an die Framerate  
- **Object Pooling:** Wiederverwendung von Objekten, um Speicher zu sparen  

---

## 🧰 Erweiterungen & Integrationen

EOLA ist modular aufgebaut und lässt sich flexibel erweitern.  
Der aktuelle Entwicklungsplan umfasst:

- **Mobile Anpassung** → EOLA für Smartphones & Tablets  
- **VR-Integration** → Meta Quest, Pico (über OpenXR)  
- **Barrierefreiheit** → UI-Skalierung, Screenreader-Support, adaptive Steuerung  
- **Lernraum-Erweiterungen** → neue Räume und Tools für fachspezifische Nutzung  

---

## 🧑‍🔧 Nutzung & Setup

1. **Installation**  
   - Download der EOLA-Installationsdatei (Windows/macOS)  
   - Optional: mobile Version über App Store / Google Play (in Planung)  

2. **Login & Authentifizierung**  
   - Zugang über Universitäts-Login oder Gastzugang  
   - Login-Screen mit direkter Serververbindung  

3. **Netzwerkeinstellungen**  
   - Standardport: 7777 (konfigurierbar)  
   - Voice-Chat-Server: integriert (Dissonance)  

---

## 🔗 Weiterführend

➡ Weiter zu [07 – Zukunft & Weiterentwicklung](./07-Zukunft-Weiterentwicklung.md)  
⬅ Zurück zu [05 – Avatare & Interaktion](./05-Avatare-Interaktion.md)

---