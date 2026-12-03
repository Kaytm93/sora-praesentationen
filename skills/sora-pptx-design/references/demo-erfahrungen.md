# Erfahrungen aus den Demos

Vier Testdecks aus Oktober 2026 und ein gehaltener Wochenbericht aus Dezember 2026. Was Kay gefallen hat, was nicht, und was technisch aufgefallen ist. Lies das einmal, bevor du ein neues Deck konzipierst. Die Decks selbst sind Kays Artifacts und lassen sich bei Bedarf mit dem Artifact-Tool lesen.

## Demo 1: Referat „Entscheidungsmodelle“ als Web-Deck

Fach Informatik/W-Seminar, dunkler Look, Entscheidungsbaum als Kamera-Ebene hinter allen Folien.

- **Gefallen:** der Entscheidungsbaum als eigenes Titelmotiv, das wiederkehrt und im Fazit aufgegriffen wird; die Live-Demo, die Kay Schritt für Schritt steuert (Eingabe tippt sich, Antwort kommt erst beim nächsten Klick); das Raster 14 von 15, das sich füllt; die Quellenfolie.
- **Nicht gepasst:** Die Seite „Wofür / Grenzen“ war eine Standard-Split-Folie mit zwei Listen und wirkte austauschbar. Die Fazitfolie war in der ersten Version schwach. Zu wenige Bilder.
- **Lehre:** Der dunkle, „edle“ Look passt zu Informatik. Übertragen auf PuG passte er nicht.

## Demo 2: derselbe Inhalt in Claude Slides

- **Erkenntnis:** Eingebettete Elemente sind im Vortrag nicht anklickbar, beim Export als pptx oder PDF werden sie zu Standbildern. Für Decks mit Live-Demo ist Slides deshalb die schwächere Wahl.

## Demo 3: PuG-Wochenbericht KW 44 im Zeitungs-Look

Israel-Wahl, Spritpreisdeckel, US-Midterms. Jedes Thema lag auf einer eigenen Tiefenebene mit 3D-Kameraflug.

- **Gefallen:** Themen-Opener mit Vollbild-Foto und großer Schlagzeile; der Zeitstrahl Station für Station; die Preisskala mit dem Tankrabatt-Balken, der zeigt, wie wenig er vom Anstieg ausgleicht; der Zeitungs-Look als Antwort auf „Look kommt vom Fach“.
- **Nicht gepasst:** Die 3D-Flüge waren nicht ganz flüssig. Daraus folgt: Starke Bewegung nur auf ausdrücklichen Wunsch, und dann vorher auf Kays Hardware testen.
- **Technik:** Politiker-Porträts aus dem Netz sind tabu. Symbolbilder mit Jahr kennzeichnen (Preistafel von 2024).

## Demo 4: Wirtschafts-Wochenbericht KW 44

EZB-Zinspause und Lagardes Rückzug, ifo-Geschäftsklima, Frankreichs Risikoaufschlag. Gebaut am 29.10.2026.

- **Umgesetzt:** Look aus der Welt des Wirtschaftsteils (Millimeterpapier, Tiefblau, Teal steigt, Orange fällt); Leitmotiv Fallblatt-Kurstafel „Zahlen der Woche“, die auf der Titelfolie die drei Werte einklappt und im Ausblick auf die nächsten Termine umklappt; Opener mit Vollbild-Fotos; Zinstreppe, die sich Stufe für Stufe zeichnet; ifo-Schere zwischen Lage und Erwartungen; ein Live-Rechner, mit dem Kay den Risikoaufschlag einstellt; jede Bewegung auf Klick.
- **Rückmeldung:** angenommen, keine Detailkritik. Danach folgte der Auftrag, das Plugin umzubauen.
- **Technik:** Wikimedia Commons blockierte Anfragen aus der Cloud-Umgebung (HTTP 429), Unsplash-Bilder ließen sich laden. Mit eingebetteten Bildern war das Deck rund 1 MB groß. Der Copy-Linter meldete PASS. Ein Darstellungsfehler entstand, weil zwei Komponenten denselben allgemeinen Klassennamen benutzten. Gefunden hat ihn ein einziger Render mit Screenshot, deshalb vor der Übergabe immer einmal ansehen.

## Wochenbericht PuG, 2. Dezember 2026 (Claude Slides, gehalten)

Wahl in Spanien als außenpolitisches Thema (Ergebnis, Mehrheit, gescheiterte Regierung, Wohnungspreise) und Bundeshaushalt 2027 als innenpolitisches (Weg, Ausgaben, Zinsen, drei Änderungen, Positionen). Dazwischen eine Schätzfrage, am Ende die Diskussion. 11 Folien, etwa 10 Minuten plus Diskussion. Das Deck liegt als Beispiel unter `../examples/wochenbericht-pug-2026-12-02/`.

- **Gefallen:** Der Vortrag lief laut Kay sehr gut. Einstieg mit dem Wahlergebnis und der Frage „Was sticht euch heraus?“, Auflösung auf der nächsten Folie; Zeitstrahl Station für Station; Schätzfrage „Schulden pro Kopf“ als Brücke zwischen den Themen; Kassenbon „Rechnung 2027“ als Motiv der Diskussionsfolie; ein Stichpunkt-Skript mit Zeitplan.
- **Nicht gepasst:** zu viel Inhalt (eine Folie flog raus, die neuen Kredite kamen doppelt vor); lange Aussagesätze als Titel, zwei davon hat Kay ersetzt; „2,6-mal so viel“ als Aussage zum Zinsdiagramm; lange Fußzeilen und Lizenzangaben auf der Quellenfolie; die Bildzeile auf dem Foto; eine verschachtelte Diskussionsfrage; ausformulierte Notizen, mit denen das Skript bei 11 statt 10 Minuten lag.
- **Technik:** Kay hat im Editor selbst Folien geändert. Vor jedem Hochladen den aktuellen Stand holen, sonst gehen seine Änderungen verloren. Vorläufige Zahlen (Wahlergebnis ohne Auslandsstimmen, laufende Koalitionsgespräche) am Vorabend noch einmal prüfen. Wer nach dem Skript fragt, will keine Änderung an den Folien.

## Was über alle Demos gilt

- Ein Motiv aus der Welt des Themas trägt das Deck und macht Titel und Schluss stark.
- Weniger ist mehr: kurze Titel, schlichte Quellen, jede Zahl einmal, die Sprechzeit nachgezählt.
- Kay will steuern: Live-Elemente und Aufbauten laufen in Klick-Schritten.
- Bilder machen den Unterschied zwischen Wochenbericht und Textvortrag.
- Die schwächsten Stellen waren immer Folien nach Schema: Split, Liste, Fazit-Floskel.
- Kurz das Konzept an Kay zu schicken, bevor gebaut wird, hat sich bewährt.
