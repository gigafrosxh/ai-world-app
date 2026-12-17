# AI World

[Insel und Motor Lab für Mac herunterladen · v0.2.0-alpha.2](https://github.com/gigafrosxh/ai-world-app/releases/download/v0.2.0-alpha.2/AIWorld-0.2.0-alpha.2-Mac.zip) · [Windows-Insel · v0.1.0-alpha.3](https://github.com/gigafrosxh/ai-world-app/releases/download/v0.1.0-alpha.3/AIWorld-0.1.0-alpha.3-Win64.zip)

## Insel mit Arin und Mira

**Start auf Apple Silicon** — ZIP vollständig entpacken und im Ordner MotorLab `Start-Insel.command` öffnen. Beide Starter liegen bereits bei. Die Insel benötigt einen persönlichen API-Token und sendet Spielzustand, Erinnerungen und Chattexte an ai-api.fnsndn.at. `Start-MotorLab.command` öffnet den separaten lokalen Versuch ohne Token.

- Bei zwei Menschen beträgt die natürliche Altersgrenze 1.000 Jahre. Mit der Zahl der Lebenden steigt die Alterungsrate ab dem Erwachsenenalter. Hunger, Durst und Krankheiten bleiben gefährlich.
- Die Figuren können zu bekannten Beerensträuchern zurückkehren. Erst vor Ort sehen sie, ob noch Beeren da sind. Bei Hunger mit Nahrung im Inventar wird der Zeitraffer begrenzt.
- 51 Inselprüfungen bestanden. Im siebentägigen Test folgten beide Figuren der Prognose des Spiels. Ein freier Langzeittest mit dem Servermodell steht aus.

Experimenteller Mac-Build, ad hoc signiert und nicht notarisiert. Gatekeeper kann den Start blockieren. Für Windows bleibt [Alpha 3 der Insel](https://github.com/gigafrosxh/ai-world-app/releases/tag/v0.1.0-alpha.3) verfügbar.

## Ältere Versionen

**Für den Mac-Build 0.2.0-alpha.1** ist die Insel ebenfalls enthalten. [Inselstarter herunterladen](https://github.com/gigafrosxh/ai-world-app/releases/download/v0.2.0-alpha.1/Start-Insel-Mac.zip), entpacken und nur die Datei `Start-Insel.command` neben `AIWorld.app` kopieren. Den Starter öffnen und den persönlichen Token eingeben. Spielzustand, Erinnerungen und Chattexte gehen an ai-api.fnsndn.at. Dieser Modus nutzt externe Modelle. Der separate Motorikversuch steuert die Figuren auf der Insel noch nicht.

## Motor Lab für Apple Silicon · v0.2.0-alpha.1

[Mac-DMG](https://github.com/gigafrosxh/ai-world-app/releases/download/v0.2.0-alpha.1/AIWorld-0.2.0-alpha.1-Mac.dmg) · [Mac-ZIP](https://github.com/gigafrosxh/ai-world-app/releases/download/v0.2.0-alpha.1/AIWorld-0.2.0-alpha.1-Mac.zip) · Bei Verwendung des DMG alle Dateien gemeinsam in einen eigenen Ordner kopieren.

Zwei unabhängige Steuerungen lernen, je ein Gelenk bei fixiertem Fuß gegen wechselnde Lasten zu stabilisieren. Der Prüfstand startet lokal ohne Sprachmodell und API-Schlüssel. Freies Stehen und Gehen sind noch nicht Teil des Versuchs.

**Start** — ZIP vollständig entpacken, TERMS.txt lesen und `Start-MotorLab.command` öffnen. Das Skript startet die App im Fenster, da der Vollbildstart beim Test hängen blieb. Der Development-Build ist ad hoc signiert und nicht notarisiert. Gatekeeper kann den Start blockieren.

**Bedienung** — Leertaste pausiert, N führt in Pause einen Schritt aus. Die Pfeiltasten hoch und runter ändern das Tempo. F5 und F9 speichern und laden. Alle 60 simulierten Sekunden wird derselbe Speicherplatz überschrieben.

**Messung** — Bei 54 von 64 Startwerten sank die Winkelabweichung gegenüber eingefrorenen Startgewichten. Details stehen in MotorLab.md im Paket.

Diese Vorabversion enthält ausschließlich macOS ARM64. Die früheren Inselversionen bleiben für [Windows x64](https://github.com/gigafrosxh/ai-world-app/releases/tag/v0.1.0-alpha.3) und [macOS](https://github.com/gigafrosxh/ai-world-app/releases/tag/v0.1.0-alpha.4) verfügbar.

## Inselprototyp · Version 0.1.0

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
