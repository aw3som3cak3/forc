# ADR-0004: Pedagogisk modell — kompetensmatris

- **Status:** Accepted
- **Datum:** 2026-11-29
- **Kategori:** 👥 Organisation & Pedagogik
- **Principer:** P2, P5, P7, P10
- **Beror på:** ADR-0001, ADR-0002

## Kontext

FORC behöver ett ramverk för att förstå och kommunicera vad deltagare faktiskt lär sig — och vad ledare behöver kunna se. Utan ett sådant ramverk är det lätt att starta aktiviteter utan att vara medveten om vilka underliggande förmågor de kräver, eller att missa möjligheter att stärka förmågor man redan har tillgång till.

Många deltagare och ledare börjar i toppen — med projekten — och det är helt ok. Men en ledare som inte ser de underliggande lagren missar diagnostik, missar broar mellan spår, och missar möjligheter att använda samma material på fler sätt.

## Beslut

1. FORC använder en **trelagers kompetensmatris** som analytiskt och pedagogiskt verktyg — inte som progressionskrav, utan som diagnostikram.

2. Matrisen har **två kolumner** (Robotik och Flyg) och **tre lager**:
   - **Grundlagret** (delat): svenska, engelska, matematik
   - **Tillverkningslagret** (delad pool): papp, plast, mekanik, textil, elektronik, programmering
   - **Projektlagret** (kolumnspecifikt): aktiviteter och tävlingsformat per spår

3. Tillverkningslagret är en **gemensam pool** — inte silat per kolumn. Samma servo sitter i robotens styrning och planetets roder. Samma elektronik driver combat robot och FPV-kamera. Kunskapen flödar fritt mellan kolumnerna.

4. I varje cell i matrisen ställer ledaren fyra reflektionsfrågor:
   - Vad gör vi redan för att stärka denna förmåga?
   - Vilka förmågor saknar vi här?
   - Vad mer kan vi göra med det vi redan har?
   - Startar vi projekt utan de underliggande förmågorna — och är vi medvetna om det?

5. Matrisen lever i ett eget dokument (`docs/modell/kompetensmatris.md`) som populeras och itereras löpande, separat från detta ADR.

6. **Reverserad progressionsdesign:** Varje vertikal designas uppifrån och ned. Startpunkten är vad de erfarna deltagarna gör — sedan förenklas det tills det är möjligt i F-klass. Aktiviteten ska förbli igenkännbar: en yngre deltagare ska kunna se vad de äldre gör och förstå att de gör *samma sak*, fast svårare. En F-klassare som bygger en enkel robot med en sensor och kör den på en bana gör robotik. En F-klassare som "gör ett scenario" med ett tema gör inte robotik — det är ett annat format.

   FLL Explorer är motexemplet: de erbjuder inte en förenklad robotbana utan ett tematiskt scenario med minst en sensor och en motor. Från ett barns perspektiv är det inte en enklare version av det de äldre gör — det är något annat. FORC:s regel: designa varje vertikal med en tydlig minimiversion som F-klassare kan möta och som direkt pekar mot vad de kan bli.

7. **Inkludering som universell design:** Alla barn behandlas lika oavsett kön, etnicitet eller bakgrund. Det är inte en särskild anpassning — det är en designprincip. En verksamhet som fungerar för flickor, barn från icke-akademikerfamiljer och barn med begränsad förkunskap fungerar bättre för alla. Progressionssteg som börjar i F-klass är inkludering i handling: när alla vertikaler har en F-klassningång behöver ingen börja på en nivå där de redan är efter.

## Motivering

Programmering hör till tillverkningslagret — inte grundlagret — för att det är ett tillverkningsverktyg: du tillverkar beteende med kod på samma sätt som du tillverkar struktur med papp. Men programmering *kräver* grundlagret (matte, läsning) och kan inte fungera utan det. Hierarkin är inte godtycklig.

Textil är med i tillverkningslagret som det enda mjuka materialet. Det öppnar en inträdesport för barn som inte känner sig hemma med lödkolv och skalpell, introducerar andra verktyg och processer, och möjliggör kostymer och karnevalsestetik för tävlingar — spektakel inifrån (P8) på teamnivå.

Matrisen är också en *kommunikationsartefakt* mot finansiärer, skolan och föräldrar: den visar att FORC stärker svenska, engelska och matematik — inte trots att vi bygger robotar och flyger plan, utan *genom* att vi gör det.

Matrisen har också en osynlig dimension som inte syns i cellerna: **tekniskt självförtroende**. En cell som "är grön" hos ett barn som inte trodde de kunde detta är värd mer än samma cell hos ett barn som alltid sett sig som teknisk. Ledaren ser båda.

## Konsekvenser

**Positiva:**
- Ledare får ett konkret verktyg för att diagnostisera var ett lag eller en individ behöver stöd.
- Nya aktiviteter utvärderas mot matrisen: vilka lager kräver de, har vi dem?
- Synliggör transferkunskap mellan kolumnerna — robotkunskap blir flygkunskap och vice versa.
- Stärker FORC:s argument mot skola och finansiärer.

**Negativa / risker:**
- Risk att matrisen upplevs som ett bedömningssystem av deltagare — den är ett ledarverktyg, inte ett betyg.
- Kräver att ledare faktiskt använder och underhåller dokumentet, annars förfaller den.

## Uppföljning

Matrisen utvärderas när vi planerar en ny säsong: Har vi populerat cellerna? Har den hjälpt oss fatta ett bättre beslut om en aktivitet eller ett materials plats i verksamheten?
