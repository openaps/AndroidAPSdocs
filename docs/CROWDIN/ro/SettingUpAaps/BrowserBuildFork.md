(github-fork)=

# Construire în browser – Pasul 1: Crearea fork-ului GitHub

```{note}
Acesta este **Pasul 1** din [Construire în browser](BrowserBuild.md).
```

Va trebui să salvați în GitHub, ca secrete, cheia Android Java personală și informațiile Google Drive (vă explicăm mai târziu cum).

Deoarece acest lucru nu se poate face în depozitul public al AndroidAPS, trebuie să faceți propria copie personală a codului sursă (numită fork).

## Cont GitHub

Dacă nu aveți încă un cont GitHub, trebuie să [creați un cont GitHub](https://github.com/signup).  
Vă puteți înregistra cu adresa de e-mail sau cu Google. Urmați procesul de înregistrare și de verificare.

Când aveți un cont, [conectați-vă la GitHub](https://github.com/login).

## Crearea fork-ului AndroidAPS

Deschideți depozitul oficial AndroidAPS folosind [acest link](https://github.com/nightscout/AndroidAPS).

Apăsați pictograma fork. Aceasta va crea o copie în contul dumneavoastră.

![fork_aaps](../images/Building-the-App/CI/ForkAAPS.png)

Derulați în jos ecranul următor și apăsați **Create Fork** (creare fork).

![fork_aaps_confirm](../images/Building-the-App/CI/ForkAAPS2.png)

*Notă: puteți **debifa** „Copy the master branch only” (copiați numai ramura master) dacă veți vrea să construiți versiuni pentru dezvoltatori sau versiuni personalizate.*

![fork_aaps_main](../images/Building-the-App/CI/ForkAAPS3.png)

```{note}
Nu puteți face fork și vedeți acest mesaj?<br/><br/>
**`No available destinations to fork this repository.`**<br/><br/>
![Fork existent](../images/Building-the-App/CI/ForkAAPS3b.png)<br/><br/>
Înseamnă că aveți deja un fork al AndroidAPS.<br/>
Asigurați-vă că este actualizat și continuați cu pașii de pregătire.
```

```{warning}
**Nu ștergeți niciodată fork-ul fără să fi făcut o copie de rezervă a secretelor dumneavoastră!**
```

GitHub afișează acum copia dumneavoastră personală a AndroidAPS. Lăsați această filă a browserului deschisă.

![forked_aaps](../images/Building-the-App/CI/ForkAAPS4.png)

----

**Următorul pas: [Pasul 2 – Crearea keystore-ului de semnare](BrowserBuildKeystore.md) →**
