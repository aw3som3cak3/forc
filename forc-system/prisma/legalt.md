# Prisma: Legalt

> Vad "Person", "Avtal" och "Ansvar" betyder i den juridiska kontexten.  
> Referens-ADR:er: ADR-0010, ADR-0011, ADR-0012.

---

## Entiteter i denna prisma

| Entitet | Definition här |
|---------|--------------|
| **Arbetsgivare** | Kaxås Bygdegårdsförening — den enda juridiska part som kan anställa |
| **Anställd** | Person med signerat anställningsavtal via föreningen |
| **Volontär** | Person som bidrar utan avtal — kan inte kravställas, bär inget ansvar |
| **Verksamhetsansvarig** | Namngiven roll i föreningens organisation; ansvarar inför styrelsen |
| **Säkerhetsansvarig** | Namngiven roll med specifika skyldigheter (ADR-0011) |
| **In-kind-resurs** | Eriks tid — legitim medfinansiering i projektansökningar, ej lön |
| **Projektbidrag** | Externt medel med villkor; bundet till projektets syfte och budget |
| **Föreningsmöte** | Den formella beslutsinstansen för strategiska beslut |

---

## Nuläge

| Krav | Status | Notering |
|------|--------|---------|
| Registrerad arbetsgivare | ✅ Uppfyllt | Bygdegårdsföreningen |
| Belastningsregister — Erik | ✅ Uppfyllt | |
| Belastningsregister — övriga vuxna | ⚠️ Delvis | Krav finns, rutin behöver formaliseras |
| Namngiven säkerhetsansvarig | ✅ Uppfyllt | Erik Obitz (interim) |
| Försäkring verifierad | ⚠️ Ej verifierat | Ska verifieras en gång/år (ADR-0011 §8) |
| Jävshanteringsrutin dokumenterad | ✅ Beslutad | ADR-0010 §7 |
| Föreningsmötsbeslut om FORC som kärnuppdrag | ❌ Ej taget | Uppföljningspunkt ADR-0010 |
| Beslutsordning för operativa roller | ❌ Ej skapad | Leverabel Fas 1 |

---

## Vad denna prisma möjliggör

```
Legalt OK → kan anställa → Roller kan fyllas med betalda medarbetare
Legalt OK → försäkring täcker → Processer kan köras med minderåriga
Legalt OK → föreningsmötesbeslut → Strategiska beslut är legitima
```

---

## Beroenden ut

- **→ Roller**: Innan en roll kan bemannas med anställd måste anställningsformerna vara klara
- **→ Processer**: Tvåvuxenregeln (juridiskt/etiskt krav) styr vilka processer som kan köras
- **→ Partners**: Partneravtal kräver legal entitet som kan underteckna

---

## Öppna legala frågor

1. Är FORC-verksamheten explicit nämnd i föreningens stadgar eller bara i styrelsens inriktningsbeslut?
2. Vad täcker försäkringen exakt — combat-robotar, inomhusflyg, LiPo?
3. Hur hanteras GDPR för deltagarlistor (barns personuppgifter)?
4. Hur formuleras Eriks in-kind-tid i Arvsfonden-ansökan?
