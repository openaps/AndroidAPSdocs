# Настройки Juggluco

Juggluco – это альтернатива приложениям BYODA, xDrip и другим. Оно может считывать данные **ГК** с вашего сенсора по Bluetooth и передавать их в **AAPS**.

Juggluco работает со следующими сенсорами:

- FreeStyle Libre: 2, 2+, 3 и 3+
- Dexcom: G7 и ONE+
- Accu-Chek: SmartGuide
- CareSens: Air
- Sibionics: GS1Sb, GS2 и GS3
- Linx / Lumiflex / Aidex X

Dexcom G6, первый Dexcom ONE и сенсоры Medtronic не входят в список совместимых с Juggluco.

Загрузите [Juggluco](https://www.juggluco.nl/Juggluco/download.html), если он еще не настроен.

Чтобы подключить сенсор к Juggluco, следуйте [инструкциям](https://www.juggluco.nl/Jugglucohelp/introhelp.html).

Есть 2 способа подключить Juggluco к **AAPS**

1. Juggluco > **AAPS** – включите xDrip broadcast в Juggluco. Несмотря на название, эта настройка передает данные **ГК** в **AAPS**, а не в приложение xDrip+
2. Juggluco > xDrip > **AAPS** – включите «patched libre» (подходит и для других сенсоров, например G7). Преимущество этого способа: с сенсорами Libre ежеминутные показания усредняются и сглаживаются до пятиминутных.

## Основные настройки для всех систем CGM

### Отключите выгрузку в Nightscout

НЕ ДОПУСКАЙТЕ, чтобы другие приложения загружали данные **ГК** (глюкозу крови и терапию) в Nightscout.

Отключите в Juggluco любой активный загрузчик в Nightscout, чтобы данные не дублировались.

![Отключение выгрузки в Nightscout](../images/juggluco/DisableNightscoutUpload.png)

(juggluco-to-aaps)=

## Из Juggluco в AAPS

Juggluco может передавать данные **ГК** прямо в **AAPS**. Тогда **SMB** в **AAPS** можно использовать всегда, если у вас [доверенный сенсор](#GettingStarted-TrustedBGSource) и вы хотите замкнуть цикл.

С сенсором Libre 2/2+/3/3+ показания передаются в **AAPS** каждую минуту, но **AAPS** не выполняет расчеты каждую минуту.

Включите xDrip broadcast в Juggluco (не включайте Patched Libre), подтвердите и сохраните информацию о пакете **AAPS**. Выберите источник данных **ГК** xDrip в разделе «Конфигурация» в **AAPS**.

Примените достаточное [сглаживание](./SmoothingBloodGlucoseData.md) в **AAPS**: в **AAPS** откройте раздел «Конфигурация».

![Из Juggluco в AAPS](../images/juggluco/Juggluco-AAPS.png)

(juggluco-to-xdrip)=

## Из Juggluco в xDrip

Juggluco может передавать данные **ГК** в **xDrip**, а xDrip затем передает их в **AAPS**.

В Juggluco поставьте галочку у Patched Libre (не ставьте у xDrip broadcast), проставьте галочку у пакета dexdrip и сохраните выбор. Выберите источник ГК xDrip в **AAPS**.

При необходимости примените достаточное [сглаживание](./SmoothingBloodGlucoseData.md) в **AAPS**. С сенсором Libre 2/2+/3/3+ xDrip усредняет ежеминутные показания и сглаживает их до 5-минутных, [см. здесь](#libre2-value-smoothing-raw-values).

![Из Juggluco в xDrip](../images/juggluco/Juggluco-xDrip+.png)
