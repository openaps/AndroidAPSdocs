# AAO apskaičiavimas

## Kaip AAPS apskaičiuoja AAO reikšmę?

Kai naudotojas įveda angliavandenius kaip valgio įrašą arba angliavandenių korekciją, **AAPS** prideda šį kiekį prie dabartinių aktyvių angliavandenių (**AAO**). Tada **AAPS** apskaičiuoja angliavandenių įsisavinimą pagal stebimus naudotojo **KG** reikšmių nuokrypius. Įsisavinimo greitis priklauso nuo jautrumo angliavandeniams faktoriaus (**CSF**). Tai nėra naudotojo **profilio** nustatymas. Jį apskaičiuoja **AAPS** pagal **JIF/IA** nustatymus. Jis parodo, keliais mg/dL 1 g angliavandenių pakelia naudotojo **KG**.

## Jautrumo angliavandeniams faktorius

**AAPS** naudojama formulė:

- absorbed_carbs = deviation * ic / isf.

Poveikis naudotojo **profiliui**:

- _padidinus_ **IA**, kas 5 minutes įsisavinama daugiau angliavandenių, todėl bendras įsisavinimo laikas sutrumpėja;

- _padidinus_ **JIF**, kas 5 minutes įsisavinama mažiau angliavandenių, todėl bendras įsisavinimo laikas pailgėja; ir

- _Pakeitus_ **profilio procentą**, abi reikšmės padidinamos arba sumažinamos, todėl angliavandenių įsisavinimo laikas nepasikeičia.

Pavyzdžiui, jei naudotojo **profilio** **JIF** yra 100, o **IA** yra 5, naudotojo jautrumo angliavandeniams faktorius bus 20. Kiekvieną kartą, kai naudotojo **KG** pakyla 20 mg/dL, **AAPS** laiko, kad įsisavintas 1 g angliavandenių. Teigiama **AIO** reikšmė taip pat turi įtakos **AAO** skaičiavimui. Taigi, jei **AAPS** prognozuoja, kad dėl **AIO** naudotojo **KG** nukris 20 mg/dL, o ji nepasikeitė, **AAPS** taip pat laikys, kad įsisavintas 1 g angliavandenių.

Angliavandenių įsisavinimas taip pat apskaičiuojamas toliau aprašytais metodais, priklausomai nuo to, kuris jautrumo algoritmas pasirinktas naudotojo **AAPS**.

(cob-calculation-oref1)=
## Jautrumas angliavandeniams — „Jautrumo nustatymo algoritmas Oref1“

Neįsisavinti angliavandeniai yra nebeskaičiuojami po nustatyto laiko:

![Oref1](../images/cob_oref0_orange_II.png)

![AAO grafikas su Oref1 ribiniu laiku](../images/cob_oref0_orange_I.png)

```{admonition} Older screenshot
:class: note
Aukščiau pateikta ekrano kopija yra iš ankstesnės **AAPS** versijos. **AAPS** 4 versijoje grafikai atrodo šiek tiek kitaip, bet **AAO** grafikas rodo tą pačią informaciją.
```

Naudojant Oref1, **AAPS** kas 5 minutes iš AAO atima bent [min_5m_carbimpact](#Preferences-min_5m_carbimpact). Todėl valgio AAO pasiekia nulį vėliausiai po: angliavandeniai × jautrumo angliavandeniams faktorius ÷ min_5m_carbimpact × 5 minutės.

Pavyzdžiui, kai angliavandenių yra 15 g, jautrumo angliavandeniams faktorius yra 6,4 mg/dL vienam gramui, o min_5m_carbimpact yra 8, AAO pasiekia nulį vėliausiai po 15 × 6,4 ÷ 8 × 5 = 60 minučių. Jei valgis įsisavinamas lėčiau, nei čia apskaičiuota, AAO rodo 0 anksčiau, nei įsisavinami visi angliavandeniai.

## Jautrumas angliavandeniams — „Jautrumas pagal svertinį vidurkį“

Įsisavinimas apskaičiuojamas taip, kad praėjus nustatytam laikui AAO = 0:

![AAPS, WeightedAverage](../images/cob_aaps2_orange_II.png)

Naudojant „Jautrumo nustatymo algoritmas AAPS“ ir „Jautrumas pagal svertinį vidurkį“, minimalus angliavandenių įsisavinimas nėra fiksuota reikšmė. **AAPS** padalija kiekvieno valgio angliavandenius iš nustatymo **Ilgiausia įsisavinimo trukmė** reikšmės. Pavyzdžiui, kai **Ilgiausia įsisavinimo trukmė** yra 6 valandos, 15 g angliavandenių mažėja bent 2,5 g per valandą.

Jei vietoj reikšmės, apskaičiuotos pagal **KG** nuokrypius, naudojamas minimalus angliavandenių įsisavinimas (min_5m_carbimpact), **AAO** grafike atsiranda oranžinis taškas.

(CobCalculation-detection-of-wrong-cob-values)=
## Neteisingų AAO reikšmių aptikimas

**AAPS** įspės naudotoją, jei jis ruošiasi suleisti bolusą atsižvelgdamas į ankstesnio valgymo **AAO**, o algoritmas nustato, kad dabartinis **AAO** skaičiavimas neteisingas. Tokiu atveju, panaudojus Boluso patarėją, patvirtinimo ekrane bus pateikta papildoma užuomina.

### Kaip AAPS aptinka neteisingas AAO reikšmes?

Paprastai __AAPS__ nustato angliavandenių įsisavinimą pagal **KG** nuokrypius. Jei naudotojas įvedė angliavandenius, bet **AAPS** negali nustatyti numatomo jų įsisavinimo pagal **KG** nuokrypius, įsisavinimui apskaičiuoti bus naudojamas [min_5m_carbimpact](#Preferences-min_5m_carbimpact) metodas (vadinamasis atsarginis metodas, angl. fallback). Kadangi šiuo metodu apskaičiuojamas tik minimalus angliavandenių įsisavinimas, neatsižvelgiant į **KG** nuokrypius, AAO reikšmės gali būti neteisingos.

![Užuomina apie neteisingą AAO reikšmę](../images/v4/Screens/Calculator_SlowCarbAbsorption.png)

Pirmiau pateiktoje ekrano kopijoje 66 % laiko angliavandenių įsisavinimas buvo apskaičiuojamas pagal min_5m_carbimpact, o ne pagal nuokrypius nustatytą reikšmę. Tai rodo, kad naudotojo **AAO** galėjo būti mažiau, nei apskaičiavo algoritmas.

### Kaip elgtis su tokiu įspėjimu?

- Apsvarstykite galimybę atšaukti veiksmą — vietoj „OK“ paspauskite „Atšaukti“.
- Dar kartą apskaičiuokite bolusą būsimam valgymui naudodami Boluso patarėją ir nepažymėkite **AAO**.
- Jei reikia korekcinio boluso, įveskite jį rankiniu būdu.
- Būkite atsargūs: venkite insulino perdozavimo ir dozių poveikio susidėjimo!


(cob-calculation-why-not-detected)=
### Kodėl algoritmas nenustato AAO teisingai?

Taip galėjo nutikti dėl šių priežasčių:
- Galbūt naudotojas įvesdamas nurodė per didelį angliavandenių kiekį.
- Aktyvumas / pratimai po prieš tai buvusio valgio.
- Reikia pakoreguoti IA.
- Valgis įsisavinamas lėčiau nei minimalus angliavandenių įsisavinimas (žr. [Jautrumas angliavandeniams — „Jautrumo nustatymo algoritmas Oref1“](#cob-calculation-oref1)).
- [min_5m_carbimpact](#Preferences-min_5m_carbimpact) reikšmė neteisinga (numatytoji reikšmė yra 8, naudojama tik su „**Jautrumo nustatymo algoritmas Oref1**“).


## Įvestų angliavandenių koregavimas rankiniu būdu

Jei angliavandenių kiekis buvo įvestas per didelis arba per mažas, jį galima pataisyti ekrane **Terapijos istorija**, kaip aprašyta [čia](#screens-bolus-carbs).


## Angliavandenių korekcija: kaip ištrinti angliavandenių įrašą iš terapijos istorijos


Ekrane **Terapijos istorija** klaidingą angliavandenių įrašą galima pataisyti jį ištrinant. Taip gali nutikti, jei naudotojas nurodė per didelį arba per mažą angliavandenių kiekį:

![Angliavandenių įrašo ištrynimas iš terapijos istorijos](../images/treatments_history_delete_carbs.png)

1. Patikrinkite ir įsiminkite dabartinius **AAO** ir **AIO** pagrindiniame **AAPS** ekrane.
2. Atidarykite **Terapijos istorija** (šoninis meniu → *Terapijos istorija*), skirtuką **AV ir bolusai**. Priklausomai nuo pompos, angliavandeniai gali būti rodomi vienoje eilutėje kartu su insulinu arba kaip atskiras įrašas (pvz., su Dana RS).
3. **Ilgai palaikykite** klaidingą angliavandenių įrašą. Sąrašas persijungia į **pasirinkimo režimą**: prie kiekvienos eilutės atsiranda žymimasis langelis, o įrašas pažymimas (aukščiau pažymėta **1**). Pažymėkite ir kitus įrašus, kuriuos taip pat norite pašalinti.
4. Viršutinėje juostoje bakstelėkite piktogramą **🗑 Ištrinti** (pažymėta **2**) ir patvirtinkite. Patvirtinimo lange tiksliai nurodyta, kas bus pašalinta.
5. Įsitikinkite, kad angliavandeniai sėkmingai pašalinti: dar kartą patikrinkite **AAO** pagrindiniame **AAPS** ekrane.
6. Jei angliavandeniai ir insulinas buvo vienoje eilutėje, taip pat patikrinkite **AIO**.
7. Jei angliavandeniai nepašalinami taip, kaip numatyta, ir įvedami papildomi angliavandeniai, kaip aprašyta šiame skyriuje, **AAO** reikšmė bus per didelė. Dėl to **AAPS** gali suleisti per daug insulino.
8. Įveskite teisingą angliavandenių kiekį lange **Angliavandeniai** (**Terapija** → **Angliavandeniai**) ir nustatykite teisingą įvykio laiką.
9. Jei angliavandeniai ir insulinas buvo vienoje eilutėje, naudotojas turi iš naujo įvesti ir insulino kiekį. Būtinai nustatykite teisingą įvykio laiką ir, patvirtinę naują įrašą, patikrinkite **AIO** pagrindiniame ekrane.

