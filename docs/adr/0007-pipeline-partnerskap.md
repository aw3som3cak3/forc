# ADR-0007: Pipeline-partnerskap med industrin

- **Status:** Proposed
- **Datum:** 2026-11-29
- **Kategori:** 🌍 Samverkan & Nätverk
- **Principer:** P3, P7, P9, P10
- **Beror på:** ADR-0001, ADR-0004, ADR-0006

## Kontext

Det finns ett strukturellt gap i talentpipelinen för tekniska roller som kombinerar kodning och praktiskt hands-on arbete — operatörer, automationstekniker, inbyggda system, industriell IoT. Dessa roller är svårfyllda inte för att de är ovanliga utan för att utbildningssystemet når in för sent: gymnasium, KY och universitet möter unga vid 16+ när grundidentiteten redan är formad.

FORC möter barn redan i F-klass — 6 år — innan identiteten "detta är inte för mig" har formats. I mellanstadiet har barn från icke-akademikerhemm och flickor ofta redan stängt den dörren, baserat på verkliga erfarenheter från FORC:s verksamhet. Det är inte ett faktum om förmåga — det är en berättelse barnet berättar om sig självt.

FORC:s uppgift är att skriva en annan berättelse, tidigt. *"Jag är någon som kodar OCH bygger saker."* Den identiteten kan inte skapas i ett klassrum — den formas när du programmerar en sensor som styr en fläkt i ett hus du faktiskt sitter i.

## Beslut

### 1. FORC positionerar sig som pre-gymnasium pipeline-lager

FORC är inte ett komplement till skolan i pedagogisk mening — vi konkurrerar inte med läroplanen. Vi är det lager som school-to-work-pipelinen saknar: en plats där barn 10–15 år formar en teknisk grundidentitet som sedan kanaliseras mot gymnasium, KY och universitet med ett försprång.

### 2. Industrin är partners, inte sponsorer

Partner-relationen struktureras kring ett dokumenterat sourcing-gap, inte kring CSR-budgetar. Partnern investerar för att det är en affärsmässig investering i tidig talentaccess — inte välgörenhet. CSR-finansiering kan försvinna när budgeten krymper; rekryteringspipeline är svårare att plocka bort.

**FORC erbjuder:**
- Access till talangen 3–6 år innan partnern annars hade mött dem
- En kohort som formas med rätt grundidentitet och yrkesorientering
- Autentiskt engagemang — inte skolvecka-turism utan verkliga projekt

**Partnern bidrar med:**
- Startbudget eller utrustningskit för spåret
- Tekniker-/expertbesök ett par gånger per termin
- Studiebesök till verklig anläggning eller kontrollrum
- Längre fram: sommarjobb och praktikplatser

### 3. Partnerspår kräver ett verkligt projekt

Varje partnerspår måste ha ett verkligt projekt — inte en simulering, inte en modell i ett vakuum. Rätt form: ett problem i den verkliga miljön som barnen faktiskt lever i.

> *Exempel: bygdegårdens energisystem som case för ett smart-building-spår.*

Det verkliga projektet är avgörande för P8 (spektakel inifrån) och för partnerns interna berättelse: *"Vi sponsrade ett projekt som faktiskt optimerade energiförbrukningen i en kommunal fastighet."*

### 4. Framing är alltid projektet, aldrig yrket

Spåret marknadsförs aldrig som yrkesförberedelse till deltagarna. Det är alltid ett projekt:
- "Bygg ett hus som tänker" — inte "lär dig fastighetsskötsel"
- "Styr din omgivning med kod" — inte "bli automationstekniker"

Partnern syns som expert och möjliggörare — inte som rekryterare. Det är ett avgörande designbeslut.

### 5. Målbranscher med strukturella sourcing-gap

Prioriterade branscher för pilotpartnerskap (dokumenterat sourcing-gap, Jämtland-relevans, passar FORC:s tillverkningslager):

| Bransch | Typisk roll | Varför det passar FORC |
|---------|-------------|----------------------|
| Byggnadsautomation / fastighet | Automationsoperatör, drifttekniker | Sensorer, PID-styrning, MicroPython — direkt i elektronik + programmering-cellen |
| Energi / förnybart | SCADA-operatör, elkraftstekniker | Jämtland har vind och vattenkraft. Telemetri och dashboard. |
| Lantbruk / precisionsjordbruk | Precisionstekniker | IoT för djur och mark. Lokalt relevant. |
| Skogsbruk / skogsteknik | Maskinoperatör med sensorkompetens | Jämtlands tyngsta industri. |
| Industriell automation | Robotoperatör, PLC-tekniker | Direkt förlängning av combat robots-spåret |

### 6. Pilotfall: smart-building-spår

Första partnerspåret att driva som pilot:

**Aktivitetssekvens (startup-modell, P9):**
1. BIOGLOW-terrarium: temperatur, luftfuktighet, fläktar, ljus — Pico/ESP32 + MicroPython
2. Modell-smarthus: PID-styrning, lödning, telemetri, dashboard
3. Verkligt case: bygdegårdens energiförbrukning

**Partnerkandidat:** Bravida (bekräfta kontakt och beslutsnivå) eller likvärdig aktör inom fastighetsautomation i Jämtland.

## Motivering

Pipeline-modellen är starkare än sponsormodellen för tre skäl:
1. Den är hållbar — den bygger på partners egenintresse, inte välvilja
2. Den differentierar FORC — vi erbjuder något skolan inte kan erbjuda
3. Den kopplar direkt till anställningsfilosofin (ADR-0006): de unga som formas här är de som kan anställas, hänvisas till sommarjobb, och i slutändan lyfts till avlönade roller i FORC självt

## Konsekvenser

**Positiva:**
- Hållbar finansieringsström från partners med egenintresse
- Verkliga projekt stärker P8 och P3 (världsklass i Kaxås)
- Löser åk 7-retentionsproblemet med ett meningsfullt spår
- Stärker FORC:s argument mot kommuner, region och nationella bidragsgivare

**Negativa / risker:**
- Partnern måste vara rätt kontakt på rätt beslutsnivå — inte en välvillig individ utan mandat
- Spåret måste designas så att det inte känns som yrkesutbildning
- Risk att FORC blir för beroende av en enskild partner
- Kräver en FORC-ledare med förmåga att driva externpartnerskapet

## Uppföljning

Pilot-kriterier: Har vi identifierat rätt kontakt hos pilotpartnern? Har vi kört terrarium-projektet med egna medel som bevis? Kan vi visa ett verkligt projekt (bygdegården) när vi pitchar?
