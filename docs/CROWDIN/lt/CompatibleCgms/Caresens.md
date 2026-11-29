# CareSens

CareSens duomenis su **AAPS** galima naudoti keliais būdais:

- xDrip
- Juggluco

**Pastaba:** norint prijungti prie AAPS, Sens365 sekėjo programėlės nereikia.

## 1. xDrip

1. Įdiekite ir sukonfigūruokite oficialią CareSens programėlę.
2. CareSens programėlėje atverkite settings -> Manage Data and Connections -> įjunkite xDrip jungiklį. Jei norite, skiltyje „others“ išjunkite duomenų ryšius su CareLevo, DIA:CONN, CloudLoop ir kt.

![CareSens programėlės duomenų ryšiai](../images/eversenseapp-dataconnections.png)


2. Įdiekite xDrip: [xDrip](https://github.com/NightscoutFoundation/xDrip).
3. xDrip programėlėje atverkite settings -> hardware data source ir kaip duomenų šaltinį pasirinkite `Companion App`.
4. **AAPS** skiltyje [**Konfigūracija → Glikemijos šaltinis**](#Config-Builder-bg-source) pasirinkite xDrip.


## 2. Juggluco

1. Įdiekite Juggluco programėlę.
2. Juggluco programėlėje atverkite kairįjį meniu ir pasirinkite `Photo`.
3. Nuskaitykite ant jutiklio pakuotės esantį QR kodą.
4. Kairysis meniu -> settings -> exchange data: įsitikinkite, kad įjungta xDrip broadcast parinktis.
5. **AAPS** skiltyje [**Konfigūracija → Glikemijos šaltinis**](#Config-Builder-bg-source) pasirinkite xDrip.
