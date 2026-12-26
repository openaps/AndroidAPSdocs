# Definições do Juggluco

O Juggluco é uma app alternativa à BYODA, ao xDrip, etc. Lê os dados de **glicose** do seu sensor por Bluetooth, que são depois enviados para o **AAPS**.

O Juggluco pode ser usado com os seguintes sensores:

- FreeStyle Libre: 2, 2+, 3 e 3+
- Dexcom: G7 e ONE+
- Accu-Chek: SmartGuide
- CareSens: Air
- Sibionics: GS1Sb, GS2 e GS3
- Linx / Lumiflex / Aidex X

O Dexcom G6, o Dexcom ONE original e os sensores Medtronic não estão na lista de sensores compatíveis com o Juggluco.

Se ainda não estiver configurado, transfira o [Juggluco](https://www.juggluco.nl/Juggluco/download.html).

Siga as [instruções](https://www.juggluco.nl/Jugglucohelp/introhelp.html) para ligar o seu sensor ao Juggluco.

Há 2 formas de ligar o Juggluco ao **AAPS**

1. Juggluco > **AAPS** - ative xDrip broadcast no Juggluco. Apesar do nome desta função, esta definição permite enviar os dados de **glicose** para o **AAPS**, e não para a app xDrip+
2. Juggluco > xDrip > **AAPS** - ative «patched libre» (que pode ser usado com outros sensores, como o G7). A vantagem desta função é que, com os sensores Libre, é feita a média das leituras de cada minuto e estas são suavizadas para leituras de cinco minutos.

## Definições básicas para todos os sistemas CGM

### Desativar o envio para o Nightscout

EVITE que outra app envie dados de **glicose** (glicose e tratamentos) para o Nightscout.

Desative no Juggluco qualquer envio ativo para o Nightscout, para evitar dados duplicados.

![Desativar o envio para o Nightscout](../images/juggluco/DisableNightscoutUpload.png)

(juggluco-to-aaps)=

## Juggluco para o AAPS

O Juggluco pode enviar os dados de **glicose** diretamente para o **AAPS**, o que permite ativar **SMB** sempre no **AAPS**, se estiver a usar um [sensor fiável](#GettingStarted-TrustedBGSource) e quiser fechar o loop.

Com um sensor Libre 2/2+/3/3+, as leituras de minuto a minuto são enviadas para o **AAPS**, mas não fazem o **AAPS** calcular minuto a minuto.

Ative xDrip broadcast no Juggluco (não ative Patched Libre), confirme e guarde a informação do pacote do **AAPS**. Selecione a fonte de dados de **glicose** xDrip em «Configuração» no **AAPS**.

Aplique uma [suavização](./SmoothingBloodGlucoseData.md) suficiente no **AAPS**, na «Configuração» do **AAPS**.

![Juggluco para o AAPS](../images/juggluco/Juggluco-AAPS.png)

(juggluco-to-xdrip)=

## Juggluco para o xDrip

O Juggluco pode enviar os dados de **glicose** para o **xDrip**, que depois os envia para o **AAPS**.

Ative Patched Libre no Juggluco (não ative xDrip broadcast), confirme e guarde a informação do pacote dexdrip. Selecione a fonte de dados de glicose xDrip no **AAPS**.

Se necessário, aplique uma [suavização](./SmoothingBloodGlucoseData.md) suficiente no **AAPS**. Com um sensor Libre 2/2+/3/3+, o xDrip faz a média das leituras de cada minuto e suaviza os valores para leituras de 5 minutos: [veja aqui](#libre2-value-smoothing-raw-values).

![Juggluco para o xDrip](../images/juggluco/Juggluco-xDrip+.png)
