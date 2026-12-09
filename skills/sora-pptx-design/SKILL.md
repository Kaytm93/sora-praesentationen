---
name: sora-pptx-design
description: Regeln und Geschmack für Kays SORA-Schulpräsentationen am AEG (Oberstufe, Q12) – Wochenberichte, Referate und Seminarvorträge in jedem Fach, als Web-Deck, Claude Slides oder pptx, dazu das Stichpunkt-Skript für den Vortrag. Hält fest, was eine gute Präsentation für Kay ausmacht und warum, nicht wie sie gebaut wird. Bindet die Anti-Slop-Regeln für Text und Design an, liefert Stil-Startpunkte pro Fach und einen gehaltenen Wochenbericht als Beispiel. Laden bei SORA, Präsentation, Referat, Wochenbericht, Folien, Deck, Vortrag, Präsentationsskript, PuG, Wirtschaft, Seminar, pptx. Sagt Kay „mit Animationen“, zusätzlich sora-animationen laden.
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
| Wochenbericht bauen oder Skript schreiben | [examples/wochenbericht-pug-2026-12-02/README.md](examples/wochenbericht-pug-2026-12-02/README.md): ein gehaltener Wochenbericht mit Vorschaubildern, Folien und Stichpunkt-Skript |
| Kay sagt „mit Animationen“ (oder animiert, Motion, immersiv, 3D, Kamerafahrt) | `sora-animationen` aus diesem Plugin |

Ist `website-design-ultra` nicht verfügbar, sag Kay das in einem Satz und arbeite mit `praesentations-tells.md` allein weiter.

## 1. Ziel und Publikum

- **Vortragender:** Kay, Q12 am Albrecht-Ernst-Gymnasium Oettingen (Bayern), naturwissenschaftlicher Zweig. Auf der Titelfolie steht „Kay · Q12“.
- **Publikum:** Mitschüler der Oberstufe, die iPads dabeihaben. Bewertet wird von der Lehrkraft.
- **Dauer:** meist 5–10 Minuten. Ein Wochenbericht hat zwei bis drei Themen der laufenden Woche. Der PuG-Wochenbericht hat ein innen- und ein außenpolitisches Thema und dauert etwa 10 Minuten; die Diskussion am Ende zählt nicht mit. Vorgaben der Lehrkraft: Einstieg mit Aufhänger, Mitschüler einbeziehen, zum Schluss eine gut diskutierbare, nicht zu komplizierte Diskussionsfrage.
- **Kay steht im Mittelpunkt.** Er trägt frei vor und liest nie ab. Die Folien stützen, was er sagt. Was er sagt, gehört als Stichpunkte in die Notizen, nicht auf die Folie.
- **Situation:** Kay präsentiert meist im Browser vom eigenen Mac am Beamer, die Notizen sieht nur er. Das Schul-WLAN ist zuverlässig. Manchmal muss er eine Datei abgeben (.pptx oder Canva).

## 2. MUSS

Diese Regeln gelten immer. Die Freiheitsklausel in Abschnitt 7 hebt sie nicht auf.

1. **Nichts erfinden.** Jede Zahl, jedes Zitat und jede Aussage über reale Personen braucht eine Quelle. Fehlt ein Fakt, steht auf der Folie ein sichtbarer Platzhalter wie `[Zahl fehlt: BIP Q3]`, und du nennst ihn in der Antwort an Kay. Recherchiere Aktuelles (Zinsen, Kurse, Wahlen, Ämter, Termine) vor dem Schreiben, auch wenn du es zu kennen glaubst. Widersprechen sich Quellen, nimm die, die näher an den Daten ist (Behörde, Statistikamt, öffentlich-rechtlicher Sender), oder nenne beide.
   *Grund:* Die Lehrkraft fragt nach. Eine erfundene Zahl kostet Kay mehr als eine offene Lücke.
2. **Quellen kurz und nachprüfbar.** Jede Inhaltsfolie hat unten eine einzige Quellenzeile: Medium oder Institution und Datum, bei Daten der Stand. Eigene Rechnungen kennzeichnest du knapp („eigene Rechnung“). Alles Genauere (Vermittler, Auszählstand, Meldungsnummern) gehört in die Notizen. Am Ende kommt eine Quellenfolie mit den wichtigsten Quellen, nach Thema gruppiert, jede mit dem direkten Link zum Artikel und nicht zur Startseite. Es sind nur so viele, wie lesbar auf die Folie passen, meist um die 15. Fotos stehen dort nur als Link, ohne Lizenzname und ohne Plattform. Weitere Quellen kommen in die Notizen der Quellenfolie. Dazu kommt der KI-Hinweis (MUSS 13).
   *Grund:* Nachprüfbarkeit ist Teil der Bewertung. Lange Fußzeilen und Lizenzangaben machen die Folien unruhig, und niemand liest sie (Rückmeldung Dezember 2026).
3. **Bildrechte.** Nur frei lizenzierte Bilder, keine Porträts von Politikern aus dem Netz, keine KI-generierten Fotos. Auf der Folie steht keine Bildzeile, der Link zum Foto steht auf der Quellenfolie. Nimm bevorzugt Bilder, die keine Namensnennung verlangen (Unsplash, Pexels, gemeinfrei). Verlangt eine Lizenz die Nennung (CC BY), stehen Urheber und Lizenz in einer Zeile auf der Quellenfolie. Könnte man ein Symbolbild für ein Foto des echten Ereignisses halten oder ist ein Foto alt, steht das in den Notizen, und Kay sagt es dazu. Details in `cowork-visuals`.
   *Grund:* Urheberrecht und Ehrlichkeit gegenüber dem Publikum. Die Bildzeile auf dem Foto sah unruhig aus, und „Symbolbild“ wird nicht bewertet (Rückmeldung Dezember 2026).
4. **Ausgewogenheit bei strittigen Themen.** Stelle die wichtigsten Positionen fair und mit Namen ihrer Vertreter dar. Kays eigene Meinung steht nur auf einer klar markierten Folie („Meine Einschätzung“) oder kommt nur mündlich und klar angesagt. Formulierst du sie vor, sag Kay, dass er sie prüfen oder ersetzen soll.
   *Grund:* Beutelsbacher Konsens (Überwältigungsverbot, Kontroversität). Er gilt im Politikunterricht und wird in der Bewertung erwartet.
5. **Echte deutsche Typografie.** ä, ö, ü, ß, „Anführungszeichen“, Halbgeviertstrich mit Leerzeichen, Dezimalkomma, geschütztes Leerzeichen vor % und Einheiten („3,8 %“). Prüfe das gerenderte Ergebnis, nicht nur den Quelltext.
   *Grund:* Transliterationen und Zeichensalat wirken nachlässig.
6. **Kay steuert jede Bewegung.** Nichts läuft von selbst: kein automatisches Weiterschalten und keine Animation, die ohne Klick Inhalte nachschiebt. Zurückschalten stellt den vorherigen Zustand korrekt wieder her. Ohne „mit Animationen“ deckt ein Klick Inhalte nur auf (Einblenden, ruhiger Folienwechsel), ohne Bewegungsdramaturgie.
   *Grund:* Kay redet über die Folie und darf nie von ihr überholt werden.
7. **Notizen als Stichpunkte zu jeder Folie.** Keine ausformulierten Sätze. Pro Klick stehen da: was Kay sagen will, die Quelle zum Mitsprechen („laut Bundestag“), Fachbegriffe in einem halben Satz erklärt und bei zitierten Personen, wer sie sind und wo sie es gesagt haben. An jeder Stelle, an der er weiterschaltet, steht „Klick:“. Wo er die Klasse einbezieht, steht INTERAKTION, im Wochenbericht an zwei bis drei Stellen. Diese Fragen stellt er mündlich (MUSS 12). Was er nur bei Zeit oder auf Nachfrage braucht, ist als „Falls Zeit“ oder „Falls jemand fragt“ markiert.
   *Grund:* Kay trägt frei vor. Ausformulierter Text verleitet zum Ablesen und sprengt die Zeit. Die Klick-Marken halten Reden und Folie synchron.
8. **Lesbar im Klassenzimmer.** Text muss aus der letzten Reihe am Beamer lesbar sein, Kontraste müssen auch auf einem blassen Beamer reichen (Richtwert WCAG AA). Information steckt nie nur in einer Farbe.
   *Grund:* Beamer schlucken Kontrast und Farbe.
9. **Bedienbar ohne Maus.** Pfeiltasten, Leertaste und Bild auf/ab (Presenter-Fernbedienung) schalten vor und zurück.
   *Grund:* Kay steht nicht am Laptop.
10. **Die Zeit hält.** Zähl vor der Übergabe die Sprechzeit: rund 130 gesprochene Wörter pro Minute, dazu die Zeit für Fragen an die Klasse. Ob eine Diskussion mitzählt, klärst du mit Kay (beim PuG-Wochenbericht nicht). Passt es nicht, streichst du Inhalte oder markierst sie als „Falls Zeit“.
    *Grund:* Kay hat eine feste Zeit. Im Dezember 2026 war das Deck zu voll und musste kurz vor dem Vortrag gekürzt werden. Ausformuliert lag das Skript bei 11 statt 10 Minuten.
11. **Nur deutschsprachige Quellen.** Recherchiere und zitiere nur deutschsprachige Medien, Behörden und Institute, auch bei Auslandsthemen: Über eine Wahl in Spanien berichten Tagesschau, ZDF oder Deutschlandfunk. Steht ein Fakt nur in einer fremdsprachigen Quelle, lässt du ihn weg oder fragst Kay.
    *Grund:* Vorgabe von Kay (Dezember 2026). Klasse und Lehrkraft können deutsche Quellen ohne Übersetzung nachlesen.
12. **Fragen an die Klasse erst mündlich.** Schätzfragen, Fragen an die Klasse, Handzeichen und andere Einbindungen des Publikums stehen standardmäßig nur in den Notizen und im Skript, markiert als INTERAKTION. Auf die Folie kommen sie erst, wenn Kay sie ausdrücklich freigibt. Dafür nennst du sie ihm im Konzept (Abschnitt 8, Schritt 3). Ausnahme: Die Diskussionsfrage am Schluss steht auf ihrer Folie.
    *Grund:* Kay entscheidet selbst, was die Klasse davon schriftlich sieht (Rückmeldung Dezember 2026).
13. **KI-Hinweis auf der Quellenfolie.** Jedes Deck hat auf der Quellenfolie einen kleinen Block mit der Überschrift „KI-Hinweis“ und genau diesem Text: „Erstellt mit Hilfe von Claude für Recherche, Folienaufbau und Notizen. Alle Angaben wurden anhand der verlinkten Quellen geprüft.“ Der Block steht in normaler Textgröße bei den Links, nicht in der Fußzeile, und gehört in jedes Format. Ändere den Wortlaut nur, wenn er sonst nicht stimmt: Hast du einen der drei Teile nicht übernommen, etwa die Recherche, weil Kay alle Quellen mitbringt, lässt du diesen Teil weg. Damit der zweite Satz stimmt, gleichst du vor der Übergabe jede Zahl und jede Aussage mit ihrer verlinkten Quelle ab.
    *Grund:* Kay muss offenlegen, wofür er KI genutzt hat. Den Wortlaut hat er selbst festgelegt (Dezember 2026).

## 3. SOLL

Das ist Kays Geschmack. Überschreib ihn, wenn du einen besseren Weg siehst (Abschnitt 7).

- **Der Look folgt Fach und Thema.** Ein Deck hat eine Richtung. Das dunkle, „edle“ Blau passt zu Informatik, nicht zu PuG. Startpunkte stehen in `fach-stile.md`.
- **Eine eigene Idee pro Deck.** Wähle ein Motiv aus der Welt des Themas, führe es auf der Titelfolie ein, lass es wiederkehren und greif es im Fazit oder Ausblick auf. Beispiele, die Kay gefallen haben: der Entscheidungsbaum (Referat Entscheidungsmodelle) und die Kurstafel „Zahlen der Woche“ (Wirtschaft KW 44).
- **Bilder statt Textwüsten.** Jedes Thema bekommt einen Opener mit Vollbild-Foto und großer Schlagzeile. Ein Bild zeigt den Gegenstand selbst, keine Metapher.
- **Eine Idee pro Folie, der Titel ist kurz.** Er nennt das konkrete Thema oder stellt eine echte Frage, höchstens etwa sieben Wörter: „Wahl in Spanien“, „Wofür gibt der Bund 2027 das Geld aus?“. Die Aussage macht Kay oder die Grafik. Ganze Aussagesätze („Zwei gescheiterte Wohnungsgesetze haben die Neuwahl ausgelöst“), Zählformeln („Drei Änderungen, die uns direkt betreffen“) und Abstimmungsergebnisse im Titel wirken generiert. Kay hat solche Titel selbst ersetzt. Die Diskussionsfrage darf als Titel länger sein.
- **Zahlen als Bild.** Eine große Zahl mit Bezug, ein maßstabsgetreues Diagramm oder ein Vergleich, der die Größe greifbar macht. Keine Zahl als Stichpunkt. Die Aussage zu einem Diagramm nennt eine Tendenz mit klarem Bezug („2030 fast doppelt so viel wie 2027“), keinen losen Faktor („2,6-mal so viel“). Jede Zahl steht nur an einer Stelle im Deck.
- **Das Layout folgt dem Inhalt.** Eine Zeitfolge wird ein Zeitstrahl, ein Vergleich eine Gegenüberstellung mit gemeinsamem Maßstab, eine Ursache eine Kette, Positionen ein Spektrum. Folien derselben Art dürfen gleich aussehen, aber nicht jede Folie gleich.
- **Wenig Text auf der Folie:** Stichworte, Zahlen, Begriffe. Fachbegriffe der Oberstufe sind erwünscht und werden beim ersten Auftreten in den Notizen erklärt.
- **Interaktives Element, wenn es etwas erklärt,** das statisch nicht geht: eine Live-Demo, ein Regler, ein Rechner. Kay bedient es selbst.
- **Diskussionsfrage einfach.** Eine kurze Frage in Alltagssprache mit zwei bis drei klaren Wegen: „Wie sollte Deutschland die hohen Kosten tragen: durch Schulden, höhere Steuern oder Sparen?“. Keine verschachtelte Frage mit „eher … als …“. Falls es stockt, steht in den Notizen je Weg ein Gedanke dafür und einer dagegen, ohne Wertung.
- **Konkreter Schluss.** Nächste Termine, eine offene Frage oder Kays markierte Einschätzung, gefolgt von der Quellenfolie.
- **Farben und Schriften aus `fach-stile.md` sind Startpunkte,** keine Vorgaben.

## 4. Anti-Muster

Die vollständige Liste mit Ersatz steht in `praesentations-tells.md`. Die häufigsten:

| Muster | Warum es stört |
|---|---|
| Zwei Listen nebeneinander (Pro/Contra) als Standardfolie | austauschbar, das Publikum liest statt zuzuhören |
| Jede Folie eine Stichpunktliste | Kay wird zum Vorleser |
| Aussagesatz oder Zählformel als Titel | wirkt generiert und nimmt Kay die Pointe |
| Gleiches Kartenraster auf jeder Folie | keine Hierarchie, wirkt generiert |
| Lange Fußzeilen, Bildzeilen, Lizenzangaben | machen die Folie unruhig, niemand liest sie |
| Fazit-Floskeln, „Fragen?“- oder „Danke“-Folie | Ende ohne Inhalt, verschenkt den letzten Eindruck |
| Handschlag-, Glühbirnen- oder Puzzle-Stockfotos | sagen nichts über das Thema |
| Alles animiert | Bewegung verliert ihre Bedeutung, Kay wartet auf die Folie |
| Ein Look für alle Fächer | das Deck könnte jedes Thema sein |

## 5. Formate

| Format | Wann | Grenze |
|---|---|---|
| **Web-Deck als Artifact** (Standard) | Kay präsentiert im Browser; Live-Demos, eigener Look | braucht Internet, keine fremden Einbettungen |
| **Claude Slides** | Kay will selbst editieren (so beim PuG-Wochenbericht Dezember 2026), oder es braucht eine Datei ohne Interaktion | eingebettete Elemente nicht anklickbar, beim Export Standbilder |
| **pptx** (Fallback) | Datei muss abgegeben oder in Canva weiterbearbeitet werden | Animationen gehen in Canva verloren |

Ohne Angabe baust du das Web-Deck. Details, Bedienanforderungen und die Werkzeuge für pptx stehen in `formate.md`.

## 6. Erfahrungen aus den Demos

Die wichtigsten Punkte, ausführlich in `demo-erfahrungen.md`:

- Gefallen hat: Titelmotiv, das wiederkehrt; eine Live-Demo, die Kay Schritt für Schritt steuert; Datenfolien, die sich Station für Station aufbauen; Themen-Opener mit Vollbild-Foto; ein Fazit, das das Motiv aufgreift; die Quellenfolie.
- Nicht gepasst: Split-Folien, schwache Fazitfolien, zu wenige Bilder, das dunkle Blau bei PuG, ruckelnde 3D-Flüge.
- Der PuG-Wochenbericht vom 2. Dezember 2026 lief sehr gut: Wahlergebnis mit Frage an die Klasse als Einstieg, Zeitstrahl, Schätzfrage als Brücke zwischen den Themen, Stichpunkt-Skript mit Zeitplan. Danach geändert: kürzere Titel, einfachere Quellen, keine Bildzeile, Stichpunkt-Notizen, Zeit nachzählen, einfachere Diskussionsfrage, KI-Hinweis auf der Quellenfolie. Das Deck liegt als Beispiel in `examples/`.
- Bilder: Wikimedia blockiert Anfragen aus der Cloud-Umgebung, Unsplash funktioniert.

## 7. Freiheitsklausel

Wenn du einen besseren Weg siehst, nimm ihn und begründe kurz. Das gilt für Abschnitt 3, für Formate, Stil und Technik. Abschnitt 2 bleibt bestehen.

## 8. Empfohlener Ablauf

1. Thema, Fach, Anlass (Wochenbericht, Referat, Seminar) und Vortragsdatum klären, dazu die Zeitvorgabe und ob eine Diskussion mitzählt. Fehlt das Fach, frag kurz nach.
2. Auf Deutsch recherchieren (MUSS 11) und eine Behauptungs-Liste führen (Aussage, Quelle, Stand).
3. Kay das Konzept in wenigen Zeilen schicken: Look, Motiv, Folienfolge, geplante Fragen an die Klasse, offene Punkte. Danach weiterbauen, ohne auf Freigabe zu warten. Die Fragen an die Klasse bleiben dabei in Notizen und Skript, bis Kay eine für die Folie freigibt (MUSS 12).
4. Bilder beschaffen, dann bauen.
5. Sprechzeit nachzählen (MUSS 10), jede Angabe mit ihrer verlinkten Quelle abgleichen (MUSS 13), einmal rendern und ansehen, den Copy-Linter laufen lassen und den Selbstcheck durchgehen.
6. Übergeben: eine kurze Zusammenfassung, Bedienhinweise, alle Platzhalter und Termine, nach denen sich Zahlen ändern können.
7. Auf Wunsch ein Präsentationsskript als Doc: Zeitplan als Tabelle, pro Folie Stichpunkte mit Klick-Marken, Quellen zum Mitsprechen, „Falls Zeit“ und „Falls jemand fragt“. Wo Kays eigene Formulierung sachlich nicht stimmt, steht „Achtung beim Formulieren“ mit der richtigen Fassung (Beispiel: Das Budapester Memorandum war kein Beistandsvertrag).
8. Am Abend vor dem Vortrag den Stand prüfen: vorläufige Zahlen, laufende Verhandlungen, Termine. Änderungen in Notizen und Skript nachziehen.
9. Änderungen nach der Übergabe: Folien änderst du nur, wenn Kay es ausdrücklich sagt. Wer nach dem Skript fragt, will keine Folienänderung. Kay bearbeitet Folien auch selbst im Editor. Hol deshalb vor jedem Hochladen den aktuellen Stand, übernimm seine Änderungen in deine Quelle und lade nur die Folien hoch, die du wirklich geändert hast.

## 9. Selbstcheck

- Könnte Kay jede Zahl auf Nachfrage der Lehrkraft belegen? Hat jede Inhaltsfolie eine einzeilige Quelle?
- Stammen alle Quellen aus deutschsprachigen Medien, Behörden oder Instituten?
- Ist jeder Titel kurz, ein Thema oder eine echte Frage, ohne Aussagesatz und Zählformel?
- Steht jede Zahl nur an einer Stelle, und nennt jede Diagramm-Aussage einen klaren Bezug?
- Passt die gezählte Sprechzeit in die Vorgabe?
- Ist die Diskussionsfrage kurz, mit zwei bis drei klaren Wegen?
- Würde das Deck mit dem Look eines anderen Fachs genauso funktionieren? Dann ist der Look zu beliebig.
- Gibt es eine Idee, die nur dieses Thema hat, und kommt sie am Ende wieder?
- Läuft irgendetwas ohne Kays Klick? Stellt Zurückschalten jede Folie richtig wieder her?
- Gibt es eine Folie, die nur aus einer Liste besteht, oder ein Bild, das nur dekoriert?
- Sind bei strittigen Themen alle wichtigen Positionen dabei, und ist Kays Meinung als solche markiert?
- Stimmen Umlaute, Anführungszeichen und Dezimalkommas im gerenderten Deck?
- Steht „Kay · Q12“ auf der Titelfolie?
- Hat jede Folie Stichpunkt-Notizen mit Klick-Marken, und ist INTERAKTION dort markiert, wo Kay die Klasse einbezieht?
- Stehen Fragen an die Klasse nur in Notizen und Skript, außer Kay hat eine für die Folie freigegeben?
- Hat die Quellenfolie direkte Links, nach Thema gruppiert, und Fotos nur als Link? Steht auf keinem Foto eine Bildzeile?
- Steht der KI-Hinweis im Wortlaut von MUSS 13 auf der Quellenfolie, und hast du jede Angabe mit ihrer Quelle abgeglichen?
- Hat der Copy-Linter von website-design-ultra PASS gemeldet, und hast du die Muster ohne Regel-ID (Fazit-Floskel, Synonym-Wechsel) selbst gelesen?
- Stehen alle Platzhalter in deiner Antwort an Kay?

## 10. Werkzeuge

- **Copy-Linter:** `scripts/lint-copy.mjs` im Plugin website-design-ultra, mit `--path` auf den Ordner mit dem Deck. Er erkennt deutsche Texte selbst. Ein PASS heißt nur, dass keine katalogisierten Muster gefunden wurden.
- **`fix_umlauts.py` und `inject_clicks.py`** in diesem Skill-Ordner sind optionale Hilfen für den pptx-Fallback. Wann sie nützen, steht in `formate.md`.
