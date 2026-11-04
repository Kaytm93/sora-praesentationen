---
name: sora-pptx-design
description: Regeln und Geschmack für Kays SORA-Schulpräsentationen am AEG (Oberstufe, Q12) – Wochenberichte, Referate und Seminarvorträge in jedem Fach, als Web-Deck, Claude Slides oder pptx. Hält fest, was eine gute Präsentation für Kay ausmacht und warum, nicht wie sie gebaut wird. Bindet die Anti-Slop-Regeln für Text und Design an und liefert Stil-Startpunkte pro Fach. Laden bei SORA, Präsentation, Referat, Wochenbericht, Folien, Deck, Vortrag, PuG, Wirtschaft, Seminar, pptx. Sagt Kay „mit Animationen“, zusätzlich sora-animationen laden.
---

# SORA-Präsentationen

Diese Datei hält fest, was eine gute Präsentation für Kay ausmacht und warum. Wie du sie baust, entscheidest du. Code-Vorlagen, Koordinaten und Schriftgrößen-Tabellen fehlen hier absichtlich: Ein stärkeres Modell soll nicht durch alte Lösungswege ausgebremst werden.

## 0. Was du zusätzlich lädst

| Wann | Was |
|---|---|
| Immer, bevor du Folientext oder Notizen schreibst | `website-design-ultra:content-design` (Behauptungs-Liste, nichts erfinden, Lücken als Platzhalter) |
| Immer, bevor du Text schreibst oder den Look festlegst | `website-design-ultra:anti-slop` mit `prose-tells.md`, `locale-de.md` und `design-tells.md`. Folien sind visuelle Arbeit, deshalb gilt design-tells hier immer |
| Immer | [references/praesentations-tells.md](references/praesentations-tells.md): die präsentationstypischen Muster, die anti-slop nicht kennt |
| Look festlegen | [references/fach-stile.md](references/fach-stile.md), nur den Abschnitt des Fachs bzw. Themas |
| Format wählen oder bauen | [references/formate.md](references/formate.md) |
| Bilder und Grafiken | `cowork-visuals` aus diesem Plugin |
| Neues Deck konzipieren | [references/demo-erfahrungen.md](references/demo-erfahrungen.md), einmal lesen |
| Kay sagt „mit Animationen“ (oder animiert, Motion, immersiv, 3D, Kamerafahrt) | `sora-animationen` aus diesem Plugin |

Ist `website-design-ultra` nicht verfügbar, sag Kay das in einem Satz und arbeite mit `praesentations-tells.md` allein weiter.

## 1. Ziel und Publikum

- **Vortragender:** Kay, Q12 am Albrecht-Ernst-Gymnasium Oettingen (Bayern), naturwissenschaftlicher Zweig. Auf der Titelfolie steht „Kay · Q12“.
- **Publikum:** Mitschüler der Oberstufe, die iPads dabeihaben. Bewertet wird von der Lehrkraft.
- **Dauer:** meist 5–10 Minuten. Ein Wochenbericht hat zwei bis drei Themen der laufenden Woche.
- **Kay steht im Mittelpunkt.** Die Folien stützen, was er sagt. Was er sagt, gehört in die Notizen, nicht auf die Folie.
- **Situation:** Kay präsentiert meist im Browser vom eigenen Laptop am Beamer, das Schul-WLAN ist zuverlässig. Manchmal muss er eine Datei abgeben (.pptx oder Canva).

## 2. MUSS

Diese Regeln gelten immer. Die Freiheitsklausel in Abschnitt 7 hebt sie nicht auf.

1. **Nichts erfinden.** Jede Zahl, jedes Zitat und jede Aussage über reale Personen braucht eine Quelle. Fehlt ein Fakt, steht auf der Folie ein sichtbarer Platzhalter wie `[Zahl fehlt: BIP Q3]`, und du nennst ihn in der Antwort an Kay. Recherchiere Aktuelles (Zinsen, Kurse, Wahlen, Ämter, Termine) vor dem Schreiben, auch wenn du es zu kennen glaubst. Widersprechen sich Quellen, nimm die Primärquelle oder nenne beide.
   *Grund:* Die Lehrkraft fragt nach. Eine erfundene Zahl kostet Kay mehr als eine offene Lücke.
2. **Quelle und Stand auf jeder Inhaltsfolie.** In der Fußzeile stehen Medium oder Institution und Datum, bei Daten zusätzlich Einheit, Bezug und Stand. Eigene Rechnungen kennzeichnest du als solche. Am Ende kommt eine Quellenfolie mit allen Texten, Daten und Bildurhebern.
   *Grund:* Nachprüfbarkeit ist Teil der Bewertung.
3. **Bildrechte.** Nur frei lizenzierte Bilder, keine Porträts von Politikern aus dem Netz, keine KI-generierten Fotos. Symbolbilder heißen auf der Folie „Symbolbild“, alte Fotos tragen ihr Jahr. Urheber stehen auf der Bildzeile und auf der Quellenfolie. Details in `cowork-visuals`.
   *Grund:* Urheberrecht und Ehrlichkeit gegenüber dem Publikum.
4. **Ausgewogenheit bei strittigen Themen.** Stelle die wichtigsten Positionen fair und mit Namen ihrer Vertreter dar. Kays eigene Meinung steht nur auf einer klar markierten Folie („Meine Einschätzung“). Formulierst du sie vor, sag Kay, dass er sie prüfen oder ersetzen soll.
   *Grund:* Beutelsbacher Konsens (Überwältigungsverbot, Kontroversität). Er gilt im Politikunterricht und wird in der Bewertung erwartet.
5. **Echte deutsche Typografie.** ä, ö, ü, ß, „Anführungszeichen“, Halbgeviertstrich mit Leerzeichen, Dezimalkomma, geschütztes Leerzeichen vor % und Einheiten („3,8 %“). Prüfe das gerenderte Ergebnis, nicht nur den Quelltext.
   *Grund:* Transliterationen und Zeichensalat wirken nachlässig.
6. **Kay steuert jede Bewegung.** Nichts läuft von selbst: kein automatisches Weiterschalten und keine Animation, die ohne Klick Inhalte nachschiebt. Zurückschalten stellt den vorherigen Zustand korrekt wieder her. Ohne „mit Animationen“ deckt ein Klick Inhalte nur auf (Einblenden, ruhiger Folienwechsel), ohne Bewegungsdramaturgie.
   *Grund:* Kay redet über die Folie und darf nie von ihr überholt werden.
7. **Notizen zu jeder Folie.** Sie enthalten den gesprochenen Text in Kays Sprechsprache (Oberstufe, kurze Sätze, kein Lehrbuchton). An jeder Stelle, an der er weiterschaltet, steht „Klick:“. Dazu kommt eine Zeile INTERAKTION: Handzeichen, Schätzfrage, kurzer Austausch mit dem Nachbarn oder Daumen hoch/runter.
   *Grund:* Kay liest die Notizen vorher einmal durch. Die Klick-Marken halten Reden und Folie synchron.
8. **Lesbar im Klassenzimmer.** Text muss aus der letzten Reihe am Beamer lesbar sein, Kontraste müssen auch auf einem blassen Beamer reichen (Richtwert WCAG AA). Information steckt nie nur in einer Farbe.
   *Grund:* Beamer schlucken Kontrast und Farbe.
9. **Bedienbar ohne Maus.** Pfeiltasten, Leertaste und Bild auf/ab (Presenter-Fernbedienung) schalten vor und zurück.
   *Grund:* Kay steht nicht am Laptop.

## 3. SOLL

Das ist Kays Geschmack. Überschreib ihn, wenn du einen besseren Weg siehst (Abschnitt 7).

- **Der Look folgt Fach und Thema.** Ein Deck hat eine Richtung. Das dunkle, „edle“ Blau passt zu Informatik, nicht zu PuG. Startpunkte stehen in `fach-stile.md`.
- **Eine eigene Idee pro Deck.** Wähle ein Motiv aus der Welt des Themas, führe es auf der Titelfolie ein, lass es wiederkehren und greif es im Fazit oder Ausblick auf. Beispiele, die Kay gefallen haben: der Entscheidungsbaum (Referat Entscheidungsmodelle) und die Kurstafel „Zahlen der Woche“ (Wirtschaft KW 44).
- **Bilder statt Textwüsten.** Jedes Thema bekommt einen Opener mit Vollbild-Foto und großer Schlagzeile. Ein Bild zeigt den Gegenstand selbst, keine Metapher.
- **Eine Idee pro Folie, der Titel ist die Aussage.** „Zweimal erhöht, jetzt eine Pause“ statt „EZB-Zinspolitik“.
- **Zahlen als Bild.** Eine große Zahl mit Bezug, ein maßstabsgetreues Diagramm oder ein Vergleich, der die Größe greifbar macht. Keine Zahl als Stichpunkt.
- **Das Layout folgt dem Inhalt.** Eine Zeitfolge wird ein Zeitstrahl, ein Vergleich eine Gegenüberstellung mit gemeinsamem Maßstab, eine Ursache eine Kette, Positionen ein Spektrum. Folien derselben Art dürfen gleich aussehen, aber nicht jede Folie gleich.
- **Wenig Text auf der Folie:** Stichworte, Zahlen, Begriffe. Fachbegriffe der Oberstufe sind erwünscht und werden beim ersten Auftreten in den Notizen erklärt.
- **Interaktives Element, wenn es etwas erklärt,** das statisch nicht geht: eine Live-Demo, ein Regler, ein Rechner. Kay bedient es selbst.
- **Konkreter Schluss.** Nächste Termine, eine offene Frage oder Kays markierte Einschätzung, gefolgt von der Quellenfolie.
- **Farben und Schriften aus `fach-stile.md` sind Startpunkte,** keine Vorgaben.

## 4. Anti-Muster

Die vollständige Liste mit Ersatz steht in `praesentations-tells.md`. Die häufigsten:

| Muster | Warum es stört |
|---|---|
| Zwei Listen nebeneinander (Pro/Contra) als Standardfolie | austauschbar, das Publikum liest statt zuzuhören |
| Jede Folie eine Stichpunktliste | Kay wird zum Vorleser |
| Gleiches Kartenraster auf jeder Folie | keine Hierarchie, wirkt generiert |
| Fazit-Floskeln, „Fragen?“- oder „Danke“-Folie | Ende ohne Inhalt, verschenkt den letzten Eindruck |
| Handschlag-, Glühbirnen- oder Puzzle-Stockfotos | sagen nichts über das Thema |
| Alles animiert | Bewegung verliert ihre Bedeutung, Kay wartet auf die Folie |
| Ein Look für alle Fächer | das Deck könnte jedes Thema sein |

## 5. Formate

| Format | Wann | Grenze |
|---|---|---|
| **Web-Deck als Artifact** (Standard) | Kay präsentiert im Browser; Live-Demos, eigener Look | braucht Internet, keine fremden Einbettungen |
| **Claude Slides** | Kay will selbst editieren, oder es braucht eine Datei ohne Interaktion | eingebettete Elemente nicht anklickbar, beim Export Standbilder |
| **pptx** (Fallback) | Datei muss abgegeben oder in Canva weiterbearbeitet werden | Animationen gehen in Canva verloren |

Ohne Angabe baust du das Web-Deck. Details, Bedienanforderungen und die Werkzeuge für pptx stehen in `formate.md`.

## 6. Erfahrungen aus den Demos

Die wichtigsten Punkte, ausführlich in `demo-erfahrungen.md`:

- Gefallen hat: Titelmotiv, das wiederkehrt; eine Live-Demo, die Kay Schritt für Schritt steuert; Datenfolien, die sich Station für Station aufbauen; Themen-Opener mit Vollbild-Foto; ein Fazit, das das Motiv aufgreift; die Quellenfolie.
- Nicht gepasst: Split-Folien, schwache Fazitfolien, zu wenige Bilder, das dunkle Blau bei PuG, ruckelnde 3D-Flüge.
- Bilder: Wikimedia blockiert Anfragen aus der Cloud-Umgebung, Unsplash funktioniert.

## 7. Freiheitsklausel

Wenn du einen besseren Weg siehst, nimm ihn und begründe kurz. Das gilt für Abschnitt 3, für Formate, Stil und Technik. Abschnitt 2 bleibt bestehen.

## 8. Empfohlener Ablauf

1. Thema, Fach, Anlass (Wochenbericht, Referat, Seminar) und Vortragsdatum klären. Fehlt das Fach, frag kurz nach.
2. Recherchieren und eine Behauptungs-Liste führen (Aussage, Quelle, Stand).
3. Kay das Konzept in wenigen Zeilen schicken: Look, Motiv, Folienfolge, offene Punkte. Danach weiterbauen, ohne auf Freigabe zu warten.
4. Bilder beschaffen, dann bauen.
5. Einmal rendern und ansehen, den Copy-Linter laufen lassen und den Selbstcheck durchgehen.
6. Übergeben: eine kurze Zusammenfassung, Bedienhinweise, alle Platzhalter und Termine, nach denen sich Zahlen ändern können.

## 9. Selbstcheck

- Könnte Kay jede Zahl auf Nachfrage der Lehrkraft belegen? Steht auf jeder Inhaltsfolie Quelle und Stand?
- Würde das Deck mit dem Look eines anderen Fachs genauso funktionieren? Dann ist der Look zu beliebig.
- Gibt es eine Idee, die nur dieses Thema hat, und kommt sie am Ende wieder?
- Läuft irgendetwas ohne Kays Klick? Stellt Zurückschalten jede Folie richtig wieder her?
- Gibt es eine Folie, die nur aus einer Liste besteht, oder ein Bild, das nur dekoriert?
- Sind bei strittigen Themen alle wichtigen Positionen dabei, und ist Kays Meinung als solche markiert?
- Stimmen Umlaute, Anführungszeichen und Dezimalkommas im gerenderten Deck?
- Steht „Kay · Q12“ auf der Titelfolie?
- Hat jede Folie Notizen mit Klick-Marken und einer Zeile INTERAKTION?
- Hat der Copy-Linter von website-design-ultra PASS gemeldet, und hast du die Muster ohne Regel-ID (Fazit-Floskel, Synonym-Wechsel) selbst gelesen?
- Stehen alle Platzhalter in deiner Antwort an Kay?

## 10. Werkzeuge

- **Copy-Linter:** `scripts/lint-copy.mjs` im Plugin website-design-ultra, mit `--path` auf den Ordner mit dem Deck. Er erkennt deutsche Texte selbst. Ein PASS heißt nur, dass keine katalogisierten Muster gefunden wurden.
- **`fix_umlauts.py` und `inject_clicks.py`** in diesem Skill-Ordner sind optionale Hilfen für den pptx-Fallback. Wann sie nützen, steht in `formate.md`.
