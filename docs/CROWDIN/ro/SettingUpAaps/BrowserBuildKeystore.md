(aaps-ci-preparation)=

# Construirea în browser – Pasul 2: Creați keystore-ul de semnare

```{note}
Acesta este **Pasul 2** din [Construirea în browser](BrowserBuild.md). Mai întâi parcurgeți [Pasul 1 – Creați fork-ul GitHub](BrowserBuildFork.md).
```

AAPS trebuie semnat cu chei private păstrate într-un **Java KeyStore (JKS)**. Aceasta este cea mai importantă decizie din tot procesul, deoarece determină dacă veți putea **actualiza** AAPS mai târziu fără a-l reinstala.

```{note}
În pașii următori veți stoca informații private (keystore-ul dumneavoastră și, mai târziu, accesul la Google Drive) în GitHub, sub formă de **secrete**. Un secret este pur și simplu o valoare criptată pe care o poate citi doar construirea dumneavoastră – nimeni altcineva, nici măcar cei care vă văd fork-ul, nu o poate vedea. Astfel construirea rămâne a dumneavoastră.
```

## Alegeți strategia pentru keystore

Citiți ambele opțiuni și alegeți-o pe cea care se potrivește situației dumneavoastră.

### Opțiunea 1 – Generați un keystore nou (utilizatori noi)

Alegeți această opțiune dacă **oricare** dintre următoarele este adevărată:

- Este **prima dată** când construiți AAPS.
- Nu aveți un keystore dintr-o construire anterioară cu Android Studio (pe computer).
- Ați uitat parola sau aliasul keystore-ului.

```{warning}
Construirea AAPS cu **Opțiunea 1** creează un keystore complet nou, deci **nu vă va permite să actualizați direct AAPS-ul existent**. Pentru a trece la această construire nouă, trebuie să exportați setările, să dezinstalați vechiul AAPS, să instalați noul AAPS și să importați din nou setările. Urmați pașii din [Reinstalarea AAPS cu un keystore nou](#reinstall-aaps).
```

**→ [Continuați cu Opțiunea 1 – Generați un keystore nou](BrowserBuildO1.md)**

### Opțiunea 2 – Încărcați keystore-ul existent (utilizatori existenți / din trecut)

Alegeți această opțiune dacă **aveți deja** keystore-ul `.jks` folosit la o construire anterioară a AAPS de pe un computer, în Android Studio, **și** cunoașteți parola și aliasul acestuia (de obicei `key0`).

Astfel instalarea dumneavoastră actuală de AAPS poate fi actualizată: următoarele actualizări vor folosi același keystore.

**→ [Continuați cu Opțiunea 2 – Încărcați keystore-ul existent](BrowserBuildO2.md)**

----

```{note}
Pe pagina următoare vă veți alege dispozitivul (computer sau iPhone). Pagina fiecărui dispozitiv vă ghidează apoi, în modul potrivit pentru acel dispozitiv, la descărcarea și deschiderea fișierului de pregătire și la crearea keystore-ului. Aplicația AAPS construită va fi salvată în Google Drive-ul dumneavoastră.
```

**Următorul pas: alegeți mai sus [Opțiunea 1](BrowserBuildO1.md) sau [Opțiunea 2](BrowserBuildO2.md), apoi urmați pagina pentru dispozitivul dumneavoastră.**

----

(ci-keystore-export)=

## Exportați keystore-ul (opțional)

Dacă doriți să exportați keystore-ul stocat, folosiți această metodă.

Acest script va exporta informațiile keystore-ului configurat anterior (din Opțiunea 1 sau Opțiunea 2) ca fișier ZIP protejat cu parolă, în directorul `/AAPS/KeyStore` din Google Drive.

```{warning}
Înainte de a folosi această metodă de export, asigurați-vă că ați finalizat setările pentru keystore și Google Drive.
```

### Pași:

1. **Adăugați secretul pentru parola ZIP:**
   - Mergeți la **Settings** → **Secrets and variables** → **Actions** din depozitul dumneavoastră
   - Apăsați **New repository secret**
   - În câmpul **Name** introduceți: `ZIP_PASSWORD`
   - În câmpul **Secret** introduceți parola dorită pentru criptarea ZIP
   - Folosiți pentru parolă doar litere și cifre englezești (fără simboluri speciale)
   - Apăsați **Add secret**

   ![aaps_ci_zip_password.png](../images/Building-the-App/CI/aaps_ci_zip_password.png)

2. **Rulați fluxul de export (workflow):**
   - Mergeți la fila **Actions** din depozitul dumneavoastră
   - Selectați **CI Keystore Export**
   - Apăsați **Run workflow**
   - Fișierul ZIP cu keystore-ul exportat va fi salvat în Google Drive

   ![aaps_ci_keystore_export.png](../images/Building-the-App/CI/aaps_ci_keystore_export.png)

   ![aaps_ci_keystore_export_run.png](../images/Building-the-App/CI/aaps_ci_keystore_export_run.png)

```{toctree}
:hidden:

Opțiunea 1 – Generați un keystore nou <BrowserBuildO1.md>
Opțiunea 2 – Încărcați keystore-ul existent <BrowserBuildO2.md>
```
