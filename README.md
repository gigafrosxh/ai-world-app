# AI World

Zwei autonome Figuren, eine unbewohnte Insel und ein Sprachmodell. Beobachte Arin und Mira, folge ihren Entscheidungen oder untersuche, warum die Simulation einen Vorschlag abgelehnt hat.

[Mac-Alpha herunterladen](https://github.com/gigafrosxh/ai-world-app/releases/download/v0.1.0-alpha.4/AIWorld-0.1.0-alpha.4-Mac.zip) · [Windows-Alpha herunterladen](https://github.com/gigafrosxh/ai-world-app/releases/download/v0.1.0-alpha.3/AIWorld-0.1.0-alpha.3-Win64.zip) · [Versionshistorie](CHANGELOG.md) · [Nutzungsbedingungen](TERMS.txt)

![Im Gespräch mit Arin und Mira](Preview.png)

**v0.1.0-alpha.3** ist für Windows x64 verfügbar. Für Macs mit Apple Silicon gibt es **v0.1.0-alpha.4**.

## Installation

### macOS · Apple Silicon

**Zugang erforderlich.** Beide Figuren nutzen Qwen 3.6 über ai-api.fnsndn.at. Die App sendet Spielzustand, Erinnerungen und Chattexte an diesen Server. Keine sensiblen Daten eingeben. Ohne gültigen persönlichen API-Token warten die Figuren, während die Spielzeit weiterläuft.

ZIP entpacken, TERMS.txt lesen und `Start-AIWorld.command` öffnen. Den Token verdeckt eingeben und mit Enter bestätigen. Er gilt für diesen Start. Ein lokales KI-Modell ist nicht erforderlich.

Experimenteller ARM64-Development-Build ohne Apple-Notarisierung. Gatekeeper kann den Start blockieren.

### Windows

1. Windows 11 x64, DirectX 11 und aktuelle Microsoft Visual C++ x64 Runtime bereitstellen. Testsystem mit 32 GB RAM und RTX 4070 SUPER. Mindestleistung noch nicht ermittelt.
2. [Ollama](https://ollama.com/download/windows) installieren. In PowerShell `ollama pull llama3.2` ausführen und Ollama laufen lassen. Modell separat unter den Bedingungen des Anbieters. Keine kostenpflichtige API erforderlich.
3. ZIP vollständig entpacken, TERMS.txt lesen und AIWorld.exe starten. Der erste Modellstart kann dauern. Offline warten die Figuren, die Simulationszeit läuft weiter.

## Mitspielen

Drücke **V**, um bei der ausgewählten Figur in die Ego-Perspektive zu wechseln. Die beiden Bewohner bleiben selbstständig. Die Anzeige oben rechts hilft dir, sie wiederzufinden.

| Taste | Funktion |
|---|---|
| V | Zwischen Beobachtung und Mitspielen wechseln |
| WASD, Maus, linke Umschalttaste | Laufen, umsehen und sprinten |
| T | Angesehene Person im Umkreis von fünf Metern ansprechen |
| Enter / Esc | Nachricht senden oder abbrechen |
| E | An einem Beerenbusch oder einer Quelle sammeln |
| B / R | Der Person Beeren oder Wasser geben |
| G | Ihr eine Quelle im Umkreis von 24 Metern zeigen |

Beim Schreiben pausiert die Simulation. Deine Nachrichten gehen an den Modellserver der angesprochenen Figur und bleiben im Spielstand gespeichert. Alpha 3 für Windows verwendet standardmäßig einen lokalen Server. Alpha 4 für Mac verwendet ai-api.fnsndn.at. Die Figuren können selbst Fragen stellen und entscheiden, ob sie einen Hinweis nutzen.

## Beobachtung

| Taste | Funktion |
|---|---|
| 1, 2 oder Tab | Person verfolgen oder wechseln |
| F, WASD, Q/E und Maus | Freie Kamera |
| A / D beim Verfolgen | Kamera um die Figur drehen |
| Mausrad | Verfolgungsabstand |
| P | Modellprotokoll und Bevölkerungsansicht |
| Leertaste, Pfeile hoch/runter | Pause und Tempo |
| F5 / F9 | Einen Spielstand speichern oder laden |
| Linke Umschalttaste + R | Welt neu beginnen |
| Alt + F4 | Beenden |

Dies ist ein experimenteller Development-Build mit englischer Oberfläche. Generierte Texte können unpassend oder fehlerhaft sein. Das Spiel ist keine wissenschaftliche Vorhersage.
