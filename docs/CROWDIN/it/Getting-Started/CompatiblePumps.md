# Micro compatibili

AAPS funziona con diversi micro di insulina. L'elenco seguente mostra i dispositivi supportati al momento. Tra parentesi trovi come AAPS comunica con il micro: con il Bluetooth integrato del tuo telefono oppure con un dispositivo compatibile RileyLink.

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

- [Accu-Chek Combo](../CompatiblePumps/Accu-Chek-Combo-Pump-v2.md) (Bluetooth; vedi anche [Consigli per l'uso di base](#combov2-tips-for-basic-usage))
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
- Alcuni [Medtronic](../CompatiblePumps/MedtronicPump.md) meno recenti (serve un [dispositivo di comunicazione aggiuntivo](#CompatiblePumps-additional-communication-device))
- [Medtrum Nano 200U](../CompatiblePumps/MedtrumNano.md) (Bluetooth)
- [Medtrum 300U](../CompatiblePumps/MedtrumNano.md) (Bluetooth)
- [Omnipod DASH](../CompatiblePumps/OmnipodDASH.md) (Bluetooth)
- [Omnipod 5](../CompatiblePumps/Omnipod5.md) (Bluetooth; driver in sviluppo, solo versioni di prova)
- [Omnipod Eros](../CompatiblePumps/OmnipodEros.md) (serve un [dispositivo di comunicazione aggiuntivo](#CompatiblePumps-additional-communication-device))

## Il mio micro non è nell'elenco

Trovi i dettagli sullo stato di altri micro che potrebbero funzionare con AAPS nella pagina [Futuri (possibili) driver per micro](../CompatiblePumps/Future-possible-Pump-Drivers.md).

(CompatiblePumps-additional-communication-device)=
## Dispositivo di comunicazione aggiuntivo

Se non è indicato nessun dispositivo di comunicazione aggiuntivo, la comunicazione tra il micro e **AAPS** usa il Bluetooth integrato in Android, senza bisogno di un dispositivo che traduca il protocollo di comunicazione.

Per i vecchi Medtronic e per Omnipod Eros serve un dispositivo di comunicazione aggiuntivo (oltre al telefono), che "traduce" il segnale radio del micro in Bluetooth. Il dispositivo deve usare la stessa frequenza radio del tuo micro:

- **Omnipod Eros**: 433 MHz.
- **Medtronic**: 916 MHz per i micro venduti negli Stati Uniti e in Canada, 868 MHz per quelli venduti altrove. Vedi [Come scoprire quale frequenza usa il mio micro](#MedtronicPump-faq).

Dispositivi di comunicazione disponibili:

- ![OrangeLink](../images/omnipod/OrangeLink.png)  [Sito web di OrangeLink](https://getrileylink.org/product/orangelink)
- ![RileyLink](../images/omnipod/RileyLink.png) [RileyLink 433MHz](https://getrileylink.org/product/rileylink433)
- ![EmaLink](../images/omnipod/EmaLink.png)  [Sito web di Emalink](https://github.com/sks01/EmaLink) - [Contatti](mailto:getemalink@gmail.com)
- ![DiaLink](../images/omnipod/DiaLink.png)  DiaLink - [Contatti](mailto:Boshetyn@ukr.net)
- ![LoopLink](../images/omnipod/LoopLink.png)  [Sito web di LoopLink](https://www.getlooplink.org/) - [Contatti](https://jameswedding.substack.com/) - Non testato