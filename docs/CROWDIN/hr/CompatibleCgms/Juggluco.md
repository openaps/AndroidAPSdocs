# Postavke Juggluca

Juggluco je alternativna aplikacija za BYODA, xDrip itd. koja putem Bluetootha može čitati podatke **GUK-a** s vašeg senzora i slati ih u **AAPS**.

Juggluco se može koristiti sa sljedećim senzorima:

- FreeStyle Libre: 2, 2+, 3 i 3+
- Dexcom: G7 i ONE+
- Accu-Chek: SmartGuide
- CareSens: Air
- Sibionics: GS1Sb, GS2 i GS3
- Linx / Lumiflex / Aidex X

Dexcom G6, izvorni Dexcom ONE i Medtronic senzori nisu na Jugglucovu popisu kompatibilnih senzora.

Ako ga još niste postavili, preuzmite [Juggluco](https://www.juggluco.nl/Juggluco/download.html).

Slijedite [upute](https://www.juggluco.nl/Jugglucohelp/introhelp.html) za povezivanje senzora s Jugglucom.

Postoje 2 načina povezivanja Juggluca s **AAPS-om**

1. Juggluco > **AAPS** – u Jugglucu uključite „xDrip broadcast“. Unatoč nazivu ove značajke, ova postavka omogućuje slanje podataka **GUK-a** u **AAPS**, a ne u aplikaciju xDrip+
2. Juggluco > xDrip > **AAPS** – uključite „patched libre“ (može se koristiti i za druge senzore, kao što je G7). Prednost je ove značajke što se kod Libre senzora očitanja svake minute uprosječuju i zaglađuju u očitanja svakih pet minuta.

## Osnovne postavke za sve CGM sustave

### Isključite slanje u Nightscout

IZBJEGAVAJTE da druga aplikacija prenosi podatke **GUK-a** (glukoza u krvi i tretmani) u Nightscout.

U Jugglucu isključite svaki aktivni prijenos u Nightscout kako biste izbjegli dvostruke podatke.

![Isključite slanje u Nightscout](../images/juggluco/DisableNightscoutUpload.png)

(juggluco-to-aaps)=

## Juggluco prema AAPS-u

Juggluco može slati podatke **GUK-a** izravno u **AAPS**. Time su **SMB-i** u **AAPS-u** uvijek omogućeni ako koristite [pouzdan senzor](#GettingStarted-TrustedBGSource) i želite zatvoriti petlju.

Kada koristite senzor Libre 2/2+/3/3+, očitanja svake minute šalju se u **AAPS**, ali ne pokreću izračune svake minute u **AAPS-u**.

U Jugglucu uključite „xDrip broadcast“ (nemojte uključiti „Patched Libre“), potvrdite i spremite podatke o paketu **AAPS-a**. U **AAPS-u** pod „Konfiguracija“ odaberite xDrip kao izvor podataka **GUK-a**.

U **AAPS-u** primijenite dovoljno [zaglađivanje](./SmoothingBloodGlucoseData.md) pod „Konfiguracija“ **AAPS-a**.

![Juggluco prema AAPS-u](../images/juggluco/Juggluco-AAPS.png)

(juggluco-to-xdrip)=

## Juggluco prema xDripu

Juggluco može slati podatke **GUK-a** u **xDrip**, koji ih zatim šalje u **AAPS**.

U Jugglucu uključite Patched Libre (ne uključujte xDrip broadcast), potvrdite i spremite podatke o paketu dexdrip. U **AAPS-u** odaberite xDrip kao izvor podataka GUK-a.

Ako je potrebno, primijenite dovoljno [zaglađivanje](./SmoothingBloodGlucoseData.md) u **AAPS-u**. Kada koristite senzor Libre 2/2+/3/3+, xDrip uprosječuje očitanja svake minute i zaglađuje vrijednosti u očitanja svakih 5 minuta, [pogledajte ovdje](#libre2-value-smoothing-raw-values).

![Juggluco prema xDripu](../images/juggluco/Juggluco-xDrip+.png)
