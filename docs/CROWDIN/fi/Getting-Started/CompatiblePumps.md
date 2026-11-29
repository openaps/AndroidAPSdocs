# Yhteensopivat pumput

AAPS toimii useiden insuliinipumppujen kanssa. Alla on luettelo tällä hetkellä tuetuista laitteista. Suluissa kerrotaan, viestiikö AAPS pumpun kanssa puhelimesi oman Bluetooth-toiminnon kautta vai tarvitaanko RileyLink-yhteensopiva laite.

<!-- List of hidden pages to avoid overcrowding the menu -->

```{toctree}
:hidden:

../CompatiblePumps/Accu-Chek-Combo-Pump-v2.md
../CompatiblePumps/Accu-Chek-Insight-Pump.md
../CompatiblePumps/AP550-Insulin-Pump.md
../CompatiblePumps/CareLevo.md
../CompatiblePumps/DanaR-Insulin-Pump.md
../CompatiblePumps/DanaRS-Insulin-Pump.md
../CompatiblePumps/DiaconnG8.md
../CompatiblePumps/EOPatch2.md
../CompatiblePumps/Equil5.3.md
../CompatiblePumps/MedtronicPump.md
../CompatiblePumps/MedtrumNano.md
../CompatiblePumps/OmnipodDASH.md
../CompatiblePumps/Omnipod5.md
../CompatiblePumps/OmnipodEros.md
../CompatiblePumps/Future-possible-Pump-Drivers.md
```

- [Accu-Chek Combo](../CompatiblePumps/Accu-Chek-Combo-Pump-v2.md) (Bluetooth; katso myös [Vinkkejä peruskäyttöön](#combov2-tips-for-basic-usage))
- [Accu-Chek Insight](../CompatiblePumps/Accu-Chek-Insight-Pump.md) (Bluetooth)
- [AP550](../CompatiblePumps/AP550-Insulin-Pump.md) (Bluetooth)
- [CareLevo](../CompatiblePumps/CareLevo.md) (Bluetooth)
- [DanaR](../CompatiblePumps/DanaR-Insulin-Pump.md) (Bluetooth)
- [DanaRS](../CompatiblePumps/DanaRS-Insulin-Pump.md) (Bluetooth)
- [Dana-i](../CompatiblePumps/DanaRS-Insulin-Pump.md) (Bluetooth)
- [Dana-i2](../CompatiblePumps/DanaRS-Insulin-Pump.md) (Bluetooth)
- [Diaconn G8](../CompatiblePumps/DiaconnG8.md) (Bluetooth)
- [EOPatch2](../CompatiblePumps/EOPatch2.md) (Bluetooth)
- [Equil 5.3](../CompatiblePumps/Equil5.3.md) (Bluetooth)
- Tietyt vanhemmat [Medtronic](../CompatiblePumps/MedtronicPump.md)-pumput (tarvitaan [lisäksi viestintälaite](#CompatiblePumps-additional-communication-device))
- [Medtrum Nano 200U](../CompatiblePumps/MedtrumNano.md) (Bluetooth)
- [Medtrum 300U](../CompatiblePumps/MedtrumNano.md) (Bluetooth)
- [Omnipod DASH](../CompatiblePumps/OmnipodDASH.md) (Bluetooth)
- [Omnipod 5](../CompatiblePumps/Omnipod5.md) (Bluetooth; ajuri on kehitteillä, saatavilla vain testiversioissa)
- [Omnipod Eros](../CompatiblePumps/OmnipodEros.md) (tarvitaan [lisäksi viestintälaite](#CompatiblePumps-additional-communication-device))

## Pumppuani ei ole luettelossa

Tietoja muista pumpuista, jotka voisivat mahdollisesti toimia AAPS:n kanssa, on sivulla [Tulevat (mahdolliset) pumput](../CompatiblePumps/Future-possible-Pump-Drivers.md).

(CompatiblePumps-additional-communication-device)=
## Lisäksi tarvittava viestintälaite

Jos lisälaitetta ei mainita, insuliinipumppu ja **AAPS** viestivät Androidin sisäänrakennetun Bluetooth-toiminnon kautta. Erillistä viestintälaitetta, joka kääntäisi viestintäprotokollan, ei tarvita.

Vanhoille Medtronic-pumpuille ja Omnipod Eros -järjestelmälle tarvitaan puhelimen lisäksi erillinen viestintälaite, joka ”kääntää” pumpun radiosignaalin Bluetooth-signaaliksi. Laitteen on käytettävä samaa radiotaajuutta kuin pumppusi:

- **Omnipod Eros**: 433 MHz.
- **Medtronic**: 916 MHz Yhdysvalloissa ja Kanadassa myydyille pumpuille, 868 MHz muualla myydyille pumpuille. Katso [Miten selvitän, mitä taajuutta pumppuni käyttää](#MedtronicPump-faq).

Saatavilla olevat viestintälaitteet:

- ![OrangeLink](../images/omnipod/OrangeLink.png)  [OrangeLink-verkkosivusto](https://getrileylink.org/product/orangelink)
- ![RileyLink](../images/omnipod/RileyLink.png) [433MHz RileyLink](https://getrileylink.org/product/rileylink433)
- ![EmaLink](../images/omnipod/EmaLink.png)  [Emalink-verkkosivusto](https://github.com/sks01/EmaLink) - [Yhteystiedot](mailto:getemalink@gmail.com)
- ![DiaLink](../images/omnipod/DiaLink.png)  DiaLink - [Yhteystiedot](mailto:Boshetyn@ukr.net)
- ![LoopLink](../images/omnipod/LoopLink.png)  [LoopLink-verkkosivusto](https://www.getlooplink.org/) - [Yhteystiedot](https://jameswedding.substack.com/) - Testaamaton