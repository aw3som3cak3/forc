---
typ: index
---

# FORC Prisma

> **[[../docs/adr/index|docs/adr/]]** är designbeslut — vad vi tror är rätt och varför.  
> **forc-system/prisma/** är systemet självt — levande operationell data.

## Tjänster

```dataview
TABLE status, ansvarig, fas AS "Fas-krav"
FROM "prisma/tjanster"
SORT fas ASC, status ASC
```

## Roller

```dataview
TABLE innehavare, status
FROM "prisma/roller"
SORT status ASC
```

## Processer

```dataview
TABLE testad-utan-erik AS "Testad utan Erik", tjänst
FROM "prisma/processer"
WHERE typ = "process"
SORT testad-utan-erik ASC
```

## Snabblänkar

| | |
|---|---|
| [[tjanster/FORC-TJ-001 Kärntillträff Robot\|TJ-001]] · [[tjanster/FORC-TJ-002 Kärntillträff Flyg\|TJ-002]] · [[tjanster/FORC-TJ-003 FLL-träning\|TJ-003]] · [[tjanster/FORC-TJ-004 Cowork\|TJ-004]] | Aktiva tjänster |
| [[tjanster/FORC-TJ-010 Drop-in\|Drop-in]] · [[tjanster/FORC-TJ-011 AW\|AW]] · [[tjanster/FORC-TJ-012 Skolbesök\|Skolbesök]] | Under utveckling |
| [[roller/R-010 Pivot-person\|Pivot-person]] · [[roller/R-011 Pivot-person Redundans\|Pivot-person B]] | VAKANTA roller |
| [[processer/index\|SOP-register]] | 0 av 7 kärnprocesser klara |

---

*Dataview-tabellerna ovan kräver [Dataview-plugin](https://github.com/blacksmithgu/obsidian-dataview). Installera via Settings → Community plugins → Browse → "Dataview".*
