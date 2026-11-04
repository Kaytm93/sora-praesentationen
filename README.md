# SORA-Präsentationen v1.0.0

Regel- und Informationsschicht für Kays Schulpräsentationen am AEG (Q12): Wochenberichte, Referate und Seminarvorträge in jedem Fach. Das Plugin hält fest, was eine gute Präsentation ausmacht und warum. Wie sie gebaut wird, entscheidet das Modell.

## Skills

| Skill | Wann er lädt | Inhalt |
|---|---|---|
| **sora-pptx-design** | jede Präsentation, jedes Referat, jeder Wochenbericht | Ziel und Publikum, MUSS-Regeln mit Begründung, Geschmack (SOLL), Anti-Muster, Formate, Demo-Erfahrungen, Freiheitsklausel, Selbstcheck. Referenzen: Stil nach Fach, Präsentations-Tells, Formate, Demo-Erfahrungen |
| **sora-animationen** | nur bei „mit Animationen“ (oder animiert, Motion, immersiv, 3D, Kamerafahrt) | Stufen der Bewegung, Klicksteuerung, Leistung, Barrierefreiheit, bewährte Bewegungsmuster |
| **cowork-visuals** | Bilder, Fotos, Diagramme | Quellen und Lizenzen, Auswahl, Kennzeichnung, Einbinden, Diagramme |

## Abhängigkeiten

- **website-design-ultra** (Kays Plugin): `anti-slop` (prose-tells, locale-de, design-tells), `content-design`, der Copy-Linter und bei Bedarf `motion-system` und `immersive-3d`.
- **pptx-Skill:** nur für den pptx-Fallback.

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
