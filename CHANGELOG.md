# v0.2.0-alpha.3 · 17.12.2026

## Insel mit Arin und Mira

AI World startet direkt auf der Insel. Im Paket gibt es nur noch einen Starter. Die populationsabhängige Alterung und die Erinnerung an Beerensträucher aus Alpha 2 bleiben erhalten.

**Mac mit Apple Silicon** — ZIP vollständig entpacken, TERMS.txt lesen und im Ordner AIWorld `Start-Insel.command` öffnen. Den persönlichen API-Token eingeben. Der Starter öffnet die App im Fenster und speichert den Token nicht.

Die Figuren senden Spielzustand, Erinnerungen und Chattexte an ai-api.fnsndn.at. Ohne gültigen Zugang warten sie, während die Zeit weiterläuft. Die App ist ad hoc signiert und nicht notarisiert. Gatekeeper kann den Start blockieren.

# v0.2.0-alpha.2 · 17.12.2026

## Insel mit Arin und Mira

**Start auf Apple Silicon** — ZIP vollständig entpacken und im Ordner MotorLab `Start-Insel.command` öffnen. Beide Starter liegen bereits bei. Die Insel benötigt einen persönlichen API-Token und sendet Spielzustand, Erinnerungen und Chattexte an ai-api.fnsndn.at. `Start-MotorLab.command` öffnet den separaten lokalen Versuch ohne Token.

- Bei zwei Menschen beträgt die natürliche Altersgrenze 1.000 Jahre. Mit der Zahl der Lebenden steigt die Alterungsrate ab dem Erwachsenenalter. Hunger, Durst und Krankheiten bleiben gefährlich.
- Die Figuren können zu bekannten Beerensträuchern zurückkehren. Erst vor Ort sehen sie, ob noch Beeren da sind. Bei Hunger mit Nahrung im Inventar wird der Zeitraffer begrenzt.
- 51 Inselprüfungen bestanden. Im siebentägigen Test folgten beide Figuren der Prognose des Spiels. Ein freier Langzeittest mit dem Servermodell steht aus.

Experimenteller Mac-Build, ad hoc signiert und nicht notarisiert. Gatekeeper kann den Start blockieren. Für Windows bleibt [Alpha 3 der Insel](https://github.com/gigafrosxh/ai-world-app/releases/tag/v0.1.0-alpha.3) verfügbar.

# v0.2.0-alpha.1 · 17.12.2026

## Motor Lab für Apple Silicon

Zwei unabhängige Steuerungen lernen, je ein Gelenk bei fixiertem Fuß gegen wechselnde Lasten zu stabilisieren. Der Prüfstand startet lokal ohne Sprachmodell und API-Schlüssel. Freies Stehen und Gehen sind noch nicht Teil des Versuchs.

**Start** — ZIP vollständig entpacken, TERMS.txt lesen und `Start-MotorLab.command` öffnen. Das Skript startet die App im Fenster, da der Vollbildstart beim Test hängen blieb. Der Development-Build ist ad hoc signiert und nicht notarisiert. Gatekeeper kann den Start blockieren.

**Bedienung** — Leertaste pausiert, N führt in Pause einen Schritt aus. Die Pfeiltasten hoch und runter ändern das Tempo. F5 und F9 speichern und laden. Alle 60 simulierten Sekunden wird derselbe Speicherplatz überschrieben.

**Messung** — Bei 54 von 64 Startwerten sank die Winkelabweichung gegenüber eingefrorenen Startgewichten. Details stehen in MotorLab.md im Paket.

Diese Vorabversion enthält ausschließlich macOS ARM64. Die früheren Inselversionen bleiben für [Windows x64](https://github.com/gigafrosxh/ai-world-app/releases/tag/v0.1.0-alpha.3) und [macOS](https://github.com/gigafrosxh/ai-world-app/releases/tag/v0.1.0-alpha.4) verfügbar.

# v0.1.0-alpha.4 · 17.12.2026

## Erste Mac-Alpha für Apple Silicon

Arin und Mira schätzen vor einer Entscheidung ab, wie sich Hunger, Durst und Energie in den nächsten drei Stunden entwickeln könnten. Sie berücksichtigen Wegzeiten und laufende Verdauung. Kritischer Hunger oder Durst beendet auch in der Prognose den Schlaf. Die Figuren können weiterhin andere Ziele verfolgen und Fehlentscheidungen treffen.

**Zugang erforderlich.** Beide Figuren nutzen Qwen 3.6 über ai-api.fnsndn.at. Die App sendet Spielzustand, Erinnerungen und Chattexte an diesen Server. Keine sensiblen Daten eingeben. Ohne gültigen persönlichen API-Token warten die Figuren, während die Spielzeit weiterläuft.

ZIP entpacken, TERMS.txt lesen und `Start-AIWorld.command` öffnen. Den Token verdeckt eingeben und mit Enter bestätigen. Er gilt für diesen Start. Ein lokales KI-Modell ist nicht erforderlich.

Experimenteller ARM64-Development-Build ohne Apple-Notarisierung. Gatekeeper kann den Start blockieren. Windows bleibt bei [Alpha 3](https://github.com/gigafrosxh/ai-world-app/releases/tag/v0.1.0-alpha.3).

# v0.1.0-alpha.3 · 16.12.2026

## First Person und Gespräche

Mit **V** betrittst du die Welt als Helfer. Sieh Arin oder Mira aus höchstens fünf Metern Entfernung an und drücke **T**. Beim Schreiben pausiert die Welt. **Enter** sendet deine Nachricht, **Esc** bricht ab. Die Figuren können selbst um Hilfe bitten.

Sammle mit **E** Beeren oder Wasser. **B** gibt der ausgewählten Person Beeren, **R** Wasser. Mit **G** zeigst du ihr eine nahe Quelle. Ob sie dorthin geht, entscheidet sie selbst.

Bei kritischen Bedürfnissen oder laufender Modellanfrage bremst der Zeitraffer. Eine Warnung zeigt, wer Hilfe braucht. Die Simulation protokolliert Todesursachen. Das Überleben bleibt offen.

Windows x64, experimenteller Development-Build. [Installation mit Ollama und Steuerung](https://github.com/gigafrosxh/ai-world-app#installation). Die macOS-App steht noch aus.

28 automatisierte Prüfungen bestanden. Eingabe und lokale Modellantwort im Windows-Paket getestet.

SHA-256 (Windows)  
d023cd7044ee4c86a5abfcf6d9ee7fdd3c54598ee6a6b210e1e567686dd4f302

# v0.1.0-alpha.2 · 16.12.2026

Arin und Mira gehen zum Sammeln und Trinken selbstständig zu sichtbaren Ressourcen. Erst am Ziel prüfen sie, ob noch etwas vorhanden ist. Die Figuren können aneinander vorbeigehen. Bei abgeschnittenen Antworten bekommt das lokale Modell eine kürzere Anfrage mit den verfügbaren Aktionen.

Neue Gesichter, Frisuren, Kleidung, Gelenke und Gangbewegungen unterscheiden die Figuren. Mit A und D drehst du die Verfolgerkamera, mit dem Mausrad zoomst du. Nah beieinander sind beide Gründer gemeinsam im Bild.

Weiterhin experimentell. Schlaf, Abwarten und langsame Modellantworten können zu längeren Pausen führen. Die lokale Ausweichbewegung ersetzt keine vollständige Wegplanung. Die Modelle sind stilisiert.


Windows x64 · 18 automatisierte Prüfungen bestanden. Beide Agenten haben im Spieltest Ressourcen erreicht und eingesammelt. [Installation und Voraussetzungen](https://github.com/gigafrosxh/ai-world-app#installation). Die macOS-Version ist noch nicht verfügbar.

SHA-256 (Windows)  
e30972dcf726f65834970d83bfa53e39bcc428595f57a717c88b1ad4a62b5ac6

# v0.1.0-alpha.1 · 16.12.2026

Erste spielbare Win64-Testversion mit zwei autonomen Erwachsenen, lokaler Ollama-Anbindung, freier Kamera, Ressourcen, Erinnerungen, Kommunikation, einfachen Bauaktionen, Speichern und Laden. Die Bevölkerungsansicht zeigt erste Daten zu Nachwuchs und Abstammung.

13 automatisierte Prüfungen einschließlich Altersgrenze, gegenseitiger Zustimmung, Geburt und Speicherformat. Im kurzen Windows-Test haben beide Personen lokale Modellaktionen ausgeführt. Keine langfristige Überlebens- oder Generationengarantie.

Bekannte Grenzen sind wiederholte oder ungültige Handlungen, fragmentarische Zieltexte, einfache Körper und Bewegungen, fehlende Hindernisnavigation und stark vereinfachte biologische Regeln. Ein hohes Zeittempo kann die Modellantworten überholen.

SHA-256 des Windows-ZIP-Pakets

`f622762c71677f97b7625b4aa2081ad809d3bb3c89e9f170e840bc6629039bb8`


