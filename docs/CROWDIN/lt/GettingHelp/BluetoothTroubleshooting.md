(bluetoothtroubleshooting-bluetooth-related-issues)=

(bluetooth-related-issues)=

# Bluetooth trikčių šalinimas

Kai kuriems naudotojams nepavyksta aktyvuoti Omnipod DASH, kyla Medtrum Nano ryšio problemų ar kitų su Bluetooth susijusių Pod klaidų. Daugelio šių problemų priežastis gali būti viena iš toliau nurodytų.

Kai kurios šių problemų tikriausiai aktualios ir kitoms Bluetooth insulino pompoms. Žinoma, kad Medtrum Nano, kaip ir Omnipod DASH, turi problemų dėl leidimo „Nearby devices“ (netoliese esantys įrenginiai).

---

(bluetoothtroubleshooting-cannot-start-omnipod-with-android-16)=

## Nepavyksta paleisti Omnipod su Android 16
- Kad Omnipod DASH tinkamai veiktų su Android 16, reikia bent **AAPS** 3.3.2.1 versijos, nes joje yra pataisymų, skirtų būtent žinomoms Omnipod problemoms, kurias sukėlė Android 16.

---

(bluetoothtroubleshooting-bluetooth-battery-optimisation)=

## Bluetooth baterijos optimizavimas

Naujesnėse Android versijose sisteminei Bluetooth programėlei įjungtas baterijos optimizavimas. Žinoma, kad dėl to kai kurioms Bluetooth pompoms ir NGJ kyla problemų.

Jei naudojote [Sąrankos vedlį](../SettingUpAaps/SetupWizard.md) ir atlikote nustatymus skyriuje [Bluetooth baterijos optimizavimas](#setup-wizard-bluetooth-battery-optimisation), šis nustatymas turėtų būti teisingas. Tačiau jei naudojotės senesne šio vadovo versija, gali būti, kad šio nustatymo nepakeitėte.

Jei pompos ir NGJ ryšys nutrūksta, patikrinkite, ar tai nustatyta teisingai.

---

(bluetoothtroubleshooting-apps-using-nearby-device-permission)=

## Programėlės, naudojančios Android leidimą „Netoliese esantys įrenginiai“, gali nutraukti ryšį ir trukdyti aktyvuoti Pod

Android leidžia valdyti, ką kiekviena programėlė gali daryti ar pasiekti jūsų telefone. Tam naudojama leidimų sistema. Kiekvienai įdiegtai programėlei galite leisti arba uždrausti tam tikrus leidimus, pvz., prieigą prie failų įrenginyje, prieigą prie Bluetooth, netoliese esančių įrenginių paiešką ir kt.

Kad veiktų, **AAPS** reikia kelių konkrečių leidimų. Vienas iš jų, būtinas Pod veikimui, yra leidimas „Netoliese esantys įrenginiai“. Šio leidimo reikia ir daugeliui kitų programėlių. Bendruomenė pastebėjo, kad kai kuriuose įrenginiuose kai kurios programėlės, gavusios šį leidimą, gali trukdyti aktyvuoti naujus Pod.

(bluetoothtroubleshooting-apps-using-nearby-device-permission-known-apps)=

### Programėlės, kurios naudoja leidimą „Nearby device“ ir, kaip žinoma, sukėlė problemų:

Bendruomenėje šios programėlės buvo minėtos kaip sukeliančios problemų Omnipod DASH, o kai kuriais atvejais ir Medtrum Nano.

```{admonition} Updating the list
:class: note
Norėdami aptarti, kurias programėles įtraukti į šį sąrašą, Discord kanale #omnipod-dash parašykite @XiTatiON.
```

- **myBMW** Programėlė MyBMW trukdė veikti Medtrum Nano ir Omnipod DASH. Programėlė MyBMW leidimo „find nearby devices“ prašo tik vieną kartą. Jei jo nesuteiksite, programėlė vis tiek veikia visiškai gerai

- **Amazon Alexa**  Kai kuriems žmonėms problemą išsprendė leidimo „Netoliese esantys įrenginiai“ atšaukimas programėlei Alexa, tačiau tada nebegalima susieti Matter IoT įrenginių

- **MINI app**  Atrodo, kad ši programėlė sukurta pagal myBMW programėlę, todėl gali elgtis taip pat

- **BM2** yra saulės baterijų akumuliatoriaus stebėjimo programėlė, naudojama kai kuriuose kemperiuose ir stovyklavimo saulės elektrinėse: kai ši programėlė veikė, nepavyko aktyvuoti naujo Pod. Problemą galima apeiti, jei aktyvuodami naują Pod priverstinai sustabdote šią programėlę. Vėliau paleista programėlė, regis, netrukdė DASH veikti (Pixel 8 Pro su Android 16).

(bluetoothtroubleshooting-revoke-nearby-device-permission)=

### Kaip atšaukti „Nearby device“ leidimą kitoms programėlėms:
Jei jums nepavyksta aktyvuoti naujo Pod, nors naudojate tinkamą **AAPS** versiją savo Android versijai, gali reikėti atšaukti šį leidimą kitoms programėlėms, kol aktyvuojate naują Pod.

Atlikite šiuos veiksmus, kad atšauktumėte leidimą „Nearby device“ visoms programėlėms, išskyrus **AAPS**:

```{admonition} Menus and settings
:class: note
Šio vadovo ekrano nuotraukos ir instrukcijos parengtos naudojant standartinę Android 16 versiją telefone Google Pixel 8 Pro. Kitų gamintojų įrenginių meniu ir nustatymai greičiausiai tiksliai nesutaps su čia aprašytais. Pritaikykite veiksmus savo įrenginiui. Jei nepavyksta, skyriuje [Kur gauti pagalbos dėl DASH](#omnipod-dash-where-to-get-help-for-dash) rasite, kaip kreiptis pagalbos į bendruomenę.
```

1. Atidarykite telefono Android nustatymus, slinkite žemyn ir paspauskite **Security and privacy (1)** (sauga ir privatumas).

    ![android_settings_sec_priv](../images/android_16/android_settings_sec_priv.png)

2. Slinkite žemyn ir paspauskite **Privacy controls (1)** (privatumo valdikliai).

   ![android_sec_priv](../images/android_16/android_sec_priv.png)

3. Paspauskite **Permission manager (1)** (leidimų tvarkytuvė).

   ![android_priv_control](../images/android_16/android_priv_control.png)

3. Slinkite žemyn ir paspauskite **Netoliese esantys įrenginiai (1)** (Nearby devices).

   ![android_perm_man_nearby_dev](../images/android_16/android_perm_man_nearby_dev.png)

4. Peržiūrėkite programėlių sąrašą ir pasirinkite programėlę, kuriai norite atšaukti leidimą **Netoliese esantys įrenginiai**.

   Šiame vadove leidimas atšaukiamas programėlei **Android Auto (1)**.

   Kad daugiau Pod netaptų nebetinkami naudoti, iš pradžių visiems patariame atšaukti šį leidimą visoms programėlėms, išskyrus **AAPS**.

```{admonition} Which app to select?
:class: tip
Jei nežinote, kuri programėlė sukelia problemą, atšaukite leidimą visoms (nepamirškite peržiūrėti žinomų probleminių programėlių sąrašo ir pradėti nuo jų). Jei galite sau leisti prarasti kelis Pod, prieš kiekvieną naujo Pod aktyvavimą vėl suteikite leidimą vienai programėlei, kol nustatysite, kuri būtent programėlė sukelia Pod problemas. Jei aptiksite naujų probleminių programėlių, praneškite mums Discord kanale #omnipod-dash.
```

   ![android_nearby_dev](../images/android_16/android_nearby_dev.png)

5. Norėdami atšaukti leidimą, paspauskite **Don't allow (1)**, tada paspauskite **Don't allow anyway (2)**. Jei viską atlikote teisingai, perjungiklyje turėtų būti pasirinkta **Don't allow (3)**. Dabar galite grįžti į meniu **Nearby device** paspaudę **Back arrow (4)** (rodyklė atgal) ir prireikus pakeisti šį nustatymą kitoms programėlėms.

   ![android_auto_nearby_dev](../images/android_16/android_auto_nearby_dev.png) ![android_auto_nearby_dev](../images/android_16/android_auto_nearby_dont_allow_anyway.png)  ![android_auto_nearby_dev](../images/android_16/android_auto_nearby_dont_allow.png)

(bluetoothtroubleshooting-re-enable-nearby-device-permission)=

### Kaip vėl įjungti „Nearby device“ leidimą sistemos ir kitoms programėlėms:

1. Jei reikia, skyriuje **Kaip atšaukti „Nearby device“ leidimą kitoms programėlėms** rasite, kaip atidaryti programėlių privatumo nustatymus. Atidarę **Nearby device** nustatymus, pereikite prie 2 žingsnio.

2. Peržiūrėkite programėlių sąrašą ir pasirinkite programėlę, kuriai norite suteikti leidimą **Netoliese esantys įrenginiai**.

   Šiame vadove leidimas suteikiamas programėlei **Android Auto (1)**.

   Atšaukus leidimą pastebėsite, kad **Android Auto (1)** programėlių sąraše nebėra. Taip yra todėl, kad **Android Auto** yra **sistemos programėlė**, o sistemos programėlės pagal numatytuosius nustatymus yra paslėptos.

   ![android_auto_nearby_dev_missing](../images/android_16/android_auto_nearby_dev_missing.png)

3. Kad matytumėte paslėptas sistemos programėles, viršutiniame dešiniajame kampe paspauskite **trijų taškų meniu (⋮) (1)**, tada **„Rodyti sistemą“ (2)**. Dabar sąraše turėtumėte matyti paslėptą sistemos programėlę **Android Auto (3)**.

```{admonition} Find your app
:class: tip
Jei programėlei leidimas atšauktas, slinkite žemyn, kol žemiau sąraše pamatysite programėles, kurioms leidimas atšauktas.
```

   ![android_auto_nearby_dev_missing_hamburger](../images/android_16/android_auto_nearby_dev_missing_hamburger.png) ![android_auto_nearby_show_system](../images/android_16/android_auto_nearby_show_system.png) ![android_nearby_dev_system](../images/android_16/android_nearby_dev_system.png)

5. Atlikite skyriuje **Kaip atšaukti „Nearby device“ leidimą kitoms programėlėms** pateiktus veiksmus atvirkštine tvarka, kad vėl įjungtumėte kiekvienos programėlės leidimą.

---

(bluetoothtroubleshooting-android-15-bluetooth-connection-problems)=

## Android 15: dažnos Bluetooth ryšio problemos

Atnaujinus Android arba pradėjus naudoti naujesnį telefoną, **AAPS** dažnai praranda Bluetooth ryšį su pompa. Paleidus telefoną iš naujo, problema laikinai išnyksta. Jei naudojate **Omnipod DASH**, o telefone veikia Android 15, įjungus nustatymą **Bluetooth susiejimas** gali pagerėti Bluetooth ryšio stabilumas. Kaip jį įjungti:

```{admonition} Android 16
:class: warning
Parinktį **Bluetooth susiejimas** įjunkite tik Android 15 sistemoje ir tik jei kyla ryšio problemų. NEĮJUNKITE susiejimo Android 16 sistemoje.
```

1. Atidarykite [DASH nustatymus](#omnipod-dash-settings): atverkite DASH pompos ekraną per **Valdymas** > **Pompa** ir viršutiniame dešiniajame kampe paspauskite **Nustatymai** (krumpliaračio) piktogramą.

   ![DASH pompos ekranas](../images/v4/Pumps/dash_pump_screen.png)

2. Atidarykite skiltį **Papildomi nustatymai** ir įjunkite **Bluetooth susiejimas**.

   ![Bluetooth susiejimas skyriuje „Papildomi nustatymai“](../images/v4/Pumps/dash_settings_advanced.png)

3. Jei telefone pasirodo susiejimo prašymas, patvirtinkite jį.

4. Paleiskite telefoną iš naujo.
