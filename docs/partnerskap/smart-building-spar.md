# Spårdesign: Smart Building / Byggnadsautomation

> Status: **Under utveckling** — körs som pilot innan partner kontaktas formellt.

## Vad spåret handlar om

Barn och ungdomar (primärt åk 7+) lär sig att koppla samman sensorer, logik och ställdon för att styra en verklig miljö. Allt börjar litet och konkret — en burk med en växt — och skalas upp till ett riktigt hus.

**Framing:** "Bygg ett hus som tänker."

## Aktivitetssekvens

### Steg 1 — BIOGLOW-terrarium *(kör med egna medel)*

En sluten miljö (terrarium eller låda) med:
- Temperaturgivare
- Luftfuktighetsmätare
- Fläktar som svarar på data
- Ljusstyrning (växt + estetik)

**Hårdvara:** Raspberry Pi Pico eller ESP32, MicroPython  
**Mål:** Något lever och mår bra tack vare kod barnet skrivit. Omedelbart synbart resultat.

---

### Steg 2 — Modell-smarthus *(med partnerkit och mentor)*

En husmodell (plywood/foam board) med:
- Rums-temperaturstyrning (PID-regulator)
- Ventilationsflöde
- Lödda kretskort
- Telemetri-dashboard (data som visas live)

**Mål:** Förstå att ett riktigt hus fungerar på samma sätt — i skala.

---

### Steg 3 — Verkligt case: bygdegårdens energisystem

Mät och analysera den verkliga byggnaden:
- Temperaturloggning i olika rum
- Korrelation med utomhustemperatur och uppvärmningstid
- Enkel styrlogik för befintlig utrustning (om möjligt)

**Mål:** Något vi faktiskt lever i, styrt av kod vi skrivit. Verklig nytta.

---

## Kompetenser som byggs (kopplat till kompetensmatrisen)

| Lager | Cell | Vad vi tränar |
|-------|------|---------------|
| Grund | Matematik | Mätningar, PID-beräkningar, grafer |
| Grund | Engelska | Teknisk dokumentation, tutorials |
| Tillverkning | Elektronik | Sensorer, ställdon, lödning, kretsar |
| Tillverkning | Programmering | MicroPython, logik, dataströmmar |
| Tillverkning | Mekanik | Fästen, kabeldragning, höljedesign |

## Partnerargument

> *"Vi utbildar ingen till drifttekniker. Vi formar 13-åringars identitet kring att koda och bygga saker. Om de sedan väljer din bransch kommer de med ett försprång ingen gymnasieskola kan ge."*

**Konkret Bravida-pitch:**
- De uppger svårighet att hitta operatörer (kodar + hands-on)
- Byggnadsautomation är direkt applicerbart på FORC:s tillverkningslager
- Bygdegården som verkligt case = trovärdig pilot

## Nästa steg

- [ ] Kör terrarium-projektet internt (bevisa att det fungerar)
- [ ] Dokumentera i kompetensmatrisen
- [ ] Bekräfta kontaktperson hos Bravida och beslutsnivå
- [ ] Pitcha med terrarium + bygdegårdsdata som bevis
