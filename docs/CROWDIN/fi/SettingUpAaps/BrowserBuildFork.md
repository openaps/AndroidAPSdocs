(github-fork)=

# Selainrakennus – vaihe 1: Luo GitHub-fork

```{note}
Tämä on [selainrakennuksen](BrowserBuild.md) **vaihe 1**.
```

Sinun on tallennettava henkilökohtainen Android Java -avaimesi ja Google Driven tiedot GitHubiin secreteinä (selitämme myöhemmin, miten).

Koska tätä ei voi tehdä AndroidAPS:n julkisessa repositoriossa, sinun on tehtävä lähdekoodista oma kopio (fork).

## GitHub-tili

Jos sinulla ei vielä ole GitHub-tiliä, [luo GitHub-tili](https://github.com/signup).  
Voit rekisteröityä sähköpostiosoitteellasi tai Google-tilillä. Seuraa rekisteröinti- ja vahvistusohjeita.

Kun sinulla on tili, [kirjaudu GitHubiin](https://github.com/login).

## AndroidAPS:n forkkaaminen

Avaa virallinen AndroidAPS-repositorio [tästä linkistä](https://github.com/nightscout/AndroidAPS).

Napauta fork-kuvaketta. Tämä luo kopion omalle tilillesi.

![fork_aaps](../images/Building-the-App/CI/ForkAAPS.png)

Vieritä seuraavassa näkymässä alas ja napauta **Create Fork**.

![fork_aaps_confirm](../images/Building-the-App/CI/ForkAAPS2.png)

*Huomaa: voit **poistaa valinnan** kohdasta ”Copy the master branch only”, jos haluat rakentaa kehittäjäversioita tai muokattuja versioita.*

![fork_aaps_main](../images/Building-the-App/CI/ForkAAPS3.png)

```{note}
Etkö voi forkata, ja näet tämän?<br/><br/>
**`No available destinations to fork this repository.`**<br/><br/>
![Already forked](../images/Building-the-App/CI/ForkAAPS3b.png)<br/><br/>
Tämä tarkoittaa, että sinulla on jo AndroidAPS:n fork.<br/>
Varmista, että se on ajan tasalla, ja jatka valmisteluvaiheisiin.
```

```{warning}
**Älä koskaan poista forkkiasi ottamatta ensin varmuuskopiota secreteistäsi!**
```

GitHub näyttää nyt oman AndroidAPS-kopiosi. Jätä tämä selaimen välilehti auki.

![forked_aaps](../images/Building-the-App/CI/ForkAAPS4.png)

----

**Seuraavaksi: [Vaihe 2 – Luo allekirjoitus-keystore](BrowserBuildKeystore.md) →**
