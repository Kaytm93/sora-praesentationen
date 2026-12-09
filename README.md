# SORA-Präsentationen v1.3.0

Regel- und Informationsschicht für Kays Schulpräsentationen am AEG (Q12): Wochenberichte, Referate und Seminarvorträge in jedem Fach. Das Plugin hält fest, was eine gute Präsentation ausmacht und warum. Wie sie gebaut wird, entscheidet das Modell.

## Installation

```
/plugin install sora-praesentationen --marketplace Kaytm93/sora-praesentationen
```

## Skills

| Skill | Wann er lädt | Inhalt |
|---|---|---|
| **sora-pptx-design** | jede Präsentation, jedes Referat, jeder Wochenbericht | Ziel und Publikum, MUSS-Regeln mit Begründung, Geschmack (SOLL), Anti-Muster, Formate, Demo-Erfahrungen, Freiheitsklausel, Selbstcheck. Referenzen: Stil nach Fach, Präsentations-Tells, Formate, Demo-Erfahrungen. Beispiel: gehaltener PuG-Wochenbericht mit Stichpunkt-Skript |
| **sora-animationen** | nur bei „mit Animationen“ (oder animiert, Motion, immersiv, 3D, Kamerafahrt) | Stufen der Bewegung, Klicksteuerung, Leistung, Barrierefreiheit, bewährte Bewegungsmuster |
| **cowork-visuals** | Bilder, Fotos, Diagramme | Quellen und Lizenzen, Auswahl, Kennzeichnung, Einbinden, Diagramme |

## Abhängigkeiten

- **website-design-ultra** (Kays Plugin): `anti-slop` (prose-tells, locale-de, design-tells), `content-design`, der Copy-Linter und bei Bedarf `motion-system` und `immersive-3d`.
- **pptx-Skill:** nur für den pptx-Fallback.

## Neu in 1.3.0

- Neue MUSS-Regel 13: Auf der Quellenfolie jedes Decks steht ein KI-Hinweis mit festem Wortlaut: „Erstellt mit Hilfe von Claude für Recherche, Folienaufbau und Notizen. Alle Angaben wurden anhand der verlinkten Quellen geprüft.“
- Damit der zweite Satz stimmt, wird vor der Übergabe jede Angabe mit ihrer Quelle abgeglichen (Ablauf Schritt 5, Selbstcheck).

## Neu in 1.2.0

- Neue MUSS-Regel 11: nur deutschsprachige Quellen, auch bei Auslandsthemen.
- Neue MUSS-Regel 12: Schätzfragen und andere Fragen an die Klasse stehen zuerst nur in Notizen und Skript. Auf die Folie kommen sie erst, wenn Kay sie freigibt. Die Diskussionsfrage am Schluss bleibt auf ihrer Folie.

## Neu in 1.1.0

Rückmeldung nach dem PuG-Wochenbericht vom 2. Dezember 2026:

- Titel sind kurz: ein Thema oder eine echte Frage. Aussagesätze, Zählformeln und Ergebnisse im Titel stehen jetzt bei den Präsentations-Tells.
- Quellen sind einfacher: eine Quellenzeile pro Folie mit Medium und Datum, auf der Quellenfolie direkte Links nach Thema, Fotos nur als Link ohne Lizenz und Plattform.
- Keine Bildzeile mehr auf Fotos. Ein Hinweis auf Symbolbilder steht in den Notizen, wo es zählt.
- Notizen sind Stichpunkte. Auf Wunsch gibt es ein Stichpunkt-Skript mit Zeitplan, „Falls Zeit“ und „Achtung beim Formulieren“.
- Neue MUSS-Regel 10: Die Sprechzeit wird vor der Übergabe nachgezählt. Beim PuG-Wochenbericht zählt die Diskussion nicht mit.
- Die Diskussionsfrage ist kurz und hat zwei bis drei Wege. Diagramm-Aussagen nennen einen klaren Bezug. Jede Zahl steht nur einmal im Deck.
- Stand-Check am Vorabend. Folien werden nur auf ausdrücklichen Wunsch geändert, Kays eigene Änderungen im Editor bleiben erhalten.
- Beispiel: der Wochenbericht vom 2. Dezember 2026 mit Vorschaubildern, Folien und Skript unter `skills/sora-pptx-design/examples/`.

## Neu in 1.0.0

- Umbau von Code-Vorlagen zu Regeln mit Begründung. Code-Schnipsel, Koordinaten, Schriftgrößen-Tabellen und das Blob-Motiv sind gestrichen.
- Web-Deck als Standardformat, Claude Slides und pptx als Optionen mit ihren Grenzen.
- Animation als eigener Skill, der nur auf ausdrücklichen Wunsch lädt.
- Anti-Slop für Text und Design angedockt, dazu eine eigene Liste präsentationstypischer Muster.
- Stil-Startpunkte für alle Oberstufenfächer und fachübergreifende Themen.
- Erfahrungen aus vier Demo-Decks (Oktober 2026).
- Klassenstufe Q12.
- Abstimmungen (Mentimeter) sind vorerst nicht enthalten.
- `fix_umlauts.py` und `inject_clicks.py` bleiben als optionale Werkzeuge für den pptx-Fallback.

Autor: Kay
