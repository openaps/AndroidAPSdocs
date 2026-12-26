# Cum se configurează un telefon Huawei

**Telefoanele acoperite de această pagină:** telefoane Huawei cu **EMUI 12 până la EMUI 15**. Toate acestea se bazează pe Android 12, versiunea minimă pentru versiunea curentă a **AAPS**. Pe un telefon cu o versiune EMUI mai veche puteți folosi numai o [versiune mai veche a AAPS](#maintenance-android-version-aaps-version).

```{admonition} Telefoane cu HarmonyOS NEXT / HarmonyOS 5 :class: warning

Telefoanele Huawei recente vândute în China rulează HarmonyOS NEXT (HarmonyOS 5 și mai nou). Acest sistem nu mai este Android și nu poate rula **AAPS**. ```

Telefoanele Huawei închid foarte agresiv aplicațiile care rulează în fundal. Aplicați toate setările de mai jos pentru **AAPS** și pentru aplicația dumneavoastră CGM (de exemplu xDrip+ sau Juggluco), altfel bucla și citirile glicemiei se pot opri când ecranul este oprit.

Denumirile din meniuri pot diferi puțin de la un model la altul. Dacă nu găsiți o setare, scrieți numele ei în bara de căutare din partea de sus a **Settings** (Setări).

Capturile de ecran de mai jos provin dintr-o versiune EMUI mai veche. Setările sunt aceleași pe EMUI 12 până la 15.

## Ignorarea optimizării bateriei

1. Deschideți **Settings > Apps > Apps**.
2. Apăsați meniul **⋮** din colțul din dreapta sus și selectați **Special access > Battery optimization**.
3. Apăsați săgeata din partea de sus a listei și selectați **All apps**.
4. Selectați **AAPS** și alegeți **Don't allow**. Huawei nu va mai optimiza aplicațiile din această listă.
5. Repetați pentru aplicația dumneavoastră CGM.

![Huawei - ignorarea optimizării bateriei](../images/Huawei_BatteryOptimization.png)

## Lansarea aplicațiilor: permiteți rularea în fundal

1. Deschideți **Settings > Battery > App launch** (sau **Settings > Apps > Apps >** selectați aplicația **> Battery > App launch**).
2. Găsiți **AAPS** și dezactivați **Manage automatically**.
3. În fereastra **Manage manually** activați toate cele trei opțiuni: 
    - **Auto-launch**
    - **Secondary launch** (poate fi pornită de alte aplicații)
    - **Run in background**
4. Repetați pentru aplicația dumneavoastră CGM.

![Huawei - opțiuni baterie](../images/Huawei_BatteryOptions.png)

## Blocați AAPS în lista aplicațiilor recente

Aplicațiile blocate nu sunt închise când goliți lista aplicațiilor recente.

1. Deschideți lista aplicațiilor recente.
2. Trageți în jos cardul **AAPS**. Pe card apare un simbol de lacăt.
3. Faceți la fel pentru aplicația dumneavoastră CGM.

![Huawei - blocați aplicația](../images/Huawei_LockApp.png)

## Modul de economisire a energiei

Păstrați dezactivate **Power saving mode** și **Ultra power saving** (**Settings > Battery**). Acestea închid aplicațiile din fundal indiferent de setările de mai sus.

## Dacă AAPS tot se oprește în fundal

Vedeți [Don't kill my app](https://dontkillmyapp.com/huawei) pentru alte soluții specifice Huawei.

## Telefoane Honor

Honor este acum o marcă separată, iar telefoanele sale rulează MagicOS în loc de EMUI. Setările pentru fundal sunt foarte asemănătoare: căutați **App launch** în setările bateriei aplicației, dezactivați **Manage automatically** și permiteți toate cele trei opțiuni, apoi scoateți aplicația din optimizarea bateriei.