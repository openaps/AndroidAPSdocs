(reinstall-aaps)=
# AAPS:n uudelleenasennus (uusi keystore)

Jokainen **AAPS**-apk on allekirjoitettu **keystorella**. Päivitys asentuu nykyisen **AAPS**:n päälle vain, jos se on allekirjoitettu **samalla keystorella**: silloin kaikki asetuksesi ja tietosi säilyvät. Siksi keystore ja sen salasana kannattaa säilyttää turvallisessa paikassa.

Jos yrität asentaa apk:n, joka on allekirjoitettu eri keystorella kuin aiemmin, saat virheilmoituksen, jonka mukaan asennus epäonnistui!

(reinstall-aaps-when)=
## Milloin uudelleenasennus on tarpeen?

Sinun on poistettava **AAPS** ja asennettava se uudelleen, kun uusi apk on allekirjoitettu eri keystorella, esimerkiksi kun:

- Et löydä vanhaa keystoreasi tai sen salasanaa.
- Olet luonut uuden keystoren, esimerkiksi [selainrakennuksen vaihtoehdolla 1](../SettingUpAaps/BrowserBuildKeystore.md) tai [AAPS Builderin](../SettingUpAaps/BrowserBuildAapsBuilder.md) toiminnolla **Create a new key**.
- Rakennat sovelluksen uudella tietokoneella etkä ole kopioinut keystorea siihen.

Jos sinulla on vielä keystoresi, et tarvitse tätä sivua: käytä sitä uudelleen ja [päivitä **AAPS**](../Maintenance/UpdateToNewVersion.md) nykyisen asennuksen päälle.

(reinstall-aaps-before)=
## Ennen kuin aloitat

- **AAPS**:n poistaminen poistaa kaikki sen asetukset, [tehtäväsi](../SettingUpAaps/CompletingTheObjectives.md) ja nykyisen pumppuyhteyden. Saat ne takaisin tuomalla **asetustiedostosi**, joten varmista, että sinulla on tuore asetustiedosto.
- Asetustiedosto ei sisällä hoito- ja glukoosihistoriaasi. Jos lähetät tietoja [Nightscoutiin](../SettingUpAaps/SettingUpTheReportingServer.md), voit ladata ne takaisin uudelleenasennuksen jälkeen (vaihe 8).
- Tarvitset [**pääsalasanasi**](#Preferences-master-password): asetustiedosto on salattu sillä. Unohtuneen pääsalasanan nollaaminen ei auta tässä: asetustiedoston voi tuoda vain sillä salasanalla, jolla se on viety (katso [Miten pääsalasanan voi nollata?](#FAQ-reset-master-password)).
- **Omnipodin ja Medtrumin käyttäjät:** lue ensin kohta [Letkuttomat pumput](#ExportImportSettings-tubeless-pumps). Asetustiedostosi on pitänyt viedä sen podin tai patchin aikana, joka sinulla on nyt käytössä.
- [Määritä tarvittaessa CGM:n tai verensokerilähteen vastaanotin](../Getting-Started/CompatiblesCgms.md) ennen kuin aloitat.

(reinstall-aaps-steps)=
## Vaiheet

Kuvissa siirrytään **AAPS** 3.4:stä (vaiheet 1–3) **AAPS** 4:ään (vaiheet 6–8). Muut versiot näyttävät hieman erilaisilta.

(reinstall-aaps-export)=
### 1. Vie asetuksesi

Vie asetuksesi puhelimeesi tällä hetkellä asennetulla **AAPS**:llä. Lisätietoja on kohdassa [Asetusten vienti](#ExportImportSettings-Settings-Export).

**AAPS** 3.4:ssä: avaa **Ylläpito** ja napauta **Export options**. Valitse kohdassa **User Settings** **Local Storage** ja napauta **OK**.

*Huomautus: voit käyttää myös [Cloud Storage](#preferences-maintenance-cloud) -tallennusta varmuuskopiona: se on hyvä ajatus, mutta pidä Local Storage käytössä, jotta saat asetukset palautettua nopeasti.*

![Export options, jossa User Settings -asetuksena on Local Storage](../images/ReinstallAaps/reinstall_export_options_local.png)

Painikkeessa lukee nyt **Export settings (local)**. Napauta sitä.

![Ylläpito-näkymä ja Vie asetukset (Paikallinen) -painike](../images/ReinstallAaps/reinstall_export_settings_local.png)

**AAPS** näyttää luotavan tiedoston nimen. Napauta **OK**, kirjoita pääsalasanasi ja napauta **OK**.

![Asetusten viennin vahvistus ja tiedoston nimi](../images/ReinstallAaps/reinstall_export_confirm.png)

**AAPS** 4:ssä: avaa **Ylläpito**, valitse **Vie asetukset** -kohdan vierestä **Paikallinen** ja napauta **Vie asetukset**.

(reinstall-aaps-copy)=
### 2. Kopioi asetustiedosto pois puhelimesta

Tiedosto on [**AAPS**-hakemistosi](#SetupWizard-StoragePermission) **preferences**-kansiossa, ja sen nimi on muotoa `2026-10-13_222735_full.json`. Kopioi tai lähetä se ulkoiseen sijaintiin (esim. tietokoneellesi tai pilvitallennuspalveluun...). Tiedosto jää yleensä puhelimeen sovelluksen poistamisen jälkeen, mutta pidä varmuuden vuoksi kopio myös muualla.

(reinstall-aaps-nightscout-before)=
### 3. Synkronoi Nightscoutin kanssa

Tämä vaihe ei ole pakollinen, mutta sitä suositellaan, jos käytät [DynISF](#Open-APS-features-DynamicISF):ää: voit jatkaa suoraan nykyisillä asetuksilla sen sijaan, että odottaisit 5 päivää, että lisäosan tarvitsemat tiedot kertyvät. NSClient V3:n on oltava [käytössä ja määritetty](../SettingUpAaps/SettingUpTheReportingServer.md).

Varmista ennen poistamista, että kaikki tietosi ovat Nightscoutissa.

Avaa **NSClient**, napauta näytön alareunan **Täysi synkronointi** -painiketta ja sitten **OK**.

![NSClient-näkymä ja Full synchronization -painike](../images/ReinstallAaps/reinstall_ns_fullsync_menu_before.png)

*Huomautus: tarvittava aika riippuu Nightscoutin palveluntarjoajasta.*

![Full synchronization -vahvistus](../images/ReinstallAaps/reinstall_ns_fullsync_confirm.png)

Sen jälkeen **AAPS** tarjoutuu siivoamaan tietokantansa. **OK** poistaa puhelimesta yli 3 kuukautta vanhat tiedot, mikä nopeuttaa synkronointia huomattavasti. **Peruuta** synkronoi siivoamatta. Puhelimen tietokanta poistetaan joka tapauksessa, kun poistat sovelluksen, joten kumpikin vaihtoehto käy.

![Kysymys tietokannan siivoamisesta](../images/ReinstallAaps/reinstall_ns_fullsync_cleanup.png)

Anna **AAPS**:n olla käynnissä, kunnes synkronointi on valmis.

(reinstall-aaps-build)=
### 4. Rakenna uusi apk

[Rakenna](../SettingUpAaps/BuildingAaps.md) uusi allekirjoitettu apk uudella keystorellasi ja siirrä se puhelimeesi.

(reinstall-aaps-uninstall)=
### 5. Poista AAPS

Napauta puhelimesi kohdassa **Asetukset** > **Sovellukset** > **AAPS** **Poista asennus** ja vahvista valitsemalla **OK**.

![AAPS:n sovelluksen tiedot ja Poista asennus -painike](../images/ReinstallAaps/reinstall_uninstall_appinfo.png)

(reinstall-aaps-install)=
### 6. Asenna ja käynnistä uusi AAPS

[Asenna](../SettingUpAaps/TransferringAndInstallingAaps.md) uusi apk ja käynnistä **AAPS**. [Ohjattu käyttöönotto](../SettingUpAaps/SetupWizard.md) pyytää **AAPS**:n tarvitsemat käyttöoikeudet: napauta jokaisen kohdalla **Myönnä**. Samalla [akun optimointi](#setup-wizard-bluetooth-battery-optimisation) kytkeytyy taas pois.

![Ohjatun käyttöönoton Permissions Required -luettelo](../images/ReinstallAaps/reinstall_permissions.png)

Valitse kohtaan **AAPS-kansio** sama **AAPS**-kansio kuin aiemmin (se, jossa on **preferences**-kansio), napauta **Käytä tätä kansiota** ja **Salli**.

![Olemassa olevan AAPS-kansion valitseminen](../images/ReinstallAaps/reinstall_aaps_directory.png)

Kun **AAPS** löytää viedyt asetuksesi, ohjattu käyttöönotto näyttää [Tallennettuja asetuksia löytyi](#setup-wizard-import-settings) -näkymän, jossa voit tuoda ne. Voit myös sulkea ohjatun toiminnon ja tuoda asetukset **Ylläpito**-näkymästä alla kuvatulla tavalla.

(reinstall-aaps-import)=
### 7. Tuo asetuksesi

Jos asetustiedosto ei ole enää puhelimessasi, kopioi se takaisin **AAPS**-hakemistosi **preferences**-kansioon.

Avaa valikko (☰) > **Ylläpito**, valitse **Tuo asetukset** -kohdan vierestä **Paikallinen** ja napauta **Tuo asetukset**.

![Ylläpito-näkymä ja Tuo asetukset](../images/ReinstallAaps/reinstall_maintenance_import.png)

Luettelossa näkyy jokaisen tiedoston **AAPS**-versio ja ikä. Valitse tiedosto, jonka veit vaiheessa 1.

![Luettelo tuotavista asetustiedostoista](../images/ReinstallAaps/reinstall_import_file_list.png)

Uuteen **AAPS**:ään ei tarvitse ensin asettaa pääsalasanaa. Kirjoita kenttään **Salauksen purkamisen salasana** pääsalasana, jota käytit viennissä, ja napauta **Pura salaus**. Ilmoitus **Tiedosto salattiin eri salasanalla** on odotettu: uusi **AAPS** ei vielä tunne salasanaasi. Tuonti palauttaa sen muiden asetustesi mukana.

![Asetustiedoston salauksen purkusalasana](../images/ReinstallAaps/reinstall_import_password.png)

Valitse **Korvaa myös pumpun asetukset**: ilman sitä pumppuasi ja sen asetuksia ei palauteta. Omnipodin ja Medtrumin käyttäjät: valitse se vain, jos tiedosto on viety nykyisen podin tai patchin aikana (katso [Letkuttomat pumput](#ExportImportSettings-tubeless-pumps)).

![Korvaa myös pumpun asetukset valittuna](../images/ReinstallAaps/reinstall_import_replace_pump.png)

Napauta **Tuo**, sitten **OK** ottaaksesi asetukset käyttöön ja vielä **OK** ilmoituksessa **Asetukset otettu käyttöön**.

![Tuotujen asetusten käyttöönoton vahvistus](../images/ReinstallAaps/reinstall_import_apply.png)

(reinstall-aaps-nightscout-after)=
### 8. Hae historiasi takaisin Nightscoutista

Avaa valikko (☰) > [**Kokoonpano**](../SettingUpAaps/ChangeAapsConfiguration.md) > **Viestintä** ja napauta **NSClientV3**-kohdan alla **Avaa lisäosa**. Tarkista, että tilana näkyy **Yhdistetty**. Jos ei näy, katso [NSClientin vianmääritys](TroubleshootingNsClient.md).

![Viestintä-näkymä ja NSClientV3:n Avaa lisäosa -painike](../images/ReinstallAaps/reinstall_ns_open_plugin.png)

Napauta näytön alareunan **Täysi synkronointi** -painiketta ja **OK**. Tietokanta on uusi, joten voit vastata siivouskysymykseen kummin päin tahansa.

![NSClientV3-näkymä ja Täysi synkronointi -painike](../images/ReinstallAaps/reinstall_ns_fullsync_menu_after.png)

**AAPS** lataa tietosi Nightscoutista. Kun lataus on valmis, lokissa näkyy **Full sync finished**.

Täysi synkronointi ottaa vain tiedot, jotka **AAPS**-master on kirjoittanut Nightscoutiin. Jos lokissa lukee ”*No records of an AAPS master found, only food is taken*” (AAPS-masterin tietoja ei löytynyt, vain ruoka otetaan), katso [Täysi synkronointi ei lataa mitään tai lataa vain ruoan](#troubleshooting-nsclient-full-sync-nothing).

![NSClientV3-loki ja Full sync finished](../images/ReinstallAaps/reinstall_ns_fullsync_finished.png)

(reinstall-aaps-check)=
### 9. Tarkista ja jatka loopin käyttöä

Tarkista, että pumppusi on yhdistetty ja CGM-arvot tulevat perille, ja jatka sitten loopin käyttöä.

(reinstall-aaps-afterwards)=
## Jälkikäteen

Käytä tästä lähtien aina uutta keystoreasi ja säilytä se salasanoineen turvallisessa paikassa muualla kuin puhelimessasi. Katso [Varmuuskopioiden luominen](../Maintenance/ExportImportSettings.md).
