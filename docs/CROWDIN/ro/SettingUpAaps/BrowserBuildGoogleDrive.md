(aaps-ci-google-drive-auth)=

# Construirea în browser – Pasul 3: Autorizați Google Drive

```{note}
Acesta este **Pasul 3** din [Construirea în browser](BrowserBuild.md). Mai întâi parcurgeți [Pasul 2 – Creați keystore-ul de semnare](BrowserBuildKeystore.md).
```

```{warning}
Indiferent ce set de instrucțiuni ați urmat înainte (Opțiunea 1 sau Opțiunea 2), TREBUIE să adăugați autorizarea Google Drive pentru a folosi cu succes construirea în browser.
```

Notă: Dacă ați urmat deja această parte în videoclip, puteți trece direct la [Pasul 4 – Construiți APK-ul](BrowserBuildAPK.md).

```{warning}
Dacă autorizarea Google nu pornește sau pagina de pregătire dă eroare, închideți pagina de pregătire, deschideți din nou `aaps-ci-preparation.html` în același mod ca la Pasul 2 și reluați acest pas. Consultați [depanarea](#aaps-ci-preparation-web).
```

Reveniți la fila paginii de pregătire.

Derulați în jos până la secțiunea Google Drive Auth și apăsați Start Auth.

![](../images/Building-the-App/CI/BrowserBuildStep44.png)

Selectați contul dumneavoastră Google.

![](../images/Building-the-App/CI/BrowserBuildGAUTH1.png)

Derulați în jos și acceptați accesul. Pagina web are nevoie de acesta pentru a obține cheia de autentificare Google Drive.

Apăsați Continue.

![](../images/Building-the-App/CI/BrowserBuildGAUTH2.png)

Câmpul `GDRIVE_OAUTH2` se va completa. Apăsați butonul Copy de sus.

![](../images/Building-the-App/CI/BrowserBuildGAUTH3.png)

Reveniți la fila GitHub.

Derulați în jos până la Repository secrets și apăsați New repository secret.

Dacă ați urmat Opțiunea 1, ar trebui să vedeți aceasta:

![](../images/Building-the-App/CI/BrowserBuildGAUTH4.png)

Dacă ați urmat Opțiunea 2, vor fi mai multe chei:

![](../images/Building-the-App/CI/BrowserBuildGAUTH4b.png)

În câmpul Name, lipiți textul pe care tocmai l-ați copiat. Apăsați lung pe caseta de text pentru a afișa meniul de lipire.

![](../images/Building-the-App/CI/BrowserBuildGAUTH5.png)

Treceți la fila paginii de pregătire.

Apăsați al doilea buton Copy.

![](../images/Building-the-App/CI/BrowserBuildGAUTH6.png)

Reveniți la fila GitHub.

1. În câmpul Secret, lipiți textul pe care tocmai l-ați copiat. Apăsați lung pe caseta de text pentru a afișa meniul de lipire.

2. Apăsați Add secret.

![](../images/Building-the-App/CI/BrowserBuildGAUTH7.png)

Acum ar trebui să aveți fie două (opțiunea 1), fie cinci (opțiunea 2) intrări de tip secret.

![](../images/Building-the-App/CI/BrowserBuildGAUTH8.png)

De acum, GitHub va putea salva fișierul apk AAPS în Google Drive-ul dumneavoastră, după ce acesta este construit.

----

**Următorul pas: [Pasul 4 – Construiți APK-ul](BrowserBuildAPK.md) →**
