# Prisma: Processer

> Vad "Aktivitet" och "Genomförande" betyder i processkontexten.  
> En process är ett repeterbart steg-för-steg som kan köras av rätt roll med rätt verktyg — utan att fråga Erik.  
> Processer lever i `sop/`-mappen när de är dokumenterade.

---

## Processkategorier

### Kärnprocesser (direkt verksamhet)

| Process | Beskrivning | Roll som kräver | SOP-status |
|---------|------------|----------------|-----------|
| **Kärntillträff — robot** | FLL Explorer/Challenge, combat-robots | Pivot-person eller Erik | ❌ Ej skriven |
| **Kärntillträff — flyg** | Foam board-byggande och flygning | Pivot-person eller Erik | ❌ Ej skriven |
| **Drop-in** | Obokat tillträde, öppet format | Pivot-person (obligatoriskt) | ❌ Ej skriven |
| **Skolbesök** | FORC åker ut eller tar emot klass | Pivot-person (myndig) | ❌ Ej skriven |

### Stödprocesser (möjliggör kärnprocesserna)

| Process | Beskrivning | Roll som kräver | SOP-status |
|---------|------------|----------------|-----------|
| **Säkerhetsrond** | Genomförs inför varje tillfälle (ADR-0011 §5) | Säkerhetsansvarig | ⚠️ Checklista finns, ej formell SOP |
| **LiPo-hantering** | Laddning, förvaring, kassering | Certifierad (körkortsmodellen) | ❌ Ej skriven |
| **Öppning och stängning** | Lokal redo för aktivitet, lokal säkrad efteråt | Pivot-person | ❌ Ej skriven |
| **Onboarding ny medarbetare** | Från kontrakt till självständigt arbete | Verksamhetsansvarig | ❌ Ej skriven |

### Affärsprocesser (finansiering och drift)

| Process | Beskrivning | Roll som kräver | SOP-status |
|---------|------------|----------------|-----------|
| **AW-genomförande** | Cowork-event, planering till avslut | Pivot-person (cowork-värd) | ❌ Ej skriven |
| **Cowork-öppning** | Daglig förberedelse för cowork-gäster | Cowork-värd | ❌ Ej skriven |
| **Bidragsansökan** | Från finansiär-research till inskickat | Verksamhetsansvarig + ekonomiansvarig | ❌ Ej skriven |
| **Terminsplanering** | Sätta schema, format och mål för terminen | Verksamhetsansvarig | ❌ Ej skriven |
| **Terminsrapport** | Dokumentera utfall mot acceptanskriterier (ADR-0013) | Verksamhetsansvarig | ❌ Ej skriven |

---

## Nuläge: alla processer körs av Erik ur minnet

Nollprocesser är formellt dokumenterade. Det innebär att:
- Om Erik är sjuk stannar verksamheten
- Ingen annan kan onboardas på ett repeterbart sätt
- Kvaliteten varierar med Eriks dagsform och energi, inte med systemet

**Fas 1:s primära leverabel är att fylla minst 3 rader i ovan-tabellen med ✅.**

---

## Prioritetsordning för SOP-skapande

1. **Säkerhetsrond** — gäller från idag, oavsett projekt (ADR-0011)
2. **LiPo-hantering** — säkerhetskritisk, hög risk
3. **Öppning och stängning** — grundförutsättning för allt annat
4. **Kärntillträff — robot** — kärnverksamheten
5. **Kärntillträff — flyg** — kärnverksamheten
6. **Drop-in** — Fas 1-acceptanskriterium

---

## Beroenden in

- **← Roller**: En process kan inte köras utan att rätt roll är bemannad
- **← Verktyg**: En process kan inte köras utan att rätt verktyg finns och är i skick

## Beroenden ut

- **→ Tjänster**: Utan dokumenterad process kan ingen tjänst levereras repeterbart
- **→ Roller**: SOP:ar definierar vad varje roll faktiskt gör i praktiken
