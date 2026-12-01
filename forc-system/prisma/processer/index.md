---
typ: index
---

# SOP-register

```dataview
TABLE tjänst, testad-utan-erik AS "Testad utan Erik"
FROM "prisma/processer"
WHERE typ = "process"
SORT testad-utan-erik ASC
```

## Status

0 av 7 kärnprocesser är dokumenterade och testade utan Eriks närvaro.  
Det är Fas 1:s primära leverabel.

## Prioritetsordning

| Prioritet | Process-ID | Namn | SOP-fil |
|-----------|-----------|------|---------|
| 1 | FORC-P-001 | Säkerhetsrond | _(saknas)_ |
| 2 | FORC-P-002 | LiPo-hantering | _(saknas)_ |
| 3 | FORC-P-003 | Öppning och stängning | _(saknas)_ |
| 4 | FORC-P-004 | Kärntillträff Robot | _(saknas)_ |
| 5 | FORC-P-005 | Kärntillträff Flyg | _(saknas)_ |
| 6 | FORC-P-006 | FLL-träning | _(saknas)_ |
| 7 | FORC-P-007 | Cowork-öppning | _(saknas)_ |

Nya SOP:ar skapas i `../sop/` och länkas hit.  
Se mall i [[../../sop/README|sop/README]].
