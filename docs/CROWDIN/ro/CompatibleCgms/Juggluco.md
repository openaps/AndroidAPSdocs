# Setări Juggluco

Juggluco este o aplicație alternativă la BYODA, xDrip etc. Poate citi datele de **glicemie** de la senzorul dumneavoastră prin Bluetooth și le trimite la **AAPS**.

Juggluco poate fi folosit cu următorii senzori:

- FreeStyle Libre: 2, 2+, 3 și 3+
- Dexcom: G7 și ONE+
- Accu-Chek: SmartGuide
- CareSens: Air
- Sibionics: GS1Sb, GS2 și GS3
- Linx / Lumiflex / Aidex X

Dexcom G6, Dexcom ONE original și senzorii Medtronic nu sunt pe lista senzorilor compatibili cu Juggluco.

Dacă nu este deja configurat, atunci descărcați [Juggluco](https://www.juggluco.nl/Juggluco/download.html).

Urmați [instrucțiunile](https://www.juggluco.nl/Jugglucohelp/introhelp.html) pentru a conecta senzorul la Juggluco.

Există 2 moduri de a conecta Juggluco cu **AAPS**

1. Juggluco > **AAPS** - activați „xDrip broadcast” în Juggluco. În ciuda numelui acestei funcții, setarea permite trimiterea datelor de **glicemie** către **AAPS**, nu către aplicația xDrip+
2. Juggluco > xDrip > **AAPS** - activați „patched libre” (poate fi folosit și pentru alți senzori, cum ar fi G7). Avantajul acestei funcții este că, la senzorii Libre, se face media citirilor de la fiecare minut, iar valorile sunt netezite în citiri la cinci minute.

## Setări de bază pentru toate sistemele CGM

### Dezactivați încărcarea în Nightscout

EVITAȚI ca altă aplicație să încarce date de **glicemie** (glicemie și tratamente) în Nightscout.

Dezactivați în Juggluco orice încărcare activă către Nightscout, pentru a evita datele duplicate.

![Dezactivați încărcarea în Nightscout](../images/juggluco/DisableNightscoutUpload.png)

(juggluco-to-aaps)=

## Juggluco în AAPS

Juggluco poate trimite datele de **glicemie** direct la **AAPS**. Astfel, **SMB** poate fi activat întotdeauna în **AAPS**, dacă folosiți un [senzor de încredere](#GettingStarted-TrustedBGSource) și doriți să închideți bucla.

Când folosiți un senzor Libre 2/2+/3/3+, citirile de la fiecare minut sunt trimise la **AAPS**, dar nu declanșează calcule la fiecare minut în **AAPS**.

Activați „xDrip broadcast” în Juggluco (nu activați „Patched Libre”), confirmați și salvați informațiile pachetului **AAPS**. Selectați xDrip ca sursă de date de **glicemie** la „Configurație” în **AAPS**.

Aplicați suficientă [netezire](./SmoothingBloodGlucoseData.md) în **AAPS**, la „Configurație” în **AAPS**.

![Juggluco în AAPS](../images/juggluco/Juggluco-AAPS.png)

(juggluco-to-xdrip)=

## Juggluco în xDrip

Juggluco poate trimite datele de **glicemie** la **xDrip**, care apoi trimite aceste date la **AAPS**.

Activați „Patched Libre” în Juggluco (nu activați „xDrip broadcast”), confirmați și salvați informațiile pachetului dexdrip. Selectați xDrip ca sursă de date de glicemie în **AAPS**.

Aplicați suficientă [netezire](./SmoothingBloodGlucoseData.md) în **AAPS**, dacă este necesar. Când folosiți un senzor Libre 2/2+/3/3+, xDrip face media valorilor de la fiecare minut și le netezește în citiri la 5 minute: [vedeți aici](#libre2-value-smoothing-raw-values).

![Juggluco în xDrip](../images/juggluco/Juggluco-xDrip+.png)
