(github-fork)=

# Build da browser – Passo 1: Crea il tuo fork GitHub

```{note}
Questo è il **Passo 1** della [Build da browser](BrowserBuild.md).
```

Dovrai salvare in GitHub, come secret, la tua chiave Java Android personale e i dati di Google Drive (più avanti ti spieghiamo come).

Non si può fare nel repository pubblico di AndroidAPS, quindi devi creare la tua copia personale del codice sorgente (chiamata fork).

## Account GitHub

Se non ce l'hai ancora, [crea un account GitHub](https://github.com/signup).  
Puoi registrarti con la tua email o con Google. Segui la procedura di registrazione e verifica.

Quando hai un account, [accedi a GitHub](https://github.com/login).

## Fai il fork di AndroidAPS

Apri il repository ufficiale di AndroidAPS con [questo link](https://github.com/nightscout/AndroidAPS).

Tocca l'icona del fork. Così crei una copia nel tuo account.

![fork_aaps](../images/Building-the-App/CI/ForkAAPS.png)

Scorri in basso nella schermata successiva e tocca **Create Fork**.

![fork_aaps_confirm](../images/Building-the-App/CI/ForkAAPS2.png)

*Nota: puoi **togliere la spunta** da "Copy the master branch only" (copia solo il branch master) se vuoi fare la build di versioni per sviluppatori o di versioni personalizzate.*

![fork_aaps_main](../images/Building-the-App/CI/ForkAAPS3.png)

```{note}
Non riesci a fare il fork e vedi questo?<br/><br/>
**`No available destinations to fork this repository.`**<br/><br/>
![Already forked](../images/Building-the-App/CI/ForkAAPS3b.png)<br/><br/>
Significa che hai già un fork di AndroidAPS.<br/>
Controlla che sia aggiornato e continua con i passi di preparazione.
```

```{warning}
**Non eliminare mai il tuo fork senza aver fatto un backup dei tuoi segreti!**
```

Ora GitHub mostra la tua copia personale di AndroidAPS. Lascia aperta questa scheda del browser.

![forked_aaps](../images/Building-the-App/CI/ForkAAPS4.png)

----

**Avanti: [Passo 2 – Crea il tuo keystore di firma](BrowserBuildKeystore.md) →**
