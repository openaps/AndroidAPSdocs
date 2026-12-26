# Eversense

Există patru metode diferite de a accesa citirile de la Eversense:

- ESEL în mod companion
- ESEL modificat
- xDrip companion app
- Cititor notificări (încorporat în **AAPS**)

## ESEL

Obțineți și instalați [aplicația ESEL](https://github.com/BernhardRo/Esel/tree/master/apk), urmând aceste [instrucțiuni](https://github.com/BernhardRo/Esel?tab=readme-ov-file#esel).

- În ESEL, deschideți meniul cu trei puncte (⋮) din dreapta sus și selectați **Settings** (disponibil și din meniul ☰). În setări:
  - Activați „Send to AAPS and xDrip” (trimitere către AAPS și xDrip)
  - **Dezactivați** „Send to Nightscout” (trimitere către Nightscout)
  - Deoarece datele glicemice din Eversense pot fi zgomotoase, se recomandă activarea „Smooth Data” (netezirea datelor) în ESEL.

![Transmitere ESEL](../images/ESEL.png)

### Mod Companion

Citește datele din notificările aplicației Eversense (funcționează cu aplicația Eversense standard, disponibilă de la versiunea ESEL 3.0.1).

1. Folosiți aplicația oficială Eversense din Google Play Store
   - Opțional, dar necesar pentru completarea datelor lipsă (backfill): Autentificați-vă în contul dumneavoastră Eversense
   - În sincronizare, activați sincronizarea automată
2. Configurarea ESEL:
   - Dezactivați setarea "Obțineți date de la aplicația Eversense modificată"
   - Pentru completarea datelor lipsă (backfill): Activați "Umpleți datele lipsă de la eversensedms.com"
   - Furnizați ca adresă de e-mail și parolă datele de conectare Eversense
3. Setați „MM640g” ca sursă de glicemie în [**Configurație → Sursă glicemie**](#Config-Builder-bg-source).

### Aplicația Eversense modificată

 Necesită o versiune modificată a aplicației Eversense (funcționează complet offline, inclusiv completarea datelor lipsă).

1. Dezinstalați aplicația Eversense (Atenție: datele dumneavoastră istorice locale (mai vechi de 1 săptămână) vor fi pierdute!)

2. Instalați aplicația [modificată Eversense](https://cr4ck3d3v3r53n53.club) și folosiți-o cum este descris de către producător

   - Porniți aplicația Eversense, autentificați-vă, conectați-vă la transmițătorul dumneavoastră și folosiți-o la fel ca pe aplicația normală.

3. Configurarea ESEL:

   - Activați setarea "Obțineți date de la aplicația Eversense modificată"



![Transmitere ESEL](../images/ESELpatch.png)

Dacă rulați ESEL pentru prima dată cu o instalare nouă de Eversense, poate dura până la 15 minute până când primele valori apar în xDrip!

4. Setați „MM640g” ca sursă de glicemie în [**Configurație → Sursă glicemie**](#Config-Builder-bg-source).

## xDrip

xDrip poate citi notificările aplicației producătorului, ca ESEL. Completarea datelor lipsă (backfill) nu este disponibilă.

- Descărcați și instalați xDrip: [xDrip](https://github.com/NightscoutFoundation/xDrip)
- Ca sursă de date în xDrip trebuie selectat „Companion App”.
- Selectați xDrip în [**Configurație → Sursă glicemie**](#Config-Builder-bg-source).
- Ajustați setările xDrip conform explicațiilor de pe [pagina de setări xDrip](../CompatibleCgms/xDrip.md).
- Activați [Netezire exponențială](../CompatibleCgms/SmoothingBloodGlucoseData.md) în AAPS.

## Cititor notificări

**AAPS** poate citi valorile glicemiei direct din notificările publicate de aplicația oficială Eversense, fără nicio altă aplicație între ele. Completarea datelor lipsă (backfill) nu este disponibilă.

Funcționează cu aplicația **Eversense 365**, atât cu versiunea din SUA, cât și cu versiunea pentru alte țări.

- Selectați **Cititor notificări** în [**Configurație → Sursă glicemie**](#Config-Builder-bg-source) și acordați **AAPS** acces la notificări când vi se cere.
- Asigurați-vă că aplicația Eversense afișează valoarea curentă a glicemiei în notificarea ei.

```{warning}
Frecvența citirii valorilor glicemiei nu este întotdeauna de 5 minute și pot apărea duplicate.
```