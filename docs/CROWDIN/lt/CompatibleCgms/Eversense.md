# Eversense

Eversense rodmenis galima gauti keturiais būdais:

- ESEL Companion režimas
- ESEL režimas su pataisyta programėle
- xDrip Companion App
- Pranešimų skaitytuvas (integruotas į **AAPS**)

## ESEL

Atsisiųskite ir įdiekite [ESEL programėlę](https://github.com/BernhardRo/Esel/tree/master/apk) pagal šias [instrukcijas](https://github.com/BernhardRo/Esel?tab=readme-ov-file#esel).

- ESEL programėlėje viršuje dešinėje atverkite trijų taškų meniu (⋮) ir pasirinkite **Settings** (taip pat galima per ☰ meniu). Nustatymuose:
  - Įjunkite „Send to AAPS and xDrip“
  - **Išjunkite** „Send to Nightscout“
  - Eversense gliukozės duomenys gali būti triukšmingi, todėl ESEL programėlėje rekomenduojama įjungti „Smooth Data“.

![ESEL Broadcast](../images/ESEL.png)

### Companion režimas

Nuskaito duomenis iš Eversense programėlės pranešimų (veikia su įprasta Eversense programėle; šis duomenų nuskaitymo būdas prieinamas nuo ESEL 3.0.1 versijos).

1. Naudokite oficialią Eversense programėlę iš Google Play Store
   - Nebūtina, bet reikia trūkstamiems duomenims užpildyti (backfill): prisijunkite prie savo Eversense paskyros
   - Skiltyje „Sync“ įjunkite „Auto synchronization“
2. ESEL konfigūravimas:
   - Išjunkite nustatymą „Get data from patched Eversense App“
   - Trūkstamiems duomenims užpildyti (backfill): įjunkite „Fill missing data from eversensedms.com“
   - Kaip el. pašto adresą ir slaptažodį įveskite savo Eversense paskyros prisijungimo duomenis
3. Skiltyje [**Konfigūracija → Glikemijos šaltinis**](#Config-Builder-bg-source) pasirinkite „MM640g“.

### Pataisyta Eversense programėlė

 Reikia pataisytos Eversense programėlės versijos (veikia visiškai be interneto, įskaitant trūkstamų duomenų užpildymą).

1. Pašalinkite Eversense programėlę (Įspėjimas: jūsų vietiniai istoriniai duomenys (senesni nei 1 savaitė) bus prarasti!)

2. Įdiekite [pataisytą Eversense programėlę](https://cr4ck3d3v3r53n53.club) ir naudokite ją taip, kaip aprašo jos kūrėjas

   - Paleiskite Eversense programėlę, prisijunkite prie paskyros, prijunkite savo siųstuvą ir naudokite ją kaip įprastą programėlę.

3. ESEL konfigūravimas:

   - Įjunkite nustatymą „Get data from patched Eversense App“



![ESEL Broadcast](../images/ESELpatch.png)

Jei ESEL naudojate pirmą kartą su naujai įdiegta Eversense programėle, gali praeiti iki 15 min., kol pirmosios reikšmės atsiras xDrip!

4. Skiltyje [**Konfigūracija → Glikemijos šaltinis**](#Config-Builder-bg-source) pasirinkite „MM640g“.

## xDrip

xDrip gali skaityti gamintojo programėlės pranešimus, kaip tai daro ESEL. Trūkstamų duomenų užpildymas negalimas.

- Atsisiųskite ir įdiekite xDrip: [xDrip](https://github.com/NightscoutFoundation/xDrip)
- xDrip programėlėje kaip duomenų šaltinį reikia pasirinkti „Companion App“.
- Pasirinkite xDrip skiltyje [**Konfigūracija → Glikemijos šaltinis**](#Config-Builder-bg-source).
- Sureguliuokite xDrip nustatymus pagal paaiškinimus xDrip nustatymų puslapyje [xDrip nustatymai](../CompatibleCgms/xDrip.md).
- AAPS įjunkite [eksponentinį glodinimą](../CompatibleCgms/SmoothingBloodGlucoseData.md).

## Pranešimų skaitytuvas

**AAPS** gali nuskaityti gliukozės reikšmes tiesiai iš oficialios Eversense programėlės pranešimų, be jokios kitos programėlės tarp jų. Trūkstamų duomenų užpildymas negalimas.

Tai veikia su programėle **Eversense 365**: tiek su JAV versija, tiek su versija kitoms šalims.

- Skiltyje [**Konfigūracija → Glikemijos šaltinis**](#Config-Builder-bg-source) pasirinkite **Pranešimų skaitytuvas** ir, kai paprašys, suteikite **AAPS** prieigą prie pranešimų.
- Įsitikinkite, kad Eversense programėlė savo pranešime rodo dabartinę gliukozės reikšmę.

```{warning}
Gliukozės reikšmės ne visada gaunamos kas 5 minutes, gali atsirasti pasikartojančių reikšmių.
```