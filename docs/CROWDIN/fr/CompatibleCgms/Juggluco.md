# Paramètres Juggluco

Juggluco est une application alternative à BYODA, xDrip, etc. Elle peut lire les données de **glycémie** de votre capteur par Bluetooth et les envoyer à **AAPS**.

Juggluco peut être utilisé avec les capteurs suivants :

- FreeStyle Libre : 2, 2+, 3 et 3+
- Dexcom : G7 et ONE+
- Accu-Chek : SmartGuide
- CareSens : Air
- Sibionics : GS1Sb, GS2 et GS3
- Linx / Lumiflex / Aidex X

Le Dexcom G6, le Dexcom ONE d'origine et les capteurs Medtronic ne sont pas dans la liste des capteurs compatibles avec Juggluco.

Si ce n'est pas déjà fait, téléchargez [Juggluco](https://www.juggluco.nl/Juggluco/download.html).

Suivez les [instructions](https://www.juggluco.nl/Jugglucohelp/introhelp.html) pour connecter votre capteur à Juggluco.

Il y a 2 façons de connecter Juggluco à **AAPS**

1. Juggluco > **AAPS** - activez xDrip broadcast dans Juggluco. Malgré son nom, ce paramètre permet d'envoyer les données de **glycémie** à **AAPS**, et non à l'application xDrip+
2. Juggluco > xDrip > **AAPS** - activez « patched libre » (qui peut être utilisé pour d'autres capteurs, comme le G7). L'avantage de cette fonction, avec les capteurs Libre, est que les valeurs reçues toutes les minutes sont moyennées et lissées en valeurs toutes les cinq minutes.

## Paramètres de base pour tous les systèmes MGC

### Désactiver l'envoi vers Nightscout

ÉVITEZ qu'une autre application envoie des données de **glycémie** (glycémie et traitements) vers Nightscout.

Désactivez tout envoi actif vers Nightscout dans Juggluco pour éviter les doublons.

![Désactiver l'envoi vers Nightscout](../images/juggluco/DisableNightscoutUpload.png)

(juggluco-to-aaps)=

## Juggluco vers AAPS

Juggluco peut envoyer les données de **glycémie** directement à **AAPS**. Les **SMB** sont alors toujours autorisés dans **AAPS** si vous utilisez un [capteur fiable](#GettingStarted-TrustedBGSource) et souhaitez fermer la boucle.

Avec un capteur Libre 2/2+/3/3+, des valeurs toutes les minutes sont envoyées à **AAPS**, mais elles ne déclenchent pas de calcul toutes les minutes dans **AAPS**.

Activez xDrip broadcast dans Juggluco (n'activez pas Patched Libre), confirmez et enregistrez les informations du paquet **AAPS**. Sélectionnez la source de **glycémie** xDrip sous « Configuration » dans **AAPS**.

Appliquez un [lissage](./SmoothingBloodGlucoseData.md) suffisant dans **AAPS**, sous « Configuration » d'**AAPS**.

![Juggluco vers AAPS](../images/juggluco/Juggluco-AAPS.png)

(juggluco-to-xdrip)=

## Juggluco vers xDrip

Juggluco peut envoyer les données de **glycémie** à **xDrip**, qui envoie ensuite ces données à **AAPS**.

Activez « Patched Libre » dans Juggluco (n'activez pas « xDrip broadcast »), confirmez et enregistrez les informations du paquet dexdrip. Sélectionnez la source de glycémie xDrip dans **AAPS**.

Appliquez un [lissage](./SmoothingBloodGlucoseData.md) suffisant dans **AAPS** si nécessaire. Avec un capteur Libre 2/2+/3/3+, xDrip fait la moyenne des valeurs reçues toutes les minutes et les lisse pour obtenir des valeurs toutes les 5 minutes, [voir ici](#libre2-value-smoothing-raw-values).

![Juggluco vers xDrip](../images/juggluco/Juggluco-xDrip+.png)
