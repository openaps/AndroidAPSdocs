# Configurações do Juggluco

O Juggluco é um app alternativo ao BYODA, xDrip etc. Ele pode ler os dados de **glicose** do seu sensor por Bluetooth e enviá-los ao **AAPS**.

O Juggluco pode ser usado com os seguintes sensores:

- FreeStyle Libre: 2, 2+, 3 e 3+
- Dexcom: G7 e ONE+
- Accu-Chek: SmartGuide
- CareSens: Air
- Sibionics: GS1Sb, GS2 e GS3
- Linx / Lumiflex / Aidex X

O Dexcom G6, o Dexcom ONE original e os sensores Medtronic não estão na lista de sensores compatíveis do Juggluco.

Se ainda não estiver configurado, baixe o [Juggluco](https://www.juggluco.nl/Juggluco/download.html).

Siga as [instruções](https://www.juggluco.nl/Jugglucohelp/introhelp.html) para conectar o seu sensor ao Juggluco.

Há 2 formas de conectar o Juggluco ao **AAPS**

1. Juggluco > **AAPS** - ative xDrip broadcast no Juggluco. Apesar do nome desse recurso, essa configuração envia os dados de **glicose** para o **AAPS**, e não para o app xDrip+
2. Juggluco > xDrip > **AAPS** - ative ‘patched libre’ (que pode ser usado para outros sensores, como o G7). A vantagem desse recurso é que, com sensores Libre, as leituras de um minuto são transformadas em leituras de cinco minutos, com média e suavização.

## Configurações básicas para todos os sistemas de CGM

### Desativar o envio para o Nightscout

EVITE que outro app envie dados de **glicose** (glicose e tratamentos) para o Nightscout.

Desative no Juggluco qualquer envio ativo para o Nightscout, para evitar duplicação.

![Desativar o envio para o Nightscout](../images/juggluco/DisableNightscoutUpload.png)

(juggluco-to-aaps)=

## Juggluco para o AAPS

O Juggluco pode enviar os dados de **glicose** diretamente para o **AAPS**. Isso permite **SMBs** sempre no **AAPS**, se você usa um [sensor confiável](#GettingStarted-TrustedBGSource) e quer fechar o loop.

Com um sensor Libre 2/2+/3/3+, as leituras de cada minuto são enviadas ao **AAPS**, mas não fazem o **AAPS** calcular a cada minuto.

Ative xDrip broadcast no Juggluco (não ative Patched Libre), confirme e salve as informações do pacote do **AAPS**. Selecione a fonte de dados de **BG** xDrip em ‘Configuração’ no **AAPS**.

Use uma [suavização](./SmoothingBloodGlucoseData.md) suficiente no **AAPS**, em ‘Configuração’ do **AAPS**.

![Juggluco para o AAPS](../images/juggluco/Juggluco-AAPS.png)

(juggluco-to-xdrip)=

## Juggluco para o xDrip

O Juggluco pode enviar os dados de **glicose** para o **xDrip**, que depois envia esses dados para o **AAPS**.

Ative Patched Libre no Juggluco (não ative xDrip broadcast), confirme e salve as informações do pacote dexdrip. Selecione a fonte de dados de BG xDrip no **AAPS**.

Se necessário, use uma [suavização](./SmoothingBloodGlucoseData.md) suficiente no **AAPS**. Com um sensor Libre 2/2+/3/3+, o xDrip faz a média das leituras de cada minuto e suaviza os valores em leituras de 5 minutos, [veja aqui](#libre2-value-smoothing-raw-values).

![Juggluco para o xDrip](../images/juggluco/Juggluco-xDrip+.png)
