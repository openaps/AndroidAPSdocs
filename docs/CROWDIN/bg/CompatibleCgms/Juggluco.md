# Настройки на Juggluco

Juggluco е алтернативно приложение на BYODA, xDrip и др. То чете данните за **КЗ** от сензора ви през Bluetooth и ги изпраща към **AAPS**.

Juggluco може да се използва със следните сензори:

- FreeStyle Libre: 2, 2+, 3 и 3+
- Dexcom: G7 и ONE+
- Accu-Chek: SmartGuide
- CareSens: Air
- Sibionics: GS1Sb, GS2 и GS3
- Linx / Lumiflex / Aidex X

Dexcom G6, първоначалният Dexcom ONE и сензорите на Medtronic не са в списъка със съвместими сензори на Juggluco.

Ако все още не е направено, изтеглете [Juggluco](https://www.juggluco.nl/Juggluco/download.html).

Следвайте [инструкциите](https://www.juggluco.nl/Jugglucohelp/introhelp.html), за да свържете сензора си с Juggluco.

Има 2 начина да свържете Juggluco с **AAPS**

1. Juggluco > **AAPS** - включете xDrip broadcast в Juggluco. Въпреки името си тази настройка позволява данните за **КЗ** да се подават към **AAPS**, а не към приложението xDrip+
2. Juggluco > xDrip > **AAPS** - включете „patched libre“ (може да се използва и за други сензори, например G7). Предимството на тази функция е, че при сензорите Libre стойностите на всяка минута се осредняват и изглаждат до стойности на всеки пет минути.

## Основни настройки за всички CGM системи

### Деактивиране на качването към Nightscout

НЕ позволявайте на друго приложение да качва данни за **КЗ** (кръвна захар и лечения) в Nightscout.

Деактивирайте всяко активно качване (uploader) към Nightscout в Juggluco, за да избегнете дублиране.

![Изключете Nightscout Upload](../images/juggluco/DisableNightscoutUpload.png)

(juggluco-to-aaps)=

## Juggluco към AAPS

Juggluco може да изпраща данни за **КЗ** директно към **AAPS** и така позволява **SMB** в **AAPS** по всяко време, ако използвате [надежден сензор](#GettingStarted-TrustedBGSource) и искате да затворите кръга.

При използване на сензор Libre 2/2+/3/3+ стойностите на всяка минута ще се изпращат към **AAPS**, но няма да задействат изчисления на всяка минута в **AAPS**.

Активирайте xDrip broadcast в Juggluco (не активирайте Patched Libre), потвърдете и запазете информацията за пакета на **AAPS**. Изберете източника на данни за **КЗ** xDrip в „Конфигурация“ в **AAPS**.

Приложете достатъчно [изглаждане](./SmoothingBloodGlucoseData.md) в **AAPS** от „Конфигурация“ на **AAPS**.

![Juggluco към AAPS](../images/juggluco/Juggluco-AAPS.png)

(juggluco-to-xdrip)=

## Juggluco към xDrip

Juggluco може да изпраща данни за **КЗ** към **xDrip**, който след това ги изпраща към **AAPS**.

Активирайте Patched Libre в Juggluco (не активирайте xDrip broadcast), потвърдете и запазете информацията за dexdrip пакета. Изберете източника на данни за КЗ xDrip в **AAPS**.

Ако е необходимо, приложете достатъчно [изглаждане](./SmoothingBloodGlucoseData.md) в **AAPS**. При използване на сензор Libre 2/2+/3/3+ xDrip осреднява стойностите на всяка минута и ги изглажда до стойности на всеки 5 минути, [вижте тук](#libre2-value-smoothing-raw-values).

![Juggluco към xDrip](../images/juggluco/Juggluco-xDrip+.png)
