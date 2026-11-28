# Pompe à insuline AP550

_Pompe à insuline uAP 550S_

_Ces instructions expliquent comment configurer AAPS et votre pompe si vous utilisez la uAP 550S. Le pilote communique avec la pompe en Bluetooth LE._

La pompe fonctionne avec des **piles AAA** standard.

(AP550-Insulin-Pump-pairing-pump)=
## Appairage de la pompe

* Sur l'écran principal d'AAPS, appuyez sur le menu (☰) en haut à gauche et allez dans **Configuration**.
* Dans la section Pompe, sélectionnez **AP550**. ![AAPS AP550 dans Configuration](../images/AP550/configureBuilder.jpg)
* L'écran de la pompe AP550 s'ouvre. Appuyez sur la carte de connexion qui indique **« Pompe à insuline non appairée »**. Vous pouvez aussi appuyer sur le bouton du bas **« Appairer »**

  ![Écran AP550 dans AAPS, pompe non appairée](../images/AP550/unbound.jpg)

* L'assistant d'appairage démarre. Vous pouvez trouver la pompe de deux façons :

  1. **Recherche** — l'assistant cherche les pompes proches pendant 15 secondes et les affiche avec leur nom et leur numéro de série (le numéro de série de la pompe est sur l'étiquette au dos). Touchez votre pompe dans la liste.
  2. **Code QR** — touchez « Scanner le code QR » et dirigez l'appareil photo vers le code QR au **dos de la pompe**. Le code QR contient le modèle et le numéro de série. AAPS cherche ensuite jusqu'à trouver la pompe avec ce numéro de série.

  ![Assistant d'appairage AP550, recherche](../images/AP550/pair.jpg)

* AAPS se connecte à la pompe (« Connexion Bluetooth en cours... »).
* **Saisissez le code d'appairage à 6 chiffres affiché sur la pompe.** Vous devez aussi confirmer le code sur la pompe. Cela fonctionne comme un appairage Bluetooth normal, par exemple entre un téléphone et l'audio d'une voiture. ![AP550, saisie du code d'appairage](../images/AP550/Enter_pairing_code.jpg)
* Si le code est faux, vous pouvez essayer une seconde fois. Après un deuxième code faux, la liaison est coupée et vous recommencez à l'étape de recherche.
* Quand l'appairage réussit, vous voyez « Appairage de la pompe réussi ». Appuyez sur OK pour revenir à l'écran de la pompe.

## Utilisation de la pompe

Le mot de passe par défaut pour entrer dans le menu de la pompe est **211**.


### Déverrouillage de la pompe

1. **Touchez deux fois le cercle sur l'écran** pour réveiller l'écran.
2. Touchez le **bouton de déverrouillage**.
3. **Glissez vers le haut** pour déverrouiller. ![AP550, déverrouiller la pompe](../images/AP550/unlock_the_pump.jpg)

### Boutons de la pompe

Le tableau ci-dessous liste les boutons habituels de la pompe AP550 et ce que fait chacun. Une même capture d'écran peut montrer plusieurs boutons ; dans ce cas, l'image s'étend sur plusieurs lignes et chaque bouton a sa propre ligne de description.

<table>
  <tr>
    <th>Bouton</th>
    <th>Description</th>
  </tr>

  <!-- Group 1: one screenshot containing 4 buttons -->
  <tr>
    <td rowspan="4"><img src="../images/AP550/page-1.jpg" alt="boutons"></td>
    <td>1 : Stop pump Injection (arrêter l'injection de la pompe)</td>
  </tr>
  <tr><td>2 : bolus</td></tr>
  <tr><td>3 : basal</td></tr>
  <tr><td>4 : Change the infusion set (changer le set de perfusion)</td></tr>

  <!-- Group 2: one screenshot containing 2 buttons -->
  <tr>
    <td rowspan="3"><img src="../images/AP550/page-2.jpg" alt="boutons"></td>
    <td>1 : Settings (paramètres)</td>
  </tr>
  <tr><td>2 : History (historique)</td></tr>
  <tr><td>3 : Device Info (infos sur l'appareil)</td></tr>

  <tr>
    <td rowspan="2"><img src="../images/AP550/page-1-3.jpg" alt="menu basal"></td>
    <td>1 : Normal Basal Rate (débit basal normal)</td>
  </tr>
  <tr><td>2 : Temporary Basal Rate (débit basal temporaire)</td></tr>

  <tr>
    <td rowspan="2"><img src="../images/AP550/page-1-3-2.jpg" alt="boutons"></td>
    <td>1 : régler un débit basal temporaire en pourcentage.</td>
  </tr>
  <tr><td>2 : régler un débit basal temporaire en débit (U/h)</td></tr>

  <tr>
    <td rowspan="2"><img src="../images/AP550/page-1-2.jpg" alt="boutons"></td>
    <td>1 : Manual Bolus (bolus manuel)</td>
  </tr>
  <tr><td>2 : Preset Bolus (bolus prédéfini)</td></tr>

  <tr>
    <td rowspan="4"><img src="../images/AP550/page-2-1.jpg" alt="boutons"></td>
    <td>1 : Alarm (alarme)</td>
  </tr>
  <tr><td>2 : Time (heure)</td></tr>
  <tr><td>3 : Infusion (perfusion)</td></tr>
  <tr><td>4 : Wireless (sans fil)</td></tr>

  <tr>
    <td rowspan="4"><img src="../images/AP550/page-2-1-3.jpg" alt="boutons"></td>
    <td>1 : Bolus Settings (paramètres du bolus)</td>
  </tr>
  <tr><td>2 : Low Reservoir Threshold (seuil de réservoir bas)</td></tr>
  <tr><td>3 : Max basal (basal max)</td></tr>
  <tr><td>4 : Max bolus (bolus max)</td></tr>

</table>

### Changement du réservoir et du set de perfusion

Le bouton **Change the infusion set** (changer le set de perfusion) du menu principal sert chaque fois que la ligne d'injection doit être ouverte. Il y a deux situations :

* l'insuline du réservoir est épuisée et le réservoir doit être remplacé par un nouveau :

  ![AP550, changer le réservoir, étapes 1 à 3](../images/AP550/rewind_change_reservoir_1.jpg)

  ![AP550, changer le réservoir, étapes 4 à 6](../images/AP550/rewind_change_reservoir_2.jpg)

  ![AP550, changer le réservoir, étapes 7 à 9](../images/AP550/rewind_change_reservoir_3.jpg)

  ![AP550, changer le réservoir, étapes 10 à 12](../images/AP550/rewind_change_reservoir_4.jpg)

  ![AP550, changer le réservoir, étapes 13 et 14](../images/AP550/rewind_change_reservoir_5.jpg)

* le set de perfusion (tubulure et canule) doit être remplacé :

  ![AP550, amorçage seul, étapes 1 à 3](../images/AP550/prime_only_1.jpg)

  ![AP550, amorçage seul, étapes 4 à 6](../images/AP550/prime_only_2.jpg)

  ![AP550, amorçage seul, étapes 7 à 9](../images/AP550/prime_only_3.jpg)

  ![AP550, amorçage seul, étapes 10 à 12](../images/AP550/prime_only_4.jpg)


### Alarmes de la pompe

La pompe affiche un écran d'alarme quand quelque chose demande votre attention. L'image ci-dessous montre les alarmes telles qu'elles apparaissent sur la pompe, avec les boutons sur lesquels vous pouvez appuyer. Chaque alarme est expliquée dans le tableau.


<table>
  <tr>
    <th>Alarme</th>
    <th>Signification / que faire</th>
  </tr>
  <tr>
    <td rowspan="9"><img src="../images/AP550/alarm.jpg" alt="alarmes de la pompe"></td>
    <td><strong>H1 Pump battery empty</strong> (pile de la pompe vide) — les piles AAA sont vides. Remplacez-les immédiatement.</td>
  </tr>
  <tr><td><strong>H2 Abnormal pump motor</strong> (moteur de la pompe anormal) — la pompe a détecté un défaut du moteur. Arrêtez d'utiliser la pompe et contactez votre fournisseur.</td></tr>
  <tr><td><strong>H3 Insulin depleted</strong> (insuline épuisée) — l'insuline est épuisée. Impossible de terminer l'injection.</td></tr>
  <tr><td><strong>H4 Occlusion</strong> (occlusion) — la tubulure ou la canule est bouchée. Vérifiez le set de perfusion et remplacez-le si nécessaire.</td></tr>
  <tr><td><strong>L1 Reservoir empty</strong> (réservoir vide) — aucun réservoir détecté.</td></tr>
  <tr><td><strong>L2 Pipeline detachment</strong> (tubulure détachée) — la tubulure s'est détachée. Reconnectez ou remplacez le set de perfusion.</td></tr>
  <tr><td><strong>L3 Low battery</strong> (pile faible) — les piles sont presque vides. Remplacez-les bientôt.</td></tr>
  <tr><td><strong>L4 Insufficient insulin</strong> (insuline insuffisante) — l'insuline restante est sous le seuil d'alarme.</td></tr>
</table>

### Messages de la pompe

En plus des alarmes, la pompe affiche aussi des **messages** : des écrans courts qui vous demandent de confirmer une action ou qui vous informent de l'état de la pompe. Le tableau ci-dessous montre chaque écran de message et explique ce qu'il signifie.


<table>
  <tr>
    <th>Message</th><th>Signification</th>
    <th>Message</th><th>Signification</th>
    <th>Message</th><th>Signification</th>
  </tr>

  <!-- Row 1: prompts 1–3 -->
  <tr>
    <td><img src="../images/AP550/prompt-01.jpg" width="140" alt="message 1"></td>
    <td>L'appareil est resté éteint trop longtemps. Veuillez régler à nouveau l'heure.</td>
    <td><img src="../images/AP550/prompt-02.jpg" width="140" alt="message 2"></td>
    <td>La valeur dépasse le maximum. Veuillez saisir à nouveau.</td>
    <td><img src="../images/AP550/prompt-03.jpg" width="140" alt="message 3"></td>
    <td>** U injectées il y a ** minutes.</td>
  </tr>

  <!-- Row 2: prompts 4–6 -->
  <tr>
    <td><img src="../images/AP550/prompt-04.jpg" width="140" alt="message 4"></td>
    <td>Ce bolus peut injecter au maximum ** U.</td>
    <td><img src="../images/AP550/prompt-05.jpg" width="140" alt="message 5"></td>
    <td>La limite de bolus sur 4 heures est atteinte : ** U.</td>
    <td><img src="../images/AP550/prompt-06.jpg" width="140" alt="message 6"></td>
    <td>La limite de bolus journalière est atteinte : ** U.</td>
  </tr>

  <!-- Row 3: prompts 7–9 -->
  <tr>
    <td><img src="../images/AP550/prompt-07.jpg" width="140" alt="message 7"></td>
    <td>Bolus interrompu. Veuillez vérifier l'historique.</td>
    <td><img src="../images/AP550/prompt-08.jpg" width="140" alt="message 8"></td>
    <td>L'injection ne peut pas reprendre tant que cette alarme est active.</td>
    <td><img src="../images/AP550/prompt-09.jpg" width="140" alt="message 9"></td>
    <td>Bolus en cours. Le changement du set de perfusion n'est pas autorisé.</td>
  </tr>

  <!-- Row 4: prompts 10–12 -->
  <tr>
    <td><img src="../images/AP550/prompt-10.jpg" width="140" alt="message 10"></td>
    <td>Débit basal temporaire en cours. Le changement du set de perfusion n'est pas autorisé.</td>
    <td><img src="../images/AP550/prompt-11.jpg" width="140" alt="message 11"></td>
    <td>Bolus en cours. La modification n'est pas autorisée.</td>
    <td><img src="../images/AP550/prompt-12.jpg" width="140" alt="message 12"></td>
    <td>Débit basal temporaire en cours. La modification n'est pas autorisée.</td>
  </tr>

  <!-- Row 5: prompts 13–15 -->
  <tr>
    <td><img src="../images/AP550/prompt-13.jpg" width="140" alt="message 13"></td>
    <td>La dose est 0. Impossible de régler.</td>
    <td><img src="../images/AP550/prompt-14.jpg" width="140" alt="message 14"></td>
    <td>Injection en pause. Veuillez aller à l'écran d'accueil pour reprendre l'injection.</td>
    <td><img src="../images/AP550/prompt-15.jpg" width="140" alt="message 15"></td>
    <td>Toutes les injections sont en pause. La modification n'est pas autorisée.</td>
  </tr>

  <!-- Row 6: prompts 16–18 -->
  <tr>
    <td><img src="../images/AP550/prompt-16.jpg" width="140" alt="message 16"></td>
    <td>Ce n'est pas une pile neuve.</td>
    <td><img src="../images/AP550/prompt-17.jpg" width="140" alt="message 17"></td>
    <td>Veuillez remplacer la pile.</td>
    <td><img src="../images/AP550/prompt-18.jpg" width="140" alt="message 18"></td>
    <td>Veuillez régler à nouveau l'heure.</td>
  </tr>

  <!-- Row 7: prompts 19–21 -->
  <tr>
    <td><img src="../images/AP550/prompt-19.jpg" width="140" alt="message 19"></td>
    <td>Veuillez régler à nouveau les paramètres de la pompe à insuline.</td>
    <td><img src="../images/AP550/prompt-20.jpg" width="140" alt="message 20"></td>
    <td>Une opération n'est pas terminée.</td>
  </tr>
</table>

## Écran de la pompe

L'écran AP550 montre l'état de la pompe :

* Carte de connexion en haut : touchez-la pour **connecter** ou **déconnecter**.
* Lignes d'info : numéro de série, pile, dernière connexion, unités du jour, réservoir, débit basal de base, pas du basal, pas du bolus, firmware, bolus max, basal max.
* **Historique pompe** — bolus, débits basals temporaires, alarmes, remplissages et plus. Cet historique vient de la pompe elle-même et reste sur le téléphone.
* **Arrêter l'injection / Reprendre l'injection** — suspendre ou reprendre la pompe. AAPS vous demande d'abord de confirmer.
* **État de la connexion** — une liste des connexions et déconnexions passées.
* **Activer/désactiver le son de la pompe** — couper ou remettre le son de la pompe. AAPS vous demande d'abord de confirmer.

## Paramètres

Ouvrez les paramètres de la pompe dans Configuration (roue dentée à côté de AP550) :

* **Afficher le basal en pourcentage** — la pompe utilise des débits basals temporaires en pourcentage (10 % – 300 %). Quand cette option est activée, AAPS envoie et affiche les débits basals temporaires en pourcentage au lieu de U/h.
* **Alerte de risque d'hypoglycémie** — la pompe avertit quand une glycémie basse est probable dans un avenir proche. AAPS vérifie le risque une fois par jour et après chaque bolus.
* **Dissocier** — oublie la pompe.

## Limites de bolus

La pompe et le pilote limitent la quantité d'insuline qui peut être injectée :

* Bolus unique maximum — réglé sur la pompe.
* **Limite totale de bolus sur 4 heures** — 2× le bolus max de la pompe.
* **Limite totale de bolus journalière** — 4× le bolus max de la pompe.

AAPS bloque un bolus qui dépasserait l'une de ces limites.

## Erreurs et alarmes

### Erreurs pendant l'injection d'insuline

Si la connexion est perdue pendant un bolus (par exemple si vous vous éloignez du téléphone), AAPS affiche un message indiquant qu'il a perdu la communication avec la pompe et vous demande de **vérifier sur la pompe quelle quantité de bolus a vraiment été injectée**. La quantité réelle est lue sur la pompe à la connexion suivante.

### Codes d'erreur d'injection

Quand une injection échoue, la pompe envoie un code. Les plus importants :

| Code | Signification                                                                     |
| ---- | --------------------------------------------------------------------------------- |
| 01   | Injection mise en pause manuellement                                              |
| 03   | Moteur de la pompe anormal                                                        |
| 04   | Pile de la pompe vide                                                             |
| 05   | Limite de dose journalière atteinte                                               |
| 06   | Occlusion (tubulure de la pompe bouchée)                                          |
| 07   | Réservoir vide                                                                    |
| 08   | Tubulure détachée                                                                 |
| 09   | Bolus au-dessus du maximum de la pompe                                            |
| 10   | Pile faible — ou un bolus / débit basal temporaire est déjà en cours sur la pompe |
| 12   | Erreur de communication, veuillez reconnecter la pompe                            |

### Problèmes de connexion

Pendant qu'AAPS essaie de joindre la pompe, il affiche un rappel toutes les quelques minutes :

1. Veuillez vérifier que la pompe est à portée de recherche.
2. Veuillez vérifier que le Bluetooth de la pompe et du téléphone est activé.

Si AAPS ne reçoit aucune donnée de glycémie pendant plus de 10 minutes, il affiche une notification (« Données de glycémie AAPS perdues ») pour que vous puissiez vérifier la connexion.

### Profil basal différent

Si le profil basal de la pompe ne correspond pas au profil dans AAPS, la pompe indique son propre débit (par exemple « débit basal de la pompe : 0,80 U/h, veuillez redéfinir le profil »). Envoyez à nouveau votre profil depuis AAPS.

## Dissociation et changement de téléphone

* **Dissocier** — dans les paramètres de la pompe, appuyez sur « Dissocier » et confirmez. Le pilote oublie l'adresse et le numéro de série de la pompe. La pompe reste appairée dans les paramètres Bluetooth d'Android ; vous pouvez aussi l'y supprimer si vous le voulez.
* **Appairer une autre pompe** — lancez simplement à nouveau l'assistant d'appairage. L'appairage d'une nouvelle pompe remplace l'ancien enregistrement, et l'historique de l'ancienne pompe n'est pas fusionné.
* **Changer de téléphone** — dissociez sur l'ancien téléphone (ou appairez simplement à nouveau), puis [exportez les paramètres](../Maintenance/ExportImportSettings.md) sur l'ancien téléphone, installez AAPS sur le nouveau téléphone, et [importez les paramètres](../Maintenance/ExportImportSettings.md). Si la connexion ne revient pas, appairez à nouveau la pompe comme décrit [ci-dessus](#AP550-Insulin-Pump-pairing-pump).

## Changement de fuseau horaire avec l'AP550

L'AP550 ne prend pas en charge les changements d'heure de plus de 24 heures. Si vous traversez des fuseaux horaires, AAPS met à jour l'heure de la pompe à la connexion suivante, après que l'heure du téléphone a changé. Si la différence est de plus de 24 heures, AAPS vous demande d'abord de vérifier l'heure du téléphone et de la pompe.

Gardez à l'esprit que les changements d'heure sur la pompe peuvent créer des enregistrements de basal faux dans l'historique de la pompe. Voir aussi [Voyager avec changement de fuseau horaire avec les pompes](#timezone-traveling-with-pumps).