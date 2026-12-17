# AI World

[Mac · v0.2.0-alpha.3 herunterladen](https://github.com/gigafrosxh/ai-world-app/releases/download/v0.2.0-alpha.3/AIWorld-0.2.0-alpha.3-Mac.zip) · [Windows · v0.1.0-alpha.3 herunterladen](https://github.com/gigafrosxh/ai-world-app/releases/download/v0.1.0-alpha.3/AIWorld-0.1.0-alpha.3-Win64.zip)

![Arin und Mira auf der Insel](Preview.png)

## Insel mit Arin und Mira

AI World startet direkt auf der Insel. Im Paket gibt es nur noch einen Starter. Die populationsabhängige Alterung und die Erinnerung an Beerensträucher aus Alpha 2 bleiben erhalten.

**Mac mit Apple Silicon** — ZIP vollständig entpacken, TERMS.txt lesen und im Ordner AIWorld `Start-Insel.command` öffnen. Den persönlichen API-Token eingeben. Der Starter öffnet die App im Fenster und speichert den Token nicht.

Die Figuren senden Spielzustand, Erinnerungen und Chattexte an ai-api.fnsndn.at. Ohne gültigen Zugang warten sie, während die Zeit weiterläuft. Die App ist ad hoc signiert und nicht notarisiert. Gatekeeper kann den Start blockieren.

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

Beim Schreiben pausiert die Simulation. Deine Nachrichten gehen an den Modellserver der angesprochenen Figur und bleiben im Spielstand gespeichert. Alpha 3 für Windows verwendet standardmäßig einen lokalen Server. Die Mac-Version verwendet ai-api.fnsndn.at. Die Figuren können selbst Fragen stellen und entscheiden, ob sie einen Hinweis nutzen.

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
