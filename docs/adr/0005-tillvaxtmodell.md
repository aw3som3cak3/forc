# ADR-0005: Tillväxtmodell och investeringsstrategi

- **Status:** Accepted
- **Datum:** 2026-11-29
- **Kategori:** 👥 Organisation & Pedagogik
- **Principer:** P5, P6, P9
- **Beror på:** ADR-0001, ADR-0004

## Kontext

FORC drivs med begränsade resurser i en liten by. Det är lätt att vilja ha allt på en gång — budget, utrustning, folk — och sen "figure it out". Det är fel modell. Risken är att man investerar i utrustning som inte används, startar aktiviteter som ingen egentligen vill ha, och lägger energi på att försvara dåliga beslut istället för att bygga vidare på det som faktiskt fungerar.

FORC behöver en tillväxtmodell som är ärlig mot verkligheten: vi är en startup, inte ett välfinansierat center med fasta anställda.

## Beslut

### 1. Startup-modellen för aktiviteter

Varje ny aktivitet börjar med ett **minimum viable first step** — det minsta möjliga som testar om aktiviteten faktiskt fungerar:

- Pappersflygplan innan foam board, foam board innan RC-plan
- Ett Lego-kit och en FLL-anmälan innan mer utrustning
- En game party-kväll innan man investerar i egna PC:ar
- En pubkväll som test innan man söker serveringstillstånd

Aktiviteten bevisar sig i praktiken. Efterfrågan och engagemang avgör om man investerar mer.

### 2. Investeringskriteriet för verktyg och maskiner

En *enabling machine* (3D-skrivare, laserskärare, pelarborr) motiveras av investeringskriteriet:

> **Vi kan namnge minst tre konkreta tillfällen när vi ville men inte kunde, för att vi saknade det.**

Inte: *"det hade nog vart bra att ha"*
Utan: *"den 14 januari ville vi göra X men kunde inte, den 8 mars ville vi göra Y men kunde inte, inför FLL-regionalen behövde vi Z men hade inte"*

Dessa dokumenteras i kompetensmatrisens "Vad vi saknar"-celler.

### 3. Vertikaler byggs i sekvens, inte parallellt

Djup inom en cell i matrisen byggs steg för steg. Nästa steg köps inte förrän det nuvarande steget är i bruk och välfungerande:

| Vertikal | Steg 1 | Steg 2 | Steg 3 |
|----------|--------|--------|--------|
| Flyg | Pappersplan | Foam board (Flite Test) | Laserurskuren plastglidare |
| Robot-mekanik | Lego Technic | REV-delar (FTC-nivå) | Egna machined parts |
| Plast | Köpt råmaterial | 3D-skrivare | 3D-skrivare + laserskärare |
| Programmering | Scratch / Lego | Python / MicroPython | Egna projekt + game jam |

### 4. Utrustning är ett ekosystem, inte enstaka inköp

En 3D-skrivare utan filament, kunskapskedja och underhållsplan är inte en tillgång — det är en skuld. Innan ett inköp besvaras:
- Vem kan använda det?
- Vem kan lära ut det?
- Vad kostar förbrukningsmaterial löpande?
- Vad gör vi när det går sönder?

### 5. Prioriteringsordning för enabling machines

Baserat på nuläge och dokumenterat behov:

1. **3D-skrivare** — högst prioritet. Används i robot-mekanik (FLL-delar, combat robot), flyg (plantillbehör) och öppet make. Lägst tröskel i ekosystemet.
2. **Laserskärare (CO₂, 40–80W)** — köps efter att 3D-skrivaren är i bruk och välanvänd. Skär kartong/bookboard, plast, plexiglas. Öppnar plastglidare-vertikalen.
3. **Varm tråd (frigolit-skärare)** — låg kostnad, hög nytta för Flite Test. Kan köpas redan nu om behov dokumenteras.
4. **Pelarborr + Dremel** — standardverktyg. Köps när mekanik-cellen expanderar bortom Lego.

## Motivering

Startup-modellen skyddar mot de tre vanligaste misstagen i verksamheter som FORC:
1. **Utrustning som damlar** — köpt på aspiration, inte behov
2. **Aktiviteter utan deltagare** — startade för att de borde funka, inte för att folk vill ha dem
3. **Komplexitet som dödar momentum** — för många saker igång samtidigt, inget blir riktigt bra

Investeringskriteriet (tre dokumenterade tillfällen) gör att kompetensmatrisen inte bara är ett diagnostikverktyg utan ett investeringsunderlag. Cellerna "Vad vi saknar" är en kö, inte en önskelista.

## Konsekvenser

**Positiva:**
- Skyddar mot dåliga investeringar och "dust collector"-utrustning.
- Skapar ett enkelt, kommunicerbart beslutskriterium för externa finansiärer: *"Vi har behov tre gånger, nu köper vi."*
- Gör matrisen levande — den populeras av verkliga hinder, inte teorier.
- Håller verksamheten rörlig: lättare att pivotera när man inte är tungt investerad i fel saker.

**Negativa / risker:**
- Risk att man väntar för länge med kritisk utrustning och tapper momentum.
- Investeringskriteriet kan missbrukas — man "glömmer" att dokumentera hinder och sen plötsligt finns det inga.

## Uppföljning

Inför varje säsong: Har vi dokumenterat hinder i matrisen? Uppfyller något kriteriet för nästa investering? Vilka vertikaler har vi faktiskt klättrat i?
