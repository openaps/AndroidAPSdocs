# Ajustes de Juggluco

Juggluco es una app alternativa a BYODA, xDrip, etc. Puede leer los datos de **glucosa** de tu sensor por Bluetooth y enviarlos a **AAPS**.

Juggluco se puede usar con los siguientes sensores:

- FreeStyle Libre: 2, 2+, 3 y 3+
- Dexcom: G7 y ONE+
- Accu-Chek: SmartGuide
- CareSens: Air
- Sibionics: GS1Sb, GS2 y GS3
- Linx / Lumiflex / Aidex X

El Dexcom G6, el Dexcom ONE original y los sensores de Medtronic no están en la lista de sensores compatibles con Juggluco.

Si aún no lo tienes configurado, descarga [Juggluco](https://www.juggluco.nl/Juggluco/download.html).

Sigue las [instrucciones](https://www.juggluco.nl/Jugglucohelp/introhelp.html) para conectar tu sensor a Juggluco.

Hay 2 formas de conectar Juggluco con **AAPS**

1. Juggluco > **AAPS**: activa xDrip broadcast en Juggluco. A pesar del nombre de esta función, este ajuste permite enviar los datos de **glucosa** a **AAPS** y no a la app xDrip+
2. Juggluco > xDrip > **AAPS**: activa «patched libre» (también se puede usar para otros sensores, como el G7). La ventaja de esta función es que, con los sensores Libre, se calcula el promedio de las lecturas de cada minuto y se suavizan para dar lecturas cada cinco minutos.

## Ajustes básicos para todos los sistemas MCG

### Desactivar la subida a Nightscout

EVITA que otra app suba datos de **glucosa** (glucosa en sangre y tratamientos) a Nightscout.

Desactiva en Juggluco cualquier subida activa de datos a Nightscout para evitar duplicados.

![Desactivar la subida a Nightscout](../images/juggluco/DisableNightscoutUpload.png)

(juggluco-to-aaps)=

## De Juggluco a AAPS

Juggluco puede enviar los datos de **glucosa** directamente a **AAPS**. Esto permite usar **SMB** siempre en **AAPS** si usas un [sensor de confianza](#GettingStarted-TrustedBGSource) y quieres cerrar el lazo.

Si usas un sensor Libre 2/2+/3/3+, las lecturas de cada minuto se envían a **AAPS**, pero no provocan un cálculo cada minuto en **AAPS**.

Activa xDrip broadcast en Juggluco (no actives Patched Libre), confirma y guarda la información del paquete de **AAPS**. Selecciona xDrip como fuente de datos de **glucosa** en «Configuración» en **AAPS**.

Aplica un [suavizado](./SmoothingBloodGlucoseData.md) suficiente en **AAPS**, en la «Configuración» de **AAPS**.

![De Juggluco a AAPS](../images/juggluco/Juggluco-AAPS.png)

(juggluco-to-xdrip)=

## De Juggluco a xDrip

Juggluco puede enviar los datos de **glucosa** a **xDrip**, que después envía estos datos a **AAPS**.

Activa Patched Libre en Juggluco (no actives xDrip broadcast), confirma y guarda la información del paquete de dexdrip. Selecciona xDrip como fuente de datos de glucosa en **AAPS**.

Aplica un [suavizado](./SmoothingBloodGlucoseData.md) suficiente en **AAPS** si es necesario. Si usas un sensor Libre 2/2+/3/3+, xDrip calcula el promedio de los valores de cada minuto y los suaviza para dar lecturas cada 5 minutos: [mira aquí](#libre2-value-smoothing-raw-values).

![De Juggluco a xDrip](../images/juggluco/Juggluco-xDrip+.png)
