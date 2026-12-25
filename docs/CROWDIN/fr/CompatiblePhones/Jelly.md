# Jelly

## Jelly Star Mini

**Fonctions**

* Android 13
* 8 Go de RAM

**Avantages**

* C'est vraiment petit.
* Même si vous le dites aux gens, ils ne le verront peut-être pas comme un smartphone normal et l'accepteront plus facilement comme une exception là où les téléphones sont normalement interdits.

**Inconvénients**

* Recommandé uniquement pour les boucleurs expérimentés. Certains paramètres ne sont pas faciles à reconnaître : il faut savoir, grâce à l'expérience avec un grand téléphone Android AAPS, comment et où les choses se trouvent. Certains boutons d'AAPS sont petits et difficiles à toucher : il faut un toucher précis, pas de gros doigts.
* Peut uniquement être utilisé comme "téléphone de boucle". Il est préférable d'avoir un smartphone normal dans votre poche. 

### Optimisation de l'autonomie de la batterie

Le Jelly a de fortes fonctions d'optimisation qui **doivent** être désactivées pour AAPS (et pour les autres applications DIY comme BYODA, xDrip, OOP2, Juggluco, etc.).

![](../images/Jelly_Settings1.png)

Vous pouvez laisser l'assistance intelligente activée, mais elle **doit être désactivée pour les applications DIY**.

![](../images/Jelly_Settings2.png)

Vous pouvez activer le NFC pour les capteurs Libre.

![](../images/Jelly_Settings3.png)

### Optimisation de l'autonomie de la batterie

Pour éviter les interférences avec **AAPS**, l'option « Utilisation de la batterie » du Jelly Star doit être désactivée en choisissant « Sans restriction » pour **AAPS** (et pour les autres **applications DIY** comme BYODA, xDrip, OOP2, Juggluco, etc.).

![Jelly_BatterY_1ACA756A-2EC4-4623-B8C4-2CEB9D230A93](../images/JellyStarMini1.jpg)

### Google Play Protect et App blocker

N'oubliez pas de désactiver à la fois « Play Protect » de Google (qui se trouve en général sous votre profil dans Google Play) et « app blocker », qui se trouve dans les paramètres.

Ces fonctions peuvent gêner le bon fonctionnement des APK **AAPS** et **MGC**.

### Connexion à distance pour l'apk Wear

Pour certaines montres connectées, comme la Samsung Galaxy, l'option « Connexion à distance » dans les Fonctions avancées de l'application Galaxy Wearable doit être **activée** pour utiliser le Jelly, **Wear.apk** & **AAPS** à distance via le Wi-Fi.

![Galaxy Wearable, Fonctions avancées, Connexion à distance activée](../images/wearos/galaxy_wearable_remote_connection.png)