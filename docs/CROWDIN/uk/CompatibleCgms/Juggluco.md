# Налаштування Juggluco

Juggluco — це альтернатива застосункам BYODA, xDrip тощо. Він може зчитувати дані **ГК** з вашого сенсора через Bluetooth і надсилати їх в **AAPS**.

Juggluco можна використовувати з такими сенсорами:

- FreeStyle Libre: 2, 2+, 3 і 3+
- Dexcom: G7 і ONE+
- Accu-Chek: SmartGuide
- CareSens: Air
- Sibionics: GS1Sb, GS2 і GS3
- Linx / Lumiflex / Aidex X

Dexcom G6, початкового Dexcom ONE і сенсорів Medtronic немає у списку сумісних із Juggluco.

Якщо ще не налаштовано, завантажте [Juggluco](https://www.juggluco.nl/Juggluco/download.html).

Дотримуйтеся [інструкцій](https://www.juggluco.nl/Jugglucohelp/introhelp.html), щоб підключити сенсор до Juggluco.

Є 2 способи з’єднати Juggluco з **AAPS**

1. Juggluco > **AAPS** — увімкніть xDrip broadcast у Juggluco. Попри назву цієї функції, цей параметр передає дані **ГК** в **AAPS**, а не в застосунок xDrip+
2. Juggluco > xDrip > **AAPS** — увімкніть ‘patched libre’ (це можна використовувати і для інших сенсорів, наприклад G7). Перевага цієї функції для сенсорів Libre: щохвилинні значення усереднюються і згладжуються до 5-хвилинних.

## Базові налаштування для всіх систем CGM

### Вимкніть вивантаження в Nightscout

НЕ ДОЗВОЛЯЙТЕ іншим застосункам вивантажувати дані **ГК** (глюкозу крові та терапію) в Nightscout.

Вимкніть у Juggluco будь-яке активне вивантаження в Nightscout, щоб уникнути дублювання.

![Вимкнення вивантаження в Nightscout](../images/juggluco/DisableNightscoutUpload.png)

(juggluco-to-aaps)=

## Juggluco → AAPS

Juggluco може надсилати дані **ГК** прямо в **AAPS**. Якщо ви використовуєте [довірений сенсор](#GettingStarted-TrustedBGSource) і хочете закрити петлю, **SMB** в **AAPS** будуть дозволені завжди.

Із сенсором Libre 2/2+/3/3+ значення щохвилини надсилаються в **AAPS**, але **AAPS** не робить розрахунки щохвилини.

Увімкніть xDrip broadcast у Juggluco (не вмикайте Patched Libre), підтвердьте та збережіть інформацію про пакет **AAPS**. Виберіть джерело даних **ГК** xDrip у розділі «Конфігурація» в **AAPS**.

Застосуйте достатнє [згладжування](./SmoothingBloodGlucoseData.md) в **AAPS**: у розділі «Конфігурація» застосунку **AAPS**.

![Juggluco → AAPS](../images/juggluco/Juggluco-AAPS.png)

(juggluco-to-xdrip)=

## Juggluco → xDrip

Juggluco може надсилати дані **ГК** в **xDrip**, а він потім надсилає їх в **AAPS**.

Увімкніть Patched Libre у Juggluco (не вмикайте xDrip broadcast), підтвердьте та збережіть інформацію про пакет dexdrip. Виберіть джерело даних ГК xDrip в **AAPS**.

За потреби застосуйте достатнє [згладжування](./SmoothingBloodGlucoseData.md) в **AAPS**. Якщо ви використовуєте сенсор Libre 2/2+/3/3+, xDrip усереднює щохвилинні значення і згладжує їх до 5-хвилинних, [дивіться тут](#libre2-value-smoothing-raw-values).

![Juggluco → xDrip](../images/juggluco/Juggluco-xDrip+.png)
