# Prisma: Roller

> Vad "Person" och "Ansvar" betyder i rollkontexten.  
> En roll är ett ansvarsområde — inte en titel, inte en person. En person kan ha flera roller. En roll kan vara vakant.

---

## Roller i systemet

### Strategiska roller

| Roll | Ansvar | Kräver | Nuläge |
|------|--------|--------|--------|
| **Verksamhetsansvarig** | Håller vision, äger strategi, ansvarar inför styrelsen | Föreningsmötets förtroende | Erik Obitz |
| **Ekonomiansvarig** | Följer budgeten, söker bidrag, rapporterar | Signeringsrätt + ekonomiförståelse | Erik + kassör (delat) |
| **Säkerhetsansvarig** | Äger risklogg, genomför säkerhetsrond, kontaktperson incident | Namngiven av styrelsen (ADR-0011) | Erik Obitz (interim) |

### Operativa roller

| Roll | Ansvar | Kräver | Nuläge |
|------|--------|--------|--------|
| **Pivot-person** | Leder träffar självständigt, skapar SOP:ar, kör cowork-drift | Myndig (18+), anställd | **VAKANT** — kritisk blockering |
| **Junior ledare** | Stöder träffar, kör moment med handledning | Kört aktiviteten, körkortsmodellen uppfylld | 1–2 informella volontärer |
| **Cowork-värd** | Sköter lokalen, kör AWs, hanterar gäster | Pivot-person uppfylld (kombinationsroll) | **VAKANT** |

### Deltagande roller (ej anställda)

| Roll | Vad de bidrar med | Vad de inte kan | Nuläge |
|------|-----------------|----------------|--------|
| **Förälder-deltagare** | Närvaro, protokoll, gåvor | Kravställas, följa SOP:ar, garantera närvaro | Aktiva |
| **Cowork-gäst** | Hyreinkomst, ambient närvaro | Inget verksamhetsansvar | Aktiva (1 plats kvar) |
| **Barn-deltagare** | Kärnan i verksamheten | Ansvar för något | Aktiva |

---

## Rollkarta — nuläge

```
Erik
  ├─ Verksamhetsansvarig
  ├─ Ekonomiansvarig (delat)
  ├─ Säkerhetsansvarig
  ├─ Pivot-person (de facto, ej formellt)
  ├─ Junior ledare (de facto)
  └─ Cowork-värd (ad hoc)
```

Alla operativa roller är Erik. Det är nyckelpersonsberoendet i rollkartans form.

---

## Rollkarta — Fas 1 (mål)

```
Erik
  ├─ Verksamhetsansvarig
  ├─ Ekonomiansvarig (delat)
  └─ Säkerhetsansvarig

Pivot-person A (anställd)
  ├─ Pivot-person
  └─ Cowork-värd (kombinationsroll)

Pivot-person B (anställd)
  └─ Pivot-person (redundans)

Volontärer
  └─ Junior ledare (1–2 st)
```

---

## Beroenden in

- **← Legalt**: En roll kan inte bemannas med anställd utan fungerande anställningsstruktur
- **← Personer**: En roll är vakant tills en lämplig person identifieras och onboardas

## Beroenden ut

- **→ Processer**: Varje process kräver att en specifik roll finns och är bemannad
- **→ Tjänster**: Tjänster som kräver pivot-person kan inte levereras förrän rollen är fylld
