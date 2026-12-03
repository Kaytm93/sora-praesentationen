# Formate und ihre Grenzen

Drei Wege, jeder mit eigenen Stärken. Ohne Angabe von Kay baust du das Web-Deck. Verlangt er eine Datei, frag kurz, ob Claude Slides reicht (lässt sich als pptx und PDF exportieren) oder ob es eine echte pptx sein muss.

## 1. Web-Deck als Artifact (Standard)

**Wann:** Kay präsentiert im Browser vom eigenen Laptop. Du brauchst Live-Demos, Regler, eigene Schriften oder einen Look, den Slides nicht kann.

**Was das Deck können muss** (Anforderungen, keine Bauanleitung):
- feste 16:9-Bühne, die ins Fenster skaliert, auf Beamer wie Laptop;
- vor und zurück mit Pfeiltasten, Leertaste, Bild auf/ab und Klick; Zurück stellt den vorherigen Zustand her;
- Vollbild, Schwarzbild und Folienzähler;
- Notizen pro Folie, die sich einblenden lassen. Bewährt ist ein Overlay auf Tastendruck. Eine Referentenansicht in einem zweiten Fenster wäre besser, weil die Klasse das Overlay mitliest. Teste sie aber im Artifact-Viewer, bevor du sie Kay versprichst;
- ein kurzer Bedienhinweis beim Start, der beim ersten Weiterschalten verschwindet;
- reduzierte Bewegung respektieren (Betriebssystem-Einstellung): Endzustände zeigen, Klickschritte bleiben.

**Grenzen der Artifact-Umgebung** (Stand Oktober 2026, prüfen, falls sich etwas geändert hat):
- keine fremden Einbettungen (iFrames von YouTube, Umfrage-Tools, Karten), stattdessen Links, die in einem neuen Tab öffnen;
- externe Bild-URLs werden blockiert, Bilder müssen eingebettet sein. Komprimiere sie (Vollbild etwa 100–300 KB), denn das ganze Deck darf höchstens 16 MB groß sein;
- Schriften nur von Google Fonts, Skripte nur von freigegebenen CDNs (z. B. cdnjs) mit fester Versionsnummer;
- kein Druck, kein Download aus der Seite, kein `alert()`;
- im Browser Gespeichertes bleibt nur in diesem Browser;
- das Deck braucht Internet. In der Schule ist es vorhanden.

**Übergabe:** Das Artifact ist privat, bis Kay es teilt. Er öffnet den Link im Browser und schaltet in den Vollbildmodus.

## 2. Claude Slides

**Wann:** Kay will Texte selbst ändern, die Lehrkraft will eine Datei, und Interaktion ist nicht nötig.

**Stärken:** eigener Editor, Export als pptx oder PDF, einfache Übergänge und Einblendungen.

**Grenzen:** eingebettete Elemente sind im Vortrag nicht anklickbar und werden beim Export zu Standbildern. Das Folienformat ist eine feste Untermenge. Eigene Interaktion und Bewegungsdramaturgie gehen nicht.

Halte dich an die Anleitung, die der Slides-Typ beim Anlegen mitliefert. Die MUSS-Regeln dieses Skills gelten trotzdem.

**Bewährt beim PuG-Wochenbericht (Dezember 2026):** Kay hat aus Claude Slides präsentiert und Titel selbst im Editor geändert. Das Deck liegt als Beispiel unter `../examples/wochenbericht-pug-2026-12-02/`.

**Kays Änderungen übernehmen:** Kay bearbeitet Folien selbst. Hol vor jedem Hochladen den aktuellen Stand der Folien, vergleiche ihn mit deiner Kopie und übernimm seine Änderungen in deine Quelle. Lade nur die Folien hoch, die du wirklich geändert hast, sonst überschreibst du seine Arbeit.

## 3. pptx (Fallback)

**Wann:** Eine Datei muss abgegeben oder in Canva weiterbearbeitet werden.

**Bauen:** mit dem pptx-Skill. Für Canva gilt:
- native Formen statt komplexer Vektorgrafiken, sonst werden sie zu flachen Bildern;
- Standardschriften (Georgia, Calibri, Arial), weil Canva andere Schriften ersetzt;
- keine Gruppen und keine Master-Layouts, weil Canva sie auflöst;
- Bilder eingebettet, nicht verlinkt;
- Animationen gehen in Canva verloren. Kay fügt sie dort bei Bedarf neu hinzu.

**Optionale Werkzeuge in diesem Skill-Ordner:**
- `fix_umlauts.py`: ersetzt ae/oe/ue/ss in Folien und Notizen durch echte Umlaute (`python3 fix_umlauts.py ein.pptx aus.pptx`). Nur nötig, wenn ein Build-Schritt keine Umlaute schreiben kann. Schreibst du direkt UTF-8, brauchst du es nicht.
- `inject_clicks.py`: ergänzt PowerPoint-konforme Klick-Einblendungen. Formen mit demselben Namenspräfix `g<N>_` erscheinen mit einem Klick gemeinsam. `--skip 4,5` lässt Folien statisch, Folie 1 bleibt immer statisch (`python3 inject_clicks.py ein.pptx aus.pptx --skip 4,5`). Grund für das Werkzeug: Ältere Varianten erzeugten Timing-XML, das PowerPoint beim Öffnen „reparierte“ und dabei alle Klicks löschte.

**Prüfen:** die Datei in PDF umwandeln und Seite für Seite ansehen. Lange deutsche Komposita brechen in schmalen Feldern gern mitten im Wort um. Prüfe außerdem, ob PowerPoint die Datei ohne Reparaturdialog öffnet.
