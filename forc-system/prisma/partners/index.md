---
typ: index
---

# Partnerregister

```dataview
TABLE kategori, avtal, status
FROM "prisma/partners"
WHERE typ = "partner"
SORT status ASC
```
