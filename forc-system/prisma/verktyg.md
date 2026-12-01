# Prisma: Verktyg

> Vad "Utrustning" och "System" betyder i verktygskontexten.  
> Ett verktyg är allt som behövs för att genomföra en process — fysisk utrustning, programvara, lokaler, kommunikationskanaler.

---

## Fysiska verktyg

### FLL och robotik

| Verktyg | Vad det används till | Kräver körkort | Underhållsansvar |
|---------|---------------------|---------------|-----------------|
| FLL Explorer-kit | Grundläggande bygge för yngre | Nej | Erik |
| FLL Challenge-kit | Tävlingsförberedelse | Nej | Erik |
| Combat-robot-material | Combat robots-projekt | Ja (ADR-0004) | Erik |
| Verktyg (skruvmejslar, lödning mm) | Bygge och underhåll | Ja (lödning) | Erik |

### Flyg

| Verktyg | Vad det används till | Kräver körkort | Underhållsansvar |
|---------|---------------------|---------------|-----------------|
| Foam board + material | Flite Test-bygge | Nej | Erik |
| LiPo-batterier | Framdrivning | **Ja — säkerhetskritiskt** | Erik |
| Laddare (balancers) | LiPo-laddning | Ja | Erik |
| Brandskyddspåse (LiPo) | Säker laddning och förvaring | Obligatorisk | Erik |
| Motorer, ESC, reglage | Framdrivning | Ja | Erik |

### Lokal och infrastruktur

| Verktyg | Vad det används till | Status |
|---------|---------------------|--------|
| FORC-lokalen (Bygdegården) | All verksamhet | Aktiv, hyreavtal |
| Cowork-arbetsplatser | Cowork-gäster | Aktiva (1 plats ledig) |
| Internet | Cowork + verksamhet | Aktiv |
| Projektor/display | Presentationer, workshops | Okänt — verifiera |

---

## Digitala verktyg och system

| Verktyg | Vad det används till | Status |
|---------|---------------------|--------|
| **forc-system/** | Operativt system (detta repo) | Aktivt — underhålls av Erik |
| **docs/adr/** | Designbeslut och arkitektur | Aktivt |
| Kommunikationskanal (okänd) | Kontakt med föräldrar/deltagare | Okänt — specificera |
| Kalender/bokning | Terminsschema, cowork | Okänt — specificera |
| Bidragsplattform | Arvsfonden, MUCF, etc. | Ej aktivt ännu |

---

## Körkortsmodellen

Verktyg som kräver körkort ska dokumenteras i en körkortsmatris. Principen (ADR-0004): kompetens ska kunna visas, inte bara påstås.

| Verktygskategori | Körkortsnivå | Vem kan utfärda |
|-----------------|-------------|----------------|
| Handverktyg (skruvmejsel, borrmaskin) | Grundnivå — visad genomgång | Pivot-person eller Erik |
| LiPo-hantering | Obligatorisk genomgång + quiz | Erik (tills rutin finns) |
| Lödning | Praktisk prov | Erik |
| Combat-robot-aktivitet | Strukturerad onboarding | Erik |

---

## Saknade verktyg för Fas 1

- [ ] Dokumenterat verktygsinventarium (vad finns, skick, underhållsintervall)
- [ ] LiPo-SOP (hänger på processer-prismat)
- [ ] Bokning-/kalenderverktyg för cowork och träffar
- [ ] Kommunikationskanal formaliserad (Messenger-grupp? Mejllista? App?)

---

## Beroenden in

- **← Legalt**: Försäkringen måste täcka verktygen och aktiviteterna (combat, LiPo, flyg)

## Beroenden ut

- **→ Processer**: En process kan inte köras utan att rätt verktyg finns, är i skick och att rätt person har körkortet
