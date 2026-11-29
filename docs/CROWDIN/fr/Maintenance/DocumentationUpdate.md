- - -
tocdepth: 1
- - -

# Mises à jour et modifications de la documentation

## Octobre 2026

- [Compilation dans le navigateur avec AAPS Builder](#aaps-builder) : workflow de compilation version 8, maintenant maintenu par les développeurs d'AAPS dans le dépôt [nightscout/aaps-builder](https://github.com/nightscout/aaps-builder). La configuration a une étape de moins : l'[étape 1](#aaps-builder-step1) de la [page de configuration](#aaps-builder-setup) crée votre dépôt privé comme une copie de ce dépôt, avec le workflow de compilation déjà dedans : il n'y a donc plus de workflow à ajouter. Désormais, les étapes de compilation sont mises à jour pour vous : à chaque compilation, votre dépôt utilise la version publiée par les développeurs d'AAPS, sans aucun changement de votre côté (et toujours sans compilation automatique). La compilation elle-même ne change pas, et votre dépôt existant continue de fonctionner. Pour recevoir ces mises à jour automatiques, remplacez une seule fois votre fichier `.github/workflows/build.yml` comme expliqué dans [Mise à jour d'AAPS](#aaps-builder-updates). Votre secret `KEYSTORE_SET` reste tel quel. L'[étape Google Drive](#aaps-builder-google-drive) facultative fonctionne maintenant directement sur la page de configuration, sur un téléphone ou un ordinateur : plus besoin de fichier de préparation @psonnera
- [Montres connectées et AAPS](#watches-external-companion-apps) : la section **Samsung Tizen** devient **Applications compagnon externes** et liste les applications qui lisent la diffusion (broadcast) d'**AAPS** (WatchDrip+, GlucoDataHandler, G-Watch). [WatchDrip+](#watches-xiaomi-amazfit) 0.5 et plus récent se connecte directement à **AAPS** sans xDrip+ : étapes de configuration ajoutées, aussi résumées dans [Configuration](#external-companion-apps), [Wear OS](../WearOS/WearOsSmartwatch.md) et [Surveillance à distance](../RemoteFeatures/RemoteMonitoring.md). Montres Bluejay : GTS arrêtée, modèle actuel mis à jour @psonnera
- [Compilation dans le navigateur avec AAPS Builder](#aaps-builder) : workflow de compilation version 6. Les étapes de compilation utilisent maintenant des versions exactes et vérifiées des outils GitHub et de la machine de compilation. La compilation explique aussi clairement quand un mauvais texte a été collé dans le secret `KEYSTORE_SET`. La [page de configuration](#aaps-builder-setup) fait maintenant partie de la documentation et est traduite. Elle vérifie votre nom d'utilisateur GitHub et donne une aide plus claire pour le secret, pour « Page not found » (404) et pour l'application GitHub. Si votre fichier `.github/workflows/build.yml` indique la version 5 ou antérieure, remplacez-le comme expliqué dans [Mise à jour d'AAPS](#aaps-builder-updates) @psonnera
- [Installateur web AAPS](#web-installer) : c'est maintenant une page de la documentation, traduite comme les autres. L'ancienne adresse fonctionne toujours @psonnera
- [Compilation dans le navigateur avec AAPS Builder](#aaps-builder) : la version 3 du workflow de compilation ajoute la variante `aapsclient3Release` (**AAPSClient3**, AAPS 4.0 et plus récent). Pour la compiler, remplacez votre fichier `.github/workflows/build.yml` comme expliqué dans [Mise à jour d'AAPS](#aaps-builder-updates) @psonnera
- [Dexcom G7](../CompatibleCgms/DexcomG7.md) : suppression de l'application Dexcom G7 patchée (DiaKEM), qui ne fonctionne plus pour les nouvelles installations @psonnera
- [Compilation dans le navigateur avec AAPS Builder](#aaps-builder) : workflow de compilation version 2. Les compilations hebdomadaires automatiques sont supprimées (pas de planification, pas de variables `AUTO_BUILD` / `AUTO_VARIANT`, pas de tags `built/…`) : chaque compilation est lancée par vous, avec la version et la variante que vous choisissez, et le workflow a seulement un accès en lecture à votre dépôt. Si votre fichier `.github/workflows/build.yml` indique la version 1, remplacez-le comme expliqué dans [Mise à jour d'AAPS](#aaps-builder-updates). Ajout de captures d'écran pour chaque étape @psonnera
- [Compilation dans le navigateur avec AAPS Builder](#aaps-builder) : le workflow de compilation fait maintenant partie de cette documentation. Plus de dépôt modèle (template) : vous créez un dépôt privé vide et vous ajoutez le workflow depuis la page de configuration (nouvelle étape 2). Le workflow ne vérifie plus les mises à jour dans un dépôt externe. Si vous avez créé votre dépôt à partir de l'ancien modèle, remplacez `.github/workflows/build.yml` par le workflow de la page de configuration, comme expliqué dans [Mise à jour d'AAPS](#aaps-builder-updates) @psonnera
- Nouvelle page [Compilation dans le navigateur avec AAPS Builder](#aaps-builder) : compilez AAPS depuis un téléphone Android avec une page de configuration hébergée sur ce site, avec des compilations hebdomadaires automatiques et sans fichier de préparation. Elle remplace les instructions Android de la compilation dans le navigateur (pages File Manager Plus supprimées). AAPS Builder créé par @dio99, documentation par @psonnera

## Août 2026

- [Transfert et installation d'AAPS](../SettingUpAaps/TransferringAndInstallingAaps.md) : la page *Vérification des développeurs Android* est intégrée au guide d'installation ; ajout de l'[installateur web](#android-developer-verification-web) (installe l'APK directement depuis le navigateur, sans vérification) et de l'ADB sans fil @psonnera

## Juillet 2026

- [Introduction](../Getting-Started/Introduction.md) : vérification de l'exactitude de la section APS. Correction du titre et du lien de la citation Frontiers, présentée maintenant comme un contexte et non comme un guide actuel du marché ; mise à jour des affirmations sur le bi-hormonal et la boucle fermée complète ; précision que le contrôleur n'est pas toujours une application de téléphone ; suppression des noms de marques commerciales et des nombres d'utilisateurs sans source ; et correction d'OS-AID en *Open-Source Automated Insulin Delivery* @psonnera
- [Glossaire](../UsefulLinks/Glossary.md) : ajout des entrées **AID**, **FCL**, **HCL** et **OS-AID**, avec des liens depuis **APS** et **Boucle fermée** @psonnera
- Nouvelle page [Vérification des développeurs Android](#android-developer-verification) : effet de la future exigence de vérification de Google sur l'installation des applications compilées soi-même, avec des méthodes d'installation gratuites (ADB, procédure avancée, compte de distribution limitée) @psonnera

## Juin 2026

- [Compilation dans le navigateur](#browser-build) : réorganisée en un parcours sur plusieurs pages qui commence par les choix à faire (Fork → keystore Option 1/Option 2 avec une page dédiée par appareil → Google Drive → Compilation → Dépannage) ; suppression des onglets imbriqués, et l'installation de File Manager Plus devient une étape bien visible @psonnera
- [Introduction](../Getting-Started/Introduction.md) : la terminologie passe de *DIY* à *OS-AID* (Open-Source Automated Insulin Delivery, administration automatisée d'insuline open source) ; ajout de Trio et Stelo ; mise à jour du tableau de compatibilité pompes/MGC @tmhastings

## Mars 2026

- [Ajout de l'option de compilation en ligne de commande (CLI)](../SettingUpAaps/CLIBuild.md) @je-l
- *Compilation sur ordinateur* renommée en *Compilation avec Android Studio*. Conservation des noms de fichiers dans les URL.

## Janvier 2025

- Version [3.4](#version3400) et regroupement des mises à jour de la documentation (Assistant, versions de la compilation sur ordinateur, Configuration)
- Mise à jour de la liste des MGC. Dexcom G5, Tomato et Glimp supprimés.
- [Interface de rotation du site](#Aapsscreens-site-rotation)
- [Mode de fonctionnement](#AapsScreens-running-mode)
- [Autotune](../AdvancedOptions/Autotune.md)

## Décembre 2025

- [Ajuster le profil AAPS](../GettingHelp/ProfileTuning.md) par @robrub

## Octobre 2025

- DiaKEM : les nouvelles installations ne fonctionnent plus depuis la mise à jour des serveurs @psonnera
- Suppression de l'application Libre 2 patchée (obsolète) : elle ne fonctionne pas avec les nouveaux capteurs @psonnera
- Page Omnipod DASH remaniée @XiTatiON

## Août 2025

- Mise à jour des versions et des prérequis d'Android Studio
- Ajout de la version [3.3.2.1](#version3321), suppression des références à Android 16 (corrigé)
- Ajout de la [Compilation dans le navigateur](#browser-build) @Angus

## Mai 2025

- Ajout de la [page de mise à jour vers 3.2.0.4](#update-aaps-3204) @psonnera

## Janvier 2025

- Assistant rapide : [fonction d'appui long](#Preferences-quick-wizard) @emilise
- Page [SI dynamique](../DailyLifeWithAaps/DynamicISF.md) réécrite @emilise

## Décembre 2024

- Documentation de la [version 3.3](#version3300) @emilise

## Novembre 2024

- Mise à jour de [Votre profil AAPS](../SettingUpAaps/YourAapsProfile.md) @emilise
- Réorganisation du contenu sur les [montres connectées Wear OS](../WearOS/BuildingAapsWearOS.md) @psonnera

## Octobre 2024

- Mise à jour de plusieurs pages :
  - [Combien de temps cela prendra-t-il](#preparing-how-long-will-it-take), [Vue d'ensemble des composants](../Getting-Started/ComponentOverview.md), [Compléter les objectifs](../SettingUpAaps/CompletingTheObjectives.md), [Votre profil AAPS](../SettingUpAaps/YourAapsProfile.md), [Configuration](../SettingUpAaps/ConfigBuilder.md) et [Préférences](../SettingUpAaps/Preferences.md), [Écrans AAPS](../DailyLifeWithAaps/AapsScreens.md) @emilise
  - [Calcul GA](../DailyLifeWithAaps/CobCalculation.md), [SI dynamique](../DailyLifeWithAaps/DynamicISF.md) @UnderCliffe10
- [Instructions de compilation pour Android Studio Ladybug](../SettingUpAaps/BuildingAaps.md) @tanja
- Travail technique (processus de déploiement de la documentation, organisation des fichiers...) @psonnera et @emilise

***

Historique manquant de mars 2022 à septembre 2024

Avec la refonte de la 3.2, certaines informations obsolètes ont été supprimées. Vous pouvez les trouver dans la version précédente de la documentation :

La documentation d'AAPS 3.1 est disponible [ici](https://androidaps.readthedocs.io/en/3.1/index.html).

***

```{dropdown} Older updates (2019 to 2022)
**Février 2022**

- [Signe d'avertissement sur la qualité de la glycémie](#aaps-screens-bg-warning-sign) @tanja
- [Mise à jour de la pompe Medtronic](../CompatiblePumps/MedtronicPump.md) @dottedfingertips
- [Vérifications nécessaires après la mise à jour vers AAPS 3.0](Update3_0.md) @tanja
- [Omnipod DASH](../CompatiblePumps/OmnipodDASH.md) @Freloner @robertrub @vanelsberg
- Mise à jour de la documentation pour AAPS 3.0 (en partie) @xJoe
- [Wear OS pour AAPS 3.0](../WearOS/WearOsSmartwatch.md) @peterleimbach

**Janvier 2022**

- [Dépannage d'Android Studio](../GettingHelp/TroubleshootingAndroidStudio.md) - mise à jour @tanja

**Décembre 2021**

- [Compiler l'APK](../SettingUpAaps/BuildingAaps.md) - mise à jour Android Studio Arctic Fox | 2020.3.1 @tanja
- Informations sur la [Dana-i](../CompatiblePumps/DanaRS-Insulin-Pump.md) ajoutées @MilosKozak

**Novembre 2021**

- Bonnes pratiques pour calibrer un capteur Libre 2
- [SI](../UsefulLinks/FAQ.md) : reformulation de l'impact
- Mise à jour du [dépannage d'Android Studio](../GettingHelp/TroubleshootingAndroidStudio.md)
- Suppression de l'application [Dexcom](../CompatibleCgms/DexcomG6.md) patchée, devenue obsolète

**Octobre 2021**

- [Notes de version](ReleaseNotes.md) AAPS 3.0 bêta

**Septembre 2021**

- Configuration d'ordinateur recommandée pour [compiler l'application AAPS](#Building-APK-recommended-specification-of-computer-for-building-apk-file)

**Juin 2021**

- [Installation manuelle (sideload) des cadrans](../WearOS/WearOsSmartwatch.md)

**Avril 2021**

- Liste des [appareils de communication](#CompatiblePumps-additional-communication-device) pour les pompes Omnipod et Medtronic
- Prédictions d'AAPS dans [Nightscout](#Nightscout-manual-nightscout-setup)

**Mars 2021**

- La communication des développeurs passe de gitter à [discord](https://discord.gg/4fQUWHZ4Mw)

**Février 2021**

- Nouvelle barre de navigation et [changement de langue](../NavigateDoc/ChangeLanguageVersion.md)

**Janvier 2021**

- [Onglet Actions](#screens-action-tab) - plus de détails sur la page « Écrans AAPS »
- Dexcom G6 avec [Build Your Own Dexcom App](#DexcomG6-if-using-g6-with-build-your-own-dexcom-app)
- [Niveau de batterie](#screens-sensor-level-battery) du lecteur Libre Smart Reader
- [Objectifs](#objectives-objective3) - nouvelles questions
- Autres [nouvelles fonctions d'AAPS 2.8.0](#Releasenotes-version-2-8-0)

**Décembre 2020**

- [Libre 2](../CompatibleCgms/Libre2.md) - l'application patchée ne fonctionne pas avec les capteurs américains
- [Limites codées en dur d'OpenAPS](#Open-APS-features-overview-of-hard-coded-limits)
- Sony Smartwatch 3 : installation manuelle des services Google Play

**Octobre 2020**

- Accu-Chek Combo - mise à jour [ajustement de l'heure lors du changement d'heure](#time-adjustment-daylight-savings-time-dst)
- Accu-Chek Insight - option pour [envoyer les valeurs absolues](#Accu-Chek-Insight-Pump-settings-in-aaps)
- Logs - plus de détails sur l'[emplacement du dossier](../GettingHelp/AccessingLogFiles.md)
- Omnipod Eros - point sur l'état
- [Commandes SMS - synchronisation de l'heure](../RemoteFeatures/SMSCommands.md)

**Septembre 2020**

- Mise à jour majeure pour la nouvelle version 2.7 d'AAPS
- Pour plus de détails, voir les [notes de version](#Releasenotes-version-2-7-0)

**Juin 2020**

- Libre 2 - plus de détails sur l'application Libre Link patchée et l'utilisation des transmetteurs Bluetooth
- [Voyage avec changement de fuseau horaire](../DailyLifeWithAaps/TimezoneTraveling-DaylightSavingTime.md) avec Libre 2

**Mai 2020**

- [Bolus étendu seulement pour les pompes Dana et Insight](#Extended-Carbs-extended-bolus-and-switch-to-open-loop-dana-and-insight-pump-only)
- [Insight : désactiver les vibrations](#Accu-Chek-Insight-Pump-vibration) (firmware 3.x seulement)
- [Taux minimal de demande](#Preferences-minimal-request-change) pour réduire le nombre de notifications en mode boucle ouverte
- Application Libre Link patchée - vérifiez qu'elle est bien patchée
- [Courbes de prédiction](#aaps-screens-prediction-lines) - plus de détails

**Avril 2020**

- Antidater l'insuline (par ex. donnée à la seringue)
- La prise en charge d'Android 6 sera arrêtée dans la prochaine version master

**Mars 2020**

- [Compiler l'apk avec Android Studio 3.6.1](../SettingUpAaps/BuildingAaps.md)
- La [DanaRS avec le firmware v3](../CompatiblePumps/DanaRS-Insulin-Pump.md) **ne peut pas être utilisée avec AAPS pour l'instant !**
- [Bolus étendu et passage en boucle ouverte](#Extended-Carbs-extended-bolus-and-switch-to-open-loop-dana-and-insight-pump-only)
- [Mettre à jour l'apk avec Android Studio 3.6.1](../Maintenance/UpdateToNewVersion.md)

**Février 2020**

- Mises en garde sur les automatisations
- [Autosens](#Open-APS-features-autosens) - courte explication
- Alternatives au careportal
- Fonction [bolus étendu](#Extended-Carbs-extended-bolus-and-switch-to-open-loop-dana-and-insight-pump-only) - la boucle fermée sera désactivée
- Nouveau [plugin Profil local](../SettingUpAaps/ConfigBuilder.md)
- Exemple de configuration - mise à jour Dexcom G6
- [Version 2.6.0](#Releasenotes-version-2-6-0) - nouvelles fonctions majeures
- [Complications Wear](../WearOS/WearOsSmartwatch.md)

**Janvier 2020**

- [Correction manuelle des glucides](#screens-bolus-carbs) pour les saisies de glucides erronées
- [Taille des images](../SupportingAaps/HowToEditTheDocs.md) lors de la modification de la documentation

**Décembre 2019**

- [Android Auto](../RemoteFeatures/AndroidAuto.md) - configuration avec captures d'écran
- [Accu-Chek Insight et Autotune](#Accu-Chek-Insight-Pump-settings-in-aaps) - solution de contournement pour l'utilisation
- [Glimp](#Config-Builder-bg-source) - versions 4.15.57 et plus récentes prises en charge
- [Cadrans](../WearOS/WearOsSmartwatch.md) - mise à jour majeure, beaucoup plus de détails
- [Complications de cadran](#Watchfaces-complications) - utilisez votre cadran préféré avec les données d'AAPS

**Novembre 2019**

- [Automatisation - désactivation quand la boucle est désactivée](../DailyLifeWithAaps/Automations.md)
- [Dexcom G6 : mise à jour du remplacement du transmetteur](#xdrip-replace-transmitter)
- [Bolus étendu - pourquoi ils ne fonctionnent pas avec la boucle](#Extended-Carbs-extended-bolus-and-switch-to-open-loop-dana-and-insight-pump-only)
- [FAQ - sport](#FAQ-sports)
- [Écran d'accueil - courbes du graphique](#aaps-screens-main-graph)
- [Insight - désactiver les valeurs absolues dans NS Client](#Accu-Chek-Insight-Pump-settings-in-aaps)
- [Pompe Medtronic - entrées doubles possibles](../CompatiblePumps/MedtronicPump.md)
- [Nouveau tutoriel Freestyle Libre 2](../CompatibleCgms/Libre2.md)
- [Changement de profil avec pourcentage - exemple](../DailyLifeWithAaps/ProfileSwitch-ProfilePercentage.md)
- [Mise à jour des commandes SMS](../RemoteFeatures/SMSCommands.md)
- [Dépannage d'Android Studio](../GettingHelp/TroubleshootingAndroidStudio.md)
- [Dépannage - liste de liens](../GettingHelp/GeneralTroubleshooting.md)
- Mise à jour - procédure rapide pour les utilisateurs expérimentés
- Documentation - mise à jour de la [modification](#edit-the-docs-code-syntax) et de la [traduction](#translations-translation-of-the-documentation).

**Octobre 2019**

- Mises à jour pour [AAPS version 2.5](#Releasenotes-version-2-5-0) (surtout sur la [page de mise à jour](../Maintenance/UpdateToNewVersion.md))
- [Accu-Chek Insight - options de log](#Accu-Chek-Insight-Pump-settings-in-aaps)
- [Calcul des GA sur une page séparée](../DailyLifeWithAaps/CobCalculation.md)
- [GA - détection d'une valeur de GA erronée](#CobCalculation-detection-of-wrong-cob-values)
- [Dépannage spécifique au Dexcom G6](#DexcomG6-troubleshooting-g6)
- [Mise à jour des objectifs pour la version 2.5](../SettingUpAaps/CompletingTheObjectives.md)
- [Mise à jour des préférences](../SettingUpAaps/Preferences.md)
- [Inhibiteurs du SGLT-2 - à ne pas utiliser avec la boucle](#PreparingForAaps-no-sglt-2-inhibitors)
- [Dépannage des commandes SMS](#SMSCommands-troubleshooting)
- [xDrip - mise à jour du remplacement du transmetteur G6](#xdrip-replace-transmitter)

**Septembre 2019**

- [Automatisation](../DailyLifeWithAaps/Automations.md)
- [Assistant bolus](#AapsScreens-wrong-cob-detection) - absorption lente des glucides
- [Sécurité de Nightscout](#Nightscout-security-considerations)
- [Décalage horaire du profil](#ProfileSwitch-ProfilePercentage-time-shift-of-the-circadian-percentage-profile) (plus de détails)
- [Surveillance à distance](../RemoteFeatures/RemoteMonitoring.md)
- [Qu'est-ce qu'un système en boucle fermée ?](#Introduction-what-does-hybrid-closed-loop-mean)

**Août 2019**

- Dexcom G6 : région de l'application patchée
- [Nouveau transmetteur Dexcom G6](#xdrip-connect-g6-transmitter-for-the-first-time) (« firefly » / 8G...)
- De quoi ai-je besoin ? - nouvelle structure et informations supplémentaires
- Nouvelle structure
```
