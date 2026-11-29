# Suderinamos pompos

AAPS veikia su kelių modelių insulino pompomis. Toliau pateiktame sąraše nurodyti šiuo metu palaikomi įrenginiai. Skliaustuose nurodyta, ar AAPS su pompa ryšį palaiko per telefono Bluetooth funkciją, ar jam reikia RileyLink suderinamo įrenginio.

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

- [Accu-Chek Combo](../CompatiblePumps/Accu-Chek-Combo-Pump-v2.md) (Bluetooth; taip pat žr. [Patarimai kasdieniam naudojimui](#combov2-tips-for-basic-usage))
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
- Kai kurios senesnės [Medtronic](../CompatiblePumps/MedtronicPump.md) pompos (joms reikia [papildomo ryšio įrenginio](#CompatiblePumps-additional-communication-device))
- [Medtrum Nano 200U](../CompatiblePumps/MedtrumNano.md) (Bluetooth)
- [Medtrum 300U](../CompatiblePumps/MedtrumNano.md) (Bluetooth)
- [Omnipod DASH](../CompatiblePumps/OmnipodDASH.md) (Bluetooth)
- [Omnipod 5](../CompatiblePumps/Omnipod5.md) (Bluetooth; tvarkyklė kuriama, tik testinės versijos)
- [Omnipod Eros](../CompatiblePumps/OmnipodEros.md) (reikia [papildomo ryšio įrenginio](#CompatiblePumps-additional-communication-device))

## Mano pompos sąraše nėra

Kitų pompų, kurios ateityje galėtų veikti su AAPS, būsena aprašyta puslapyje [Ateities (galimos) pompų tvarkyklės](../CompatiblePumps/Future-possible-Pump-Drivers.md).

(CompatiblePumps-additional-communication-device)=
## Papildomas ryšio įrenginys

Jei papildomas ryšio įrenginys nenurodytas, insulino pompa su **AAPS** susisiekia per integruotą Android Bluetooth dalį. Papildomo įrenginio, kuris verstų ryšio protokolą, nereikia.

Senoms Medtronic pompoms ir Omnipod Eros reikia papildomo ryšio įrenginio (be jūsų telefono), kuris „verstų“ pompos radijo signalą į Bluetooth. Įrenginys turi naudoti tą patį radijo dažnį kaip jūsų pompa:

- **Omnipod Eros**: 433 MHz.
- **Medtronic**: 916 MHz – JAV ir Kanadoje parduodamoms pompoms, 868 MHz – kitur parduodamoms pompoms. Žr. [Kaip sužinoti, kokį dažnį naudoja mano pompa](#MedtronicPump-faq).

Galimi ryšio įrenginiai:

- ![OrangeLink](../images/omnipod/OrangeLink.png)  [OrangeLink svetainė](https://getrileylink.org/product/orangelink)
- ![RileyLink](../images/omnipod/RileyLink.png) [433MHz RileyLink](https://getrileylink.org/product/rileylink433)
- ![EmaLink](../images/omnipod/EmaLink.png)  [Emalink svetainė](https://github.com/sks01/EmaLink) - [Kontaktai](mailto:getemalink@gmail.com)
- ![DiaLink](../images/omnipod/DiaLink.png)  DiaLink - [Kontaktai](mailto:Boshetyn@ukr.net)
- ![LoopLink](../images/omnipod/LoopLink.png)  [LoopLink svetainė](https://www.getlooplink.org/) - [Kontaktai](https://jameswedding.substack.com/) - Neišbandyta