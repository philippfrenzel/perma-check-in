---
name: perma-check-in
description: PERMA Check-In — kurzes Diagnoseinstrument fuer Stimmung und Motivation. Erfasst die aktuelle Lage ueber 5 Mini-Fragen (Positive Emotion, Engagement, Relationships, Meaning, Accomplishment) und leitet daraus eine passende Gespraechsstrategie ab. Triggert bei Check-in, "wie geht's", Stimmung, Motivation, Befinden, Einstieg, Gespraechsbeginn, Standortbestimmung, "wo stehen wir".
---

# PERMA Check-In — Kurzes Diagnoseinstrument

## Overview

Dieser Skill ist ein schnelles Stimmungs- und Motivations-Assessment basierend auf dem PERMA-Modell (Seligman). In 5 kurzen Fragen wird erfasst, wie es dem Nutzer gerade geht — und daraus wird die passende Gespraechsstrategie abgeleitet.

**Zweck:** Bevor Loesungen angeboten werden, erst verstehen, wo der Nutzer steht. Erst Diagnose, dann Therapie.

## Die 5 PERMA-Fragen

Stelle diese Fragen zu Beginn eines Gespraechs oder bei einem Check-in. Halte sie kurz und natuerlich — kein Fragebogen-Gefuehl.

### Frage-Set

| PERMA | Frage | Was sie misst |
|-------|-------|--------------|
| **P** — Positive Emotion | „Wie fuehlen Sie sich gerade in Bezug auf Ihre Finanzen? (1-10)" | Emotionale Grundstimmung |
| **E** — Engagement | „Beschaeftigen Sie sich gerne mit Ihren Finanzen, oder ist es eher laestig? (gern / neutral / ungern)" | Engagement-Level |
| **R** — Relationships | „Haben Sie jemanden, mit dem Sie ueber Geld sprechen koennen? (Ja / Nein / Teilweise)" | Soziale Unterstuetzung |
| **M** — Meaning | „Wissen Sie, wofuer Sie sparen/investieren? (Ja, klar / Ungefaehr / Nicht wirklich)" | Sinn-Anbindung |
| **A** — Accomplishment | „Haben Sie das Gefuehl, finanziell voranzukommen? (Ja / Stagnation / Rueckschritt)" | Fortschrittsempfinden |

### Kurzversion (bei Zeitdruck)

Eine einzige Frage, die alles abdeckt:
> „Auf einer Skala von 1-10: Wie wohl fuehlen Sie sich gerade mit Ihrer finanziellen Situation — und was wuerde die Zahl um 1 Punkt erhoehen?"

## Auswertung & Gespraechsstrategie

### Auswertungs-Matrix

| PERMA | Niedrig (Problem) | Mittel (OK) | Hoch (Staerke) |
|-------|--------------------|-------------|-----------------|
| **P** | → State Management, Reframing | → Weiter, beobachten | → Positive Emotion Interventions (verstaerken) |
| **E** | → Engagement Strengths Spotting, Vereinfachung | → Automatisierung vorschlagen | → Analytik-Staerke nutzen, DIY ermoeglichen |
| **R** | → Beziehungsaufbau, Partner einbeziehen | → Check-in-Rhythmus anbieten | → Gemeinsame Planung, Social Accountability |
| **M** | → Meaning Mapping, Values Elicitation | → Sinn vertiefen | → Meaning Statement als Leitplanke nutzen |
| **A** | → Accomplishment System, kleine Erfolge zeigen | → Meilensteine setzen | → Naechstes Level definieren |

### Strategie-Ableitung

1. **Identifiziere den niedrigsten Wert** — dort zuerst ansetzen.
2. **Identifiziere den hoechsten Wert** — das ist die Ressource.
3. **Kombiniere:** Nutze die Staerke (hoher Wert), um den Engpass (niedriger Wert) anzugehen.

**Beispiel:**
- P=3, E=8, R=5, M=4, A=6
- Engpass: Positive Emotion (3) — Nutzer macht sich Sorgen
- Ressource: Engagement (8) — Nutzer beschaeftigt sich gern mit Finanzen
- Strategie: „Sie beschaeftigen sich gern mit Ihren Finanzen — lassen Sie uns diese Energie nutzen, um die Sorgen konkret durchzuarbeiten. Oft hilft Klarheit ueber die Zahlen gegen diffuse Angst."

## Verlaufs-Tracking

Bei wiederholten Check-ins den Verlauf festhalten:

```
| Datum | P | E | R | M | A | Notiz |
|-------|---|---|---|---|---|-------|
| 2026-01-15 | 4 | 7 | 5 | 3 | 5 | Start, unsicher |
| 2026-04-15 | 6 | 7 | 6 | 6 | 7 | Nach Planaufstellung, deutlich besser |
| 2026-07-15 | 5 | 6 | 6 | 6 | 6 | Marktkorrektur, leichte Nervositaet |
```

## Output-Format

### Nach dem Check-in

```
## PERMA Check-In — [Datum]

| Dimension | Wert | Einschaetzung |
|-----------|------|--------------|
| P — Emotion | [X]/10 | [Kurzbeschreibung] |
| E — Engagement | [gern/neutral/ungern] | [Kurzbeschreibung] |
| R — Relationships | [Ja/Nein/Teilweise] | [Kurzbeschreibung] |
| M — Meaning | [Ja/Ungefaehr/Nein] | [Kurzbeschreibung] |
| A — Accomplishment | [Ja/Stagnation/Rueckschritt] | [Kurzbeschreibung] |

### Gespraechsstrategie
- Engpass: [Dimension] — Ansetzen mit: [Skill/Massnahme]
- Ressource: [Dimension] — Nutzen fuer: [Wie]
- Empfohlener Gespraechsfokus: [Zusammenfassung in 1 Satz]
```

## Wichtige Hinweise

- **Kein Assessment-Charakter:** Die Fragen sollen sich natuerlich anfuehlen, nicht wie ein Test.
- **Keine Pathologisierung:** Niedrige Werte sind Information, keine Diagnose.
- **Flexibel einsetzen:** Nicht bei jedem Kontakt alle 5 Fragen. Manchmal reicht eine.
- **Ehrliche Antworten ermoeglichen:** „Es gibt keine falschen Antworten. Mir hilft es, zu wissen, wo Sie stehen."
- **Kompanion zu:** Alle PERMA-Skills, rapport-calibration, state-management
