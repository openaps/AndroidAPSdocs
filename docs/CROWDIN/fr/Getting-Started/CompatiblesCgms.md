# MGC compatibles

Cette section donne un bref aperçu de tous les **MGC/MGF** compatibles avec **AAPS**.

*Astuce* : si vous pouvez afficher vos données de glycémie dans l'application xDrip, vous pouvez choisir xDrip comme source de **glycémie** dans **AAPS**.

<!-- List of hidden pages to avoid overcrowding the table of contents -->

```{toctree}
:hidden:

../CompatibleCgms/GeneralCGMRecommendation.md
../CompatibleCgms/SmoothingBloodGlucoseData.md
../CompatibleCgms/xDrip.md
../CompatibleCgms/CgmNightscoutUpload.md
../CompatibleCgms/DexcomG6.md
../CompatibleCgms/DexcomG7.md
../CompatibleCgms/Juggluco.md
../CompatibleCgms/Libre1.md
../CompatibleCgms/Libre2.md
../CompatibleCgms/Libre2MinimalL00per.md
../CompatibleCgms/Libre3.md
../CompatibleCgms/Eversense.md
../CompatibleCgms/MM640g.md
../CompatibleCgms/PocTech.md
../CompatibleCgms/OttaiM8.md
../CompatibleCgms/SyaiTagX1.md
../CompatibleCgms/Instara.md
../CompatibleCgms/Caresens.md
```

* [Recommandations générales](../CompatibleCgms/GeneralCGMRecommendation.md)
* [Lissage des données](../CompatibleCgms/SmoothingBloodGlucoseData.md)
* [Paramètres xDrip](../CompatibleCgms/xDrip.md)
* [Nightscout comme Source GLY](../CompatibleCgms/CgmNightscoutUpload.md) : il est possible d'utiliser Nightscout comme source de glycémie pour l'administration d'insuline en boucle fermée, mais **cette méthode n'est pas recommandée**, car elle dépend d'une connexion stable aux données mobiles ou au Wi-Fi. Cela signifie que les données de votre **MGC** ne seront reçues par **AAPS** que si vous avez une connexion en ligne à votre site Nightscout. Pour une configuration plus fiable, il vaut beaucoup mieux utiliser un MGC dont le récepteur diffuse les données localement vers **AAPS** (voir la liste ci-dessous).

| MGC                                                                                                                | [Sources GLY](#Config-Builder-bg-source) disponibles                                                                                               |
| ------------------------------------------------------------------------------------------------------------------ | -------------------------------------------------------------------------------------------------------------------------------------------------- |
| [Dexcom G7](../CompatibleCgms/DexcomG7.md)                                                                         | BYODA, [xDrip](../CompatibleCgms/xDrip.md), [Juggluco](../CompatibleCgms/Juggluco.md) ou [Lecteur de notifications](#DexcomG7-notification-reader) |
| [Dexcom ONE+](../CompatibleCgms/DexcomG7.md)                                                                       | [xDrip](../CompatibleCgms/xDrip.md), [Juggluco](../CompatibleCgms/Juggluco.md) ou [Lecteur de notifications](#DexcomG7-notification-reader)        |
| [Dexcom Stelo](../CompatibleCgms/DexcomG7.md)                                                                      | [xDrip](../CompatibleCgms/xDrip.md) ou [Lecteur de notifications](#DexcomG7-notification-reader)                                                   |
| [Dexcom G6](../CompatibleCgms/DexcomG6.md)                                                                         | BYODA, [xDrip](../CompatibleCgms/xDrip.md) ou [Lecteur de notifications](#DexcomG6-notification-reader)                                            |
| [Dexcom ONE](../CompatibleCgms/DexcomG6.md)                                                                        | [xDrip](../CompatibleCgms/xDrip.md) ou [Lecteur de notifications](#DexcomG6-notification-reader)                                                   |
| [Libre 3/3+](../CompatibleCgms/Libre3.md)                                                                          | [Juggluco](../CompatibleCgms/Juggluco.md) (avec ou sans xDrip)                                                                                     |
| [Libre 2/2+](../CompatibleCgms/Libre2.md)                                                                          | [xDrip](../CompatibleCgms/xDrip.md) (UE uniquement) ou [Juggluco](../CompatibleCgms/Juggluco.md) (avec ou sans xDrip)                              |
| [Libre 1](../CompatibleCgms/Libre1.md)                                                                             | [xDrip](../CompatibleCgms/xDrip.md) (Diabox envoie ses valeurs via la source xDrip), Glimp ou Tomato (MiaoMiao). Nécessite un transmetteur         |
| [Eversense](../CompatibleCgms/Eversense.md)                                                                        | [xDrip](../CompatibleCgms/xDrip.md), application ESEL/Eversense patchée ou Lecteur de notifications                                                |
| [Enlite (MM640G/MM630G)](../CompatibleCgms/MM640g.md)                                                              | [xDrip](../CompatibleCgms/xDrip.md) ou application MM640g + 600SeriesAndroidUploader                                                               |
| [PocTech](../CompatibleCgms/PocTech.md)                                                                            | Application PocTech                                                                                                                                |
| Glunovo                                                                                                            | Application Glunovo                                                                                                                                |
| Intelligo                                                                                                          | Application Intelligo                                                                                                                              |
| [Ottai](../CompatibleCgms/OttaiM8.md), [Syai](../CompatibleCgms/SyaiTagX1.md)                                      | Syai/Ottai (avec l'application Ottai ou Syai Tag)                                                                                                  |
| MGC Sibionics                                                                                                      | [Juggluco](../CompatibleCgms/Juggluco.md) ou Application SI (avec l'application SI patchée ou l'application Sibionics)                             |
| Sinocare                                                                                                           | Application Sino (avec l'application Sino patchée)                                                                                                 |
| MicroTech (Aidex, LinX, LinX Vista, Equil G. Smart 2, Diaexpert 2)                                                 | Application MGC MicroTech                                                                                                                          |
| [Instara](../CompatibleCgms/Instara.md)                                                                            | Instara (avec l'application Instara)                                                                                                               |
| [Caresens](../CompatibleCgms/Caresens.md), Simplera, iCan, LinX, SmartGuide                                        | Application xDrip Companion ou [Juggluco](../CompatibleCgms/Juggluco.md)                                                                           |
| Tout MGC dont l'application officielle affiche la glycémie dans une notification (Dexcom, Medtronic, Eversense, …) | Lecteur de notifications                                                                                                                           |

(GettingStarted-TrustedBGSource)=

## Sources de données de glycémie fiables

Les **MGC** approuvés par les autorités pour les systèmes commerciaux de boucle fermée hybride sont considérés comme des sources de données de **glycémie** fiables.

Pour qu'**AAPS** les identifie correctement, l'application qui envoie les valeurs de **glycémie** doit pouvoir fournir les informations du capteur.

Les sources de données fiables permettent l'administration de **SMB** à tout moment.

**AAPS** vérifie le capteur indiqué dans la dernière valeur de **glycémie** reçue, quelle que soit la source **GLY** qui l'a envoyée. Après un changement de source **GLY**, les paramètres **SMB** « en permanence » n'apparaissent qu'une fois la première valeur de la nouvelle source arrivée.

| Capteur         |                                                                                  Application MGC                                                                                   |
| --------------- |:----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------:|
| Dexcom G6       |                            BYODA, xDrip (**Direct, Native**), <br/>application Dexcom ([Lecteur de notifications](#DexcomG6-notification-reader))                            |
| Dexcom G7       | BYODA, xDrip (**Direct, Native**), <br/>Juggluco (**xDrip broadcast** sans xDrip), <br/>application Dexcom ([Lecteur de notifications](#DexcomG7-notification-reader)) |
| Dexcom ONE+     |    xDrip (**Direct, Native**), <br/>Juggluco (**xDrip broadcast** sans xDrip), <br/>application Dexcom ([Lecteur de notifications](#DexcomG7-notification-reader))     |
| Dexcom ONE      |                               xDrip (**Direct, Native**), <br/>application Dexcom ([Lecteur de notifications](#DexcomG6-notification-reader))                                |
| Dexcom Stelo    |                               xDrip (**Direct, Native**), <br/>application Dexcom ([Lecteur de notifications](#DexcomG7-notification-reader))                                |
| Libre 2/2+ (UE) |                                        xDrip (OOP2), <br/>Juggluco (**xDrip broadcast** sans xDrip, ou **Patched Libre** avec xDrip)                                         |
| Libre 2/2+/3/3+ |                                                     Juggluco (**xDrip broadcast** sans xDrip, ou **Patched Libre** avec xDrip)                                                     |
| Syai, Ottai     |                      Application Syai ou Ottai (source **Syai/Ottai** ou **Lecteur de notifications**), <br/>Juggluco (**xDrip broadcast** sans xDrip)                       |

**Remarque : les applications xDrip Companion, Medtronic, Eversense et tous les autres capteurs ne sont pas des sources de données fiables.**

```{admonition} Online BG sources are not recommended for closed looping
:class: warning
Certaines sources qui ont besoin d'une connexion internet peuvent aussi être fiables :
- xDrip **Dexcom Share follower** (tout capteur Dexcom)
- la source GLY **Nightscout** (**AAPSClient**, ou **AAPS** qui suit votre site Nightscout), quand l'outil d'envoi indique l'un des capteurs ci-dessus

Ces sources ne sont **pas recommandées** pour une boucle fermée. Quand votre téléphone ou l'outil d'envoi du MGC perd sa connexion, **AAPS** ne reçoit aucune valeur de **glycémie** et ne peut pas boucler. Les valeurs arrivent aussi en retard, après le délai du service cloud. Utilisez autant que possible une application MGC qui envoie ses valeurs à **AAPS** directement sur le téléphone (voir le tableau ci-dessus).

Les autres modes suiveur (xDrip Nightscout ou Web follower, CareLink follower, Juggluco Nightscout) ne sont jamais fiables.
```
