---
name: sora-animationen
description: Bewegungsregeln für Kays SORA-Präsentationen. Nur laden, wenn Kay ausdrücklich „mit Animationen“ sagt oder sinngemäß animiert, mit Motion, Bewegung, immersiv, 3D oder Kamerafahrt verlangt. Ergänzt sora-pptx-design und ersetzt es nicht. Legt fest, welche Bewegung etwas erklärt, wie Kay sie per Klick steuert und wo die Grenzen bei Leistung und Lesbarkeit liegen. Ohne diese Nennung bleibt ein Deck bei Klick-Einblendungen.
---

# SORA-Animationen

Bewegung zeigt, was ein Standbild nicht zeigen kann: Veränderung, Reihenfolge, Ursache und Wirkung, Größenverhältnisse, Zusammenhang zwischen zwei Folien. Eine Bewegung, die nichts davon tut, lässt du weg.

Dieser Skill gilt zusätzlich zu `sora-pptx-design`. Dessen MUSS-Regeln bleiben bestehen, vor allem MUSS 6: Kay steuert jede Bewegung.

## 1. Stufen

| Stufe | Auslöser | Was erlaubt ist |
|---|---|---|
| **0 – ohne diesen Skill** | keine Nennung | Inhalte per Klick aufdecken, ruhiger Folienwechsel |
| **1 – erklärende Bewegung** | „mit Animationen“, „animiert“ | Diagramme bauen sich auf, Zeitstrahl Station für Station, Motiv-Animation, Vorher-Nachher-Übergang, Live-Demo in Schritten |
| **2 – räumliche Bewegung** | ausdrücklich: „3D“, „immersiv“, „Kamerafahrt“, „Partikel“, „Parallaxe“ | Kamerafahrten, Tiefenebenen, Partikel, Parallaxe, zusätzlich zu Stufe 1 |

„Mit Animationen“ allein heißt Stufe 1. Stufe 2 nur, wenn Kay sie benennt. Lade dann zusätzlich `website-design-ultra:motion-system` und für echte 3D-Szenen `website-design-ultra:immersive-3d`.

## 2. MUSS

1. **Jede Bewegung startet mit Kays Klick.** Ein Klick darf eine kurze Sequenz auslösen, die nach etwa 1,5 Sekunden fertig ist und dann ruht. Nichts schiebt danach Inhalte nach. Dauerbewegung im Hintergrund gibt es nur in Stufe 2, dezent, ohne Inhalt und abschaltbar.
   *Grund:* Kay redet über die Folie und darf nicht auf sie warten oder von ihr überholt werden.
2. **Zurück und Springen funktionieren.** Ein Klick zurück stellt den vorigen Zustand sofort her; eine Rückwärts-Animation ist nicht nötig. Wer auf eine Folie springt, sieht ihren richtigen Endzustand. Schnelles Weiterklicken während einer Animation führt zu einem sauberen Zustand: Die laufende Animation wird abgeschlossen oder abgebrochen.
   *Grund:* Im Vortrag klickt Kay auch mal zu schnell oder geht für eine Frage zurück.
3. **Der Endzustand ist eine gute Folie.** Jede animierte Folie funktioniert als Standbild: im Screenshot, im PDF und wenn ein Skript nicht lädt.
   *Grund:* Screenshots, Thumbnails und Exporte zeigen den Endzustand, und Technik fällt im Klassenzimmer aus.
4. **Reduzierte Bewegung respektieren.** Ist sie im Betriebssystem eingestellt, erscheinen Endzustände ohne Bewegung. Die Klickschritte bleiben.
   *Grund:* Barrierefreiheit. Außerdem ist das der schnelle Notschalter, falls der Beamer-Laptop ruckelt.
5. **Flüssig auf Kays Hardware.** Animiere Transform und Deckkraft, nicht Layout-Eigenschaften. Lass große Fotos nicht während der Bewegung skalieren, halte wenige Ebenen gleichzeitig in Bewegung und teste vor der Übergabe einmal in Bewegung, nicht nur als Screenshot.
   *Grund:* Die 3D-Flüge der PuG-Demo ruckelten, vermutlich wegen großer Fotoebenen und vieler gleichzeitiger 3D-Schichten.
6. **Bewegung hat eine Bedeutung.** Richtung und Art passen zur Aussage: Steigendes bewegt sich nach oben, Zeit läuft in Leserichtung nach rechts, Ursache kommt vor Wirkung. Bewegung und Farbe sind nie das einzige Merkmal einer Information.
   *Grund:* Sonst lenkt Bewegung ab, statt zu erklären.

## 3. SOLL

Kays Geschmack, überschreibbar mit kurzer Begründung.

- **Eine orchestrierte Bewegung pro Folie** statt vieler kleiner Effekte.
- **Richtwerte für die Dauer:** einzelne Elemente 0,3–0,8 s, Diagramm-Aufbau bis etwa 1,2 s, Folienwechsel bis 0,5 s.
- **Ruhig ausrollende Kurven.** Federn oder Überschwingen nur, wenn es etwas bedeutet, etwa einen Aufprall oder einen Rückschlag.
- **Das Motiv bewegt sich wieder.** Was auf der Titelfolie passiert, passiert am Ende noch einmal mit neuem Inhalt (Baum, Kurstafel).
- **Zahlen zählen nur hoch, wenn der Weg dorthin etwas bedeutet.** Sonst erscheinen sie einfach.
- **Live-Demos in Schritten:** Eingabe, Verarbeitung, Ergebnis, jeder Schritt ein Klick. Das Ergebnis kommt erst, wenn Kay so weit ist.
- **Die Bibliothek ist deine Wahl.** Bewährt hat sich GSAP mit fester Version vom CDN. In Claude Slides stehen nur Übergänge und Einblendungen zur Verfügung, in pptx Klick-Einblendungen (siehe `formate.md` im Hauptskill).

## 4. Muster, die etwas erklären

| Muster | Erklärt | Bewährt in |
|---|---|---|
| Linie oder Stufe zeichnet sich Abschnitt für Abschnitt | Entwicklung über die Zeit | Zinstreppe (Wirtschaft KW 44) |
| Zeitstrahl Station für Station | Reihenfolge, Abstände | PuG KW 44, Entscheidungsmodelle |
| Raster füllt sich Feld für Feld | Anteil, „14 von 15“ | Entscheidungsmodelle |
| Balken wächst auf Wert, zweiter Balken daneben | Größenverhältnis | Tankrabatt gegen Preisanstieg (PuG KW 44) |
| Wert wandert, alter Wert bleibt als Kontur stehen | Veränderung mit Bezugspunkt | Risikoaufschlag (Wirtschaft KW 44) |
| Fallblatt klappt um | neue Werte, neue Woche; wiederkehrendes Motiv | Kurstafel (Wirtschaft KW 44) |
| Signalpfad läuft durch ein Motiv | Entscheidung, Weg durch ein System | Entscheidungsbaum |
| Regler oder Rechner, den Kay bedient | Abhängigkeit zwischen Größen | Aufschlag-Rechner (Wirtschaft KW 44) |
| Kamerafahrt zwischen Ebenen (Stufe 2) | Zusammenhang großer Themenblöcke | PuG KW 44, ruckelte |

## 5. Anti-Muster

| Muster | Warum es stört |
|---|---|
| Jedes Element fliegt einzeln herein | Bewegung ohne Bedeutung, Kay wartet |
| Wechselnde Folienübergänge (Würfel, Wirbel, Zoom) | Effekt statt Inhalt, wirkt wie Vorlagen-Software |
| Text, der Buchstabe für Buchstabe erscheint | kostet Lesezeit; Ausnahme ist die Eingabe in einer Live-Demo |
| Text bewegt sich, während er gelesen wird | nicht lesbar |
| Dauerschleifen im Vordergrund | ziehen Blicke von Kay weg |
| Partikel, Parallaxe oder Glanz in Stufe 1 | Deko ohne Aussage, kostet Leistung |
| Opferzahlen oder Kriegsbilder animiert | respektlos (siehe Themen-Welten in `fach-stile.md`) |

## 6. Selbstcheck

- Erklärt jede Bewegung etwas, das das Standbild nicht zeigt?
- Startet jede Bewegung mit einem Klick, und ruht die Folie danach?
- Stimmt jede Folie nach Zurückschalten, Springen und schnellem Doppelklick?
- Ist der Endzustand jeder Folie als Standbild vollständig?
- Ist reduzierte Bewegung berücksichtigt?
- Läuft das Deck flüssig, getestet in Bewegung?
- Stufe 2 nur, weil Kay sie ausdrücklich verlangt hat?
- Stehen in den Notizen die Klick-Marken genau dort, wo eine Bewegung startet?
