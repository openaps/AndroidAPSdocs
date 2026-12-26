(Troubleshooting-NSClient-troubleshooting-nsclient)=

# Dépannage NSClient

NSClient repose sur une communication stable avec Nightscout. Une connexion instable entraîne des erreurs de synchronisation et une forte utilisation des données.

Si personne ne vous suit sur Nightscout, vous pouvez choisir de mettre en pause NSClient pour économiser l'autonomie de la batterie ou vous pouvez choisir de configurer NSClient pour qu'il se connecte seulement en Wi-Fi et/ou pendant la charge.

* Comment détecter une connexion instable ?

Ouvrez l'écran NSClient (**Configuration** > **Communication** > **NSClientV3** > **Ouvrir le plugin**) et observez l'**État** et le journal. Tant qu'un websocket est utilisé (toujours sur **AAPSClient** ; sur le téléphone principal quand **Autoriser le contrôle client** est activé ou quand Nightscout est la source de glycémie), l'état doit rester "connecté", avec presque aucun message de reconnexion dans le journal. Sans websocket, le téléphone principal interroge Nightscout toutes les 5 minutes. Si vous voyez beaucoup de reconnexions, alors il y a un problème.

* Redémarrer

Pour commencer, redémarrez Nightscout puis votre téléphone pour voir si le problème persiste.

Si votre site Nightscout est hébergé sur Heroku, vous pouvez redémarrer Nightscout en vous connectant à Heroku, puis en cliquant sur le nom de votre application Nightscout, et enfin en cliquant sur le menu « More », puis « Restart all dynos ».

Pour les autres hébergeurs, veuillez suivre la documentation de votre hébergeur.

* Problèmes de téléphone

Android peut mettre votre téléphone en mode veille. Vérifiez si vous avez une exception pour AAPS dans les options d'alimentation de votre téléphone pour l'autoriser à s'exécuter en arrière-plan tout le temps.

Vérifiez à nouveau NSClient lorsque vous avez un signal de réseau fort.

Essayez un autre téléphone.

* Nightscout

Si votre site est hébergé sur Azure, de nombreuses personnes ont constaté que les problèmes de connexion se sont améliorés depuis le passage à Heroku.

Une solution aux problèmes de connexion dans Azure est de définir dans les paramètres de l'application le protocole HTTP à 2.0 et les Websockets à ON

    {admonition} Le contrôle à distance nécessite les websockets
    :class: important
    Les websockets sont **obligatoires** pour le contrôle à distance depuis **AAPSClient**, sur les deux téléphones. Le téléphone principal n'en utilise un que lorsque **Autoriser le contrôle client** est activé. Si la connexion websocket se coupe sans arrêt, le contrôle à distance ne fonctionne pas. La synchronisation des données fonctionne toujours, mais plus lentement. Votre hébergeur Nightscout doit prendre en charge les websockets.

* Pas de lecture de glycémie depuis Nightscout

Si **AAPS** se connecte correctement à Nightscout mais que la glycémie s'affiche N/A : vérifiez que **Glycémie NSClient** est sélectionné dans **Configuration** → **Source GLY**. **AAPS** ne prend la glycémie dans Nightscout que dans ce cas.

(troubleshooting-nsclient-full-sync-nothing)=

* La synchronisation complète ne charge rien, ou seulement les aliments

La **Synchronisation complète** ne prend que les données qu'un **AAPS** maître a écrites dans Nightscout (voir [Ce que le maître prend dans Nightscout](#client-master-control-hardened-mode)). Si elle ne trouve aucune donnée de ce type, le journal NSClient indique "*No records of an AAPS master found, only food is taken*" (aucun enregistrement d'un AAPS maître trouvé, seuls les aliments sont pris). Cela arrive quand vos données ont été écrites par d'autres applications, ou via l'ancienne API v1 de Nightscout. Pour prendre tout ce qui se trouve dans Nightscout, placez un fichier vide nommé `full_sync_all` (sans extension de fichier) dans le sous-dossier `extra` de votre répertoire AAPS (en général `AAPS/extra`) et relancez la **Synchronisation complète**. **AAPS** utilise le fichier pour cette seule synchronisation complète, puis le supprime.

* Si vous avez toujours une erreur...

Vérifiez la taille de votre base de données dans MongoDB (ou via le plugin donnant la taille de la base de données dans Nightscout). Si vous utilisez la version gratuite de MongoDB, 496 Mo signifie qu'il est complet et doit être nettoyé. [Suivez ces instructions Nightscout pour vérifier la taille de votre base de données et supprimer des données](https://nightscout.github.io/troubleshoot/troubleshoot/#database-full).

Avant de supprimer les données de votre base de données et si vous ne l'avez pas déjà configuré, vous devriez envisager de donner vos données AAPS au projet Open Humans (pour la recherche). Les instructions se trouvent dans la [page de configuration OpenHumans](../SupportingAaps/OpenHumans.md).