(github-cherry-pick)=

# Build da browser: cherry-pick di un commit

```{note}
È un'operazione avanzata e facoltativa. Funziona solo se fai la build con un **fork** ([Build da browser, passi 1–4](../SettingUpAaps/BrowserBuild.md)). I repository di **AAPS Builder** non includono questo workflow.
```

Usalo solo quando uno sviluppatore ti chiede di provare una modifica precisa (ti dà uno o più hash di commit) prima che sia in una versione rilasciata.

## Prima di iniziare

- [Sincronizza il tuo fork](#Update-to-new-version-update-your-repo): questo workflow compila lo stato attuale del tuo branch, non una versione scelta da un elenco.
- Google Drive deve essere autorizzato ([Passo 3](../SettingUpAaps/BrowserBuildGoogleDrive.md)): l'app compilata viene salvata lì, come in una build normale.

## Avvia il workflow

1. Nel tuo fork GitHub di AndroidAPS apri **Actions**.
2. Espandi **All workflows** e seleziona **Cherry Pick CI (Pre-release Feature Backport)**.
3. Tocca **Run workflow** e compila:

   ![aaps_cherry-pick_ci](../images/Building-the-App/CI/aaps_cherry_pick_ci.png)

   - **Use workflow from**: il branch a cui aggiungere i commit, di solito `master`.
   - **Upstream repository**: il repository da cui arrivano i commit. Lascia `nightscout/AndroidAPS`, a meno che lo sviluppatore non ti abbia detto altro.
   - **Commit hash(es) to cherry-pick**: l'hash (o gli hash) che ti hanno dato, separati da spazi.
   - **Select Build Variant**: vedi le [varianti](#browserbuild-variant) (di solito `fullRelease`).
4. Tocca **Run workflow** (esegui workflow). Quando ha finito, l'app è nel tuo Google Drive, come dopo una [build normale](../SettingUpAaps/BrowserBuildAPK.md).
