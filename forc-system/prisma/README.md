# Prisma — FORC Verksamhetssystem

> Prisma är ett sätt att titta på samma organisation genom olika linser. Varje prisma har sina egna entiteter, sitt eget språk och sin egen inre logik. Beroendena mellan prismorna är explicita — inte underförstådda.
>
> Konceptet liknar Bounded Contexts i Domain-Driven Design: en entitet som "Person" betyder olika saker i olika prismor. I **Roller** är en person en rollinnehavare. I **Legalt** är en person en avtalspart. I **Processer** är en person en processexekutor. Modellerna är avsiktligt separata.

---

## De sju prismorna

| Prisma | Frågan den besvarar | Fil |
|--------|-------------------|-----|
| **Roller** | Vilka ansvarsområden finns, och vem äger dem? | [roller.md](roller.md) |
| **Processer** | Hur gör vi saker — steg för steg, repeterbart? | [processer.md](processer.md) |
| **Tjänster** | Vad levererar vi till vem, och vad är löftet? | [tjanster.md](tjanster.md) |
| **Verktyg** | Vilka verktyg, system och utrustning används? | [verktyg.md](verktyg.md) |
| **Personer** | Vilka faktiska individer finns i verksamheten? | [personer.md](personer.md) |
| **Legalt** | Vilka juridiska strukturer, krav och avtal gäller? | [legalt.md](legalt.md) |
| **Partners** | Vilka externa parter har vi beroenden till? | [partners.md](partners.md) |

---

## Kontextkarta — beroenden

```
Legalt ──────────────────────────────────────────┐
  └─► Roller (en roll kräver legal grund)          │
        └─► Processer (en roll exekverar process)  │
              └─► Tjänster (process levererar tjänst)
                    └─► Partners (tjänst möjliggör partnerskap)

Verktyg ──────────────────────────────────────────┤
  └─► Processer (process kräver verktyg)           │
                                                   │
Personer ─────────────────────────────────────────┘
  └─► Roller (person fyller roll)
```

**Läs beroendet så:** om en prisma längre upp i kedjan saknar något, blockeras allt nedanför.

Exempel: om **Legalt** inte är på plats (anställning ej möjlig) kan **Roller** inte fyllas med betalda medarbetare — och då kan **Processer** inte köras av dem — och **Tjänster** som kräver annan personal än Erik kan inte levereras.

Detta är den strukturella logiken bakom ADR-0013 (flywheelet och kritisk förmåga): den blockerade kedjan är inte finansiell, den är strukturell.

---

## Prismans mognadsgrad

| Prisma | Mognadsgrad | Kommentar |
|--------|-----------|-----------|
| Legalt | ★★★★☆ | Väl definierat i ADR:er (0010, 0011, 0012) |
| Roller | ★★★☆☆ | Accountability chart finns, men vakanta roller |
| Partners | ★★☆☆☆ | Bygdegård och FLL definierade, resten aspirationellt |
| Tjänster | ★★☆☆☆ | Implicit i personas, ej explicit modellerat |
| Verktyg | ★★☆☆☆ | Inventering saknas |
| Processer | ★☆☆☆☆ | SOP:arna existerar inte än — det är Fas 1:s leverabel |
| Personer | ★☆☆☆☆ | Erik + lösa kontakter — ej strukturerat |

Den svagaste länken i kedjan är **Processer**. Det är inte en slump — det är precis vad ADR-0013 identifierar som det kritiska steget.
