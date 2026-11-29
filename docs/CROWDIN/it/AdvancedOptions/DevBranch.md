# Branch di sviluppo (dev)

```{warning}
Il branch dev serve solo per lo sviluppo futuro di AAPS. Usalo su un telefono separato per fare test, <font color="#FF0000">**non per usare davvero il loop!**</font>
```

La versione di AAPS più stabile è quella nel [branch Master](https://github.com/nightscout/AndroidAPS/tree/master). Per usare davvero il loop è consigliato restare sul branch Master.

La versione dev di AAPS è solo per sviluppatori e tester abituati a gestire gli stacktrace, a cercare nei file di log e magari ad avviare il debugger, per produrre segnalazioni di errore utili agli sviluppatori (in breve: persone che sanno cosa fanno senza bisogno di aiuto!). Per questo molte funzioni non finite sono disattivate. Per attivare queste funzioni entra in **Engineering Mode** creando un file chiamato `engineering_mode` nella cartella /AAPS/extra. Attivare l'Engineering Mode può bloccare del tutto il loop.

Però il branch dev è un buon posto per vedere quali funzioni sono in fase di test, per aiutare a eliminare gli errori e per dare un parere su come funzionano le novità nell'uso reale. Spesso le persone provano il branch dev su un vecchio telefono e un vecchio micro finché non sono sicure che sia stabile. Ogni uso è a tuo rischio. Quando provi una funzione nuova, ricorda che hai scelto di provare una funzione ancora in sviluppo. Fallo a tuo rischio e con la dovuta attenzione per restare al sicuro.

Se trovi un errore, o pensi che sia successo qualcosa di sbagliato con il branch dev, guarda la [scheda issues](https://github.com/nightscout/AndroidAPS/issues) per vedere se l'ha già trovato qualcun altro. Se no, aggiungilo tu. Più informazioni condividi qui, meglio è (ricorda che potresti dover condividere i tuoi [file di log](../GettingHelp/AccessingLogFiles.md)). Puoi anche parlare delle novità su [Discord](https://discord.gg/4fQUWHZ4Mw).

Una versione dev ha una data di scadenza. Sembra scomodo quando la usi senza problemi, ma ha uno scopo. Quando in giro c'è una sola versione dev, è più facile tenere traccia degli errori segnalati. Gli sviluppatori non vogliono ritrovarsi con tre versioni dev in giro, dove alcuni errori sono corretti in una versione e non nelle altre, e le persone continuano a segnalare quelli già corretti.

(branch-ci-test)=

## Prova un branch specifico (branch-ci)

Per compilare un branch di test, seleziona branch-ci: ti permette di scegliere un branch specifico per creare l'APK. Puoi usare questo metodo quando devi provare il branch dev.

![aaps_ci_branch_ci1](../images/Building-the-App/CI/aaps_ci_branch_ci1.png)

![aaps_ci_branch_ci2](../images/Building-the-App/CI/aaps_ci_branch_ci2.png)

(github-pr-test)=

## Prova le modifiche di una pull request (deploy con le GitHub CI actions)

Disponibile da 3.3.2.1.dev

- Adatto a tester e a chi aiuta nei test.

```{eval-rst}
.. raw:: html

    <!--crowdin: exclude-->
    <div align="center" style="max-width: 360px; margin: auto; margin-bottom: 2em;">
      <div style="position: relative; width: 100%; aspect-ratio: 9/16;">
        <iframe
          src="https://geo.dailymotion.com/player/x9rdx1q.html?video=x9rdx1q&loop=true&mute=true"
          loading="lazy"
          style="position: absolute; top: 0; left: 0; width: 100%; height: 100%;"
          frameborder="0"
          allowfullscreen>
        </iframe>
      </div>
    </div>
```

![aaps_ci_pr_ci](../images/Building-the-App/CI/aaps_ci_pr_ci.png)

- Target repository: il repository che contiene la PR, nel formato owner/repo. Lascia quello predefinito **nightscout/AndroidAPS**, a meno che ti sia stato detto di usare un altro repository (solo gli sviluppatori dovrebbero farlo).

- PR number: inserisci il numero della PR che vuoi provare.

- PR reference types: ci sono due opzioni:
    
    - head:
    - Prende il contenuto reale dal branch dell'autore della PR (cioè la cronologia originale dei commit, senza operazioni di merge).
    - È equivalente allo stato originale del branch della PR, come se fosse scaricato direttamente da un fork o da un branch di sviluppo.
    
    - merge:
    
    - Prende il risultato del merge simulato in anticipo da GitHub, cioè la PR unita al branch di destinazione (per esempio dev).
    - È un commit di merge virtuale creato in automatico da GitHub.
    - Questo commit esiste solo se la PR non ha conflitti e può essere unita.
    
    - variant:
    
    - Vedi le [varianti](#browserbuild-variant)