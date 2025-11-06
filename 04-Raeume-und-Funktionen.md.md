---
title: Raeume und Funktionen.md
---
# :construction_site: 04 – Räume & Funktionen

> **Ziel:** Diese Seite beschreibt die verfügbaren Räume, ihre Funktionen und Einsatzmöglichkeiten in EOLA – vom Foyer über Seminarräume bis zu individuellen Lerninseln.\
> **Stand:** November 2025

---

## :compass: Übersicht

EOLA besteht aus mehreren thematisch gestalteten **Räumen**, die je nach Lehrszenario genutzt oder angepasst werden können.\
Alle Räume sind **modular aufgebaut** und können in Unity dupliziert, verändert oder erweitert werden.

---

## :classical_building: Hauptbereiche in EOLA

| Bereich | Beschreibung | Typischer Einsatz |
|---------|--------------|-------------------|
| **Foyer** | Start- und Treffpunkt. Enthält Grundinformationen, Portale zu anderen Räumen und Orientierungshilfen. | Einführung, Begrüßung, Raumübersicht |
| **Seminarraum** | Standardraum für Lehrveranstaltungen mit Whiteboard, Sitzbereich und Präsentationsfläche. | Seminare, Workshops, Diskussionen |
| **Projekt- & Gruppenräume** | Kleinere Arbeitsräume mit Interaktionsflächen. | Gruppenarbeit, Tutorien, Projektphasen |
| **Galerie / Ausstellungsraum** | Offene Fläche mit Präsentationswänden und Beleuchtung. | Poster-Session, Ausstellung, Abschlusspräsentation |
| **Outdoor-Areal** | Offene Landschaft mit Wegen, Pavillons und Lerninseln. | informelle Treffen, Exploration, Entspannung |
| **Labor / Entwicklungsraum** | Technischer Raum für Experimente, Tests und interne Entwicklung. | Forschung, Prototyping, Lehrversuche |

---

## :puzzle_piece: Funktionen und Werkzeuge

### :microphone: Kommunikation

| Funktion | Beschreibung | Hinweise |
|----------|--------------|----------|
| **Voice-Chat** | Direkte Sprachkommunikation über Mikrofon; Umgebungsabhängig (3D-Sound). | In lauten Räumen ggf. Headset empfohlen |
| **Text-Chat** | Chatfenster mit öffentlichem oder Gruppenkanal. | Ideal für stille Phasen oder Notizen |
| **Emotes & Gesten** | Kurze visuelle Signale (z. B. Klatschen, Nicken, Tanzen). | Fördert nonverbale Interaktion |

---

### :frame_photo: Präsentation & Medien

| Funktion | Beschreibung | Anwendung |
|----------|--------------|-----------|
| **Whiteboard / Pinnwand** | Interaktive Fläche für Texte, Bilder, QR-Codes, Links oder Screenshots. | Brainstorming, Gruppenarbeit |
| **Posterflächen** | Große Wände mit Platz für Präsentationen oder Forschungsposter. | Studierendenprojekte, Tagungen |
| **Medienplayer** | Abspielen von Videos oder Audiodateien direkt im Raum. | Einführungsvideos, Lehrclips |
| **Objektbibliothek** | Zugriff auf 3D-Objekte zum Platzieren im Raum. | Veranschaulichung, Szenengestaltung |

---

### :joystick: Steuerung & Navigation

| Aktion | Eingabe (Desktop) | Beschreibung |
|--------|:-----------------:|--------------|
| **Bewegen** | WASD oder Pfeiltasten | Fortbewegung im Raum |
| **Kamera drehen** | Mausbewegung | Blickrichtung ändern |
| **Interagieren** | E oder Klick | Objekte aktivieren |
| **Menü öffnen** | ESC | Einstellungen und Raumübersicht |
| **Screenshot** | F12 | Schnappschussfunktion (lokal gespeichert) |

> :bulb: Tipp: In der mobilen Version werden Joystick und Touch-Steuerung verwendet – siehe [06 – Mobile Anpassungen](./06-Mobile-Anpassungen.md).

---

## :art: Raumgestaltung

Jede Lehrperson kann eigene Räume anlegen oder bestehende Umgebungen duplizieren.\
Im Unity-Projekt sind dafür folgende **Prefabs** und **Templates** vorgesehen:

| Raumtyp | Unity-Prefab | Anpassbare Elemente |
|---------|--------------|---------------------|
| **Seminarraum** | `Room_Seminar.prefab` | Tische, Stühle, Whiteboard, Projektor |
| **Galerie** | `Room_Gallery.prefab` | Posterflächen, Beleuchtung, Musik |
| **Foyer** | `Room_Foyer.prefab` | Infostände, Portale, Startpunkte |
| **Outdoor-Areal** | `Room_Outdoor.prefab` | Gelände, Vegetation, Soundkulisse |

> :brick: Räume werden über die Unity-Hierarchie verwaltet und können mit Szenen-IDs versehen werden, um sie im Netzwerk-Backend eindeutig zu identifizieren.

---

## :wrench: Erweiterbare Funktionen

### :one: Raum-Portale

- Verlinken verschiedene Szenen (z. B. vom Foyer in den Seminarraum).
- Implementiert über **Trigger-Zonen** mit automatischem Szenenwechsel.

### :two: Voice-Zonen

- Definieren Audio-Bereiche mit einstellbarer Reichweite.
- Ideal für parallele Gruppenarbeiten im selben Raum.

### :three: Interaktive Objekte

- Aktivierbare Gegenstände, z. B. Info-Tafeln, Türen, Quiz-Elemente.
- Erweiterbar über das `IInteractable`-Interface im Unity-Projekt.

---

## :compass: Didaktischer Nutzen

EOLA-Räume sind **nicht nur Orte**, sondern **pädagogische Werkzeuge**.\
Sie ermöglichen:

- **Erfahrungsorientiertes Lernen:** Räume als Lernlandschaften.
- **Soziale Orientierung:** Bewegung und Begegnung fördern Kommunikation.
- **Eigenständiges Arbeiten:** Studierende gestalten aktiv ihre Lernumgebung.
- **Reflexion:** Räume schaffen symbolische Distanz für Perspektivwechsel.

> :speech_balloon: „Lernräume in EOLA sind mehr als virtuelle Architektur – sie sind didaktische Räume für Interaktion, Reflexion und Gestaltung.“

---

## :compass: Nächster Schritt

:arrow_right: Weiter zu [**05 – Technische Grundlagen**](./05-Technische-Grundlagen.md)\
Hier wird erklärt, wie EOLA aufgebaut ist, welche Engine und Netzwerkarchitektur verwendet wird und wie neue Inhalte integriert werden können.