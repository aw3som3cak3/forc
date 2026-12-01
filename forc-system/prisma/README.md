# Prisma — FORC Verksamhetssystem

> **docs/adr/** är designdokument — de beskriver vad vi tror är rätt och varför. Eriks roll som ansvarig är att använda dem för att utforma, uppdatera och optimera systemet.
>
> **forc-system/prisma/** är systemet självt — levande operationell data om vad som faktiskt finns.

Prismorna är sju vyer av samma verksamhet. Var och en innehåller faktisk data — inte beskrivningar av hur det borde vara.

---

## De sju prismorna

| Prisma | Innehåller | Fil |
|--------|-----------|-----|
| **Tjänster** | Tjänstekatalog — vad vi levererar, till vem, på vilka villkor | [tjanster.md](tjanster.md) |
| **Processer** | SOP-index — faktiska processer för hur tjänster levereras | [processer.md](processer.md) |
| **Roller** | Rollregister — ansvarsområden och vem som innehar dem | [roller.md](roller.md) |
| **Verktyg** | Inventarium — verktyg och material som används i processerna | [verktyg.md](verktyg.md) |
| **Personer** | Personregister — namn, kontaktuppgifter, engagemang | [personer.md](personer.md) |
| **Legalt** | Juridisk status — avtal, krav, registreringar | [legalt.md](legalt.md) |
| **Partners** | Partnerregister — externa parter, kontakter, avtalsstatus | [partners.md](partners.md) |

---

## Beroendena är inneboende

```
Tjänster levereras via → Processer
Processer körs av → Roller
Roller innehas av → Personer
Processer använder → Verktyg
Roller och avtal kräver → Legalt
Tjänster möjliggörs av → Partners
```

Om något saknas i en prisma påverkar det allt som beror på den. Det är inte ett påstående — det är hur det faktiskt fungerar.
