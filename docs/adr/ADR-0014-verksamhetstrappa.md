# ADR-0014: Verksamhetstrappa — Team → Klubb → Gård → Center

**Status:** Accepted  
**Datum:** 2026-12-02  
**Beslutsfattare:** Erik Obitz

---

## Kontext

FORC har en långsiktig vision (2036, se V/TO) som är svår att kommunicera till externa intressenter — kommunen, sponsorer, Arvsfonden, föräldrar. Ingen investerar tid, pengar eller förtroende i ett tioårigt centerbygge. Däremot kan de investera i ett nästa konkret steg.

Internt används Fas 0/1/2/3 (ADR-0013) för operationell mognadsgrad. Det måttet är tekniskt korrekt men inte kommunicerbart utåt.

## Beslut

FORC använder en fyrastegs verksamhetstrappa med vardagliga namn som fungerar både internt och externt:

| Steg | Fas | Kännetecken |
|------|-----|-------------|
| **Team** | Fas 0 | En eldsjäl driver allt. Verksamheten är beroende av Erik. |
| **Klubb** | Fas 1 | Verksamheten fungerar utan Erik. Drop-in möjligt. Ekonomi synlig. |
| **Gård** | Fas 2 | Stabil lokal, publik synlighet, extern finansiering. |
| **Center** | Fas 3 | Regional referenspunkt, partnerskap, utbildningsprogram. |

**Klubb-definitionen** (nuvarande målbild):

- Minst en myndig person utöver Erik kan öppna och hålla en aktivitet
- Tvåvuxenregeln uppfylld per default
- Schemalagda eftermiddagar med drop-in utan Erik som förutsättning
- Enkel ekonomiuppföljning tillgänglig utan att störa kassören
- Gameparty och LAN aktiva som community-yta för 13–15-åringen

## Konsekvenser

**Prisma-scope:** Prisma modellerar nuläget (Team) och gapet till nästa steg (Klubb). Tjänster och processer som tillhör Gård eller Center hör hemma i Pipeline — inte i det operationella systemet.

**Extern kommunikation:** Vi presenterar steget, inte visionen. "Vi är ett Team och vi ska bli en Klubb — detta är vad som krävs" är en investerbar berättelse.

**Pipeline-katalogen** märker tjänster med vilket trappsteg de tillhör, så det är tydligt vad som är "snart möjligt" (Klubb) vs "längre fram" (Gård/Center).

**V/TO:** 1-årsplanen formuleras som Klubb-kriterier, inte abstrakta milstolpar.

## Relation till andra ADRs

- ADR-0013: Fas 1-kriterierna = Klubb-kriterierna, samma sak med annat namn
- ADR-0002/0003: Kärntillträderna är kärnan i Team-steget och fortsätter i Klubb
