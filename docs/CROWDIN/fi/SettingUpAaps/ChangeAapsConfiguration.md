# Making changes to your AAPS configuration

Kun olet käynyt läpi **[ohjatun käyttöönoton](../SettingUpAaps/SetupWizard.md)**, sinun ei tarvitse ajaa koko ohjattua toimintoa uudelleen, jos haluat muuttaa vain osaa **AAPS**:n kokoonpanosta.

There are three routes to change **AAPS**' configuration. As to which route you take, it is simply a matter of convenience or personal preference, as each route leads to the same settings.

These are as follows:

1. **Kokoonpano**-näkymä,
2. **Asetukset**-näkymä tai
3. lisäosan **Asetukset**, joka avataan sen kategoriasta **Kokoonpano**-näkymässä.

Here we explain which option is most convenient for each situation:

## Configuration

Avaa päänäkymän vasemman yläkulman **valikko** (☰) ja valitse **Kokoonpano**:

![Kokoonpano avataan vasemman yläkulman valikosta](../images/v4/Configuration/configuration_menu.png)

**Kokoonpano**-näkymässä **valitaan, mitkä lisäosat ovat käytössä** – CGM, pumppu, APS-algoritmi, herkkyyden tunnistus, synkronointi ja muut, kategorioittain ryhmiteltyinä. Se on sama näkymä, jonka ohjattu käyttöönotto määritti puolestasi.

Kokoonpano-näkymän ohjeet löytyvät [täältä](../SettingUpAaps/ConfigBuilder.md).

## Settings

Napauta päänäkymän oikean yläkulman **Asetukset**-kuvaketta (ratas). This opens the settings of **all enabled plugins in a single place**, grouped into expandable sections:

![Asetukset-näkymä laajennettavine osioineen](../images/v4/Configuration/settings_overview.png)

This is a good route if you are not really sure where to look for a configuration option, but it can be a bit tedious if you know you want to change the configuration for just one specific plugin.

The documentation of the settings is available [here](../SettingUpAaps/Preferences.md).

## Lisäosan asetukset

Avaa **Kokoonpano**-näkymässä kategoria ja napauta ”**Asetukset**” käytössä olevan lisäosan alla. You are taken directly to the settings of **that plugin only**:

![Asetukset ja Avaa lisäosa käytössä olevan lisäosan alla](../images/v4/Configuration/configuration_open_plugin.png)

Tämä on hyvä reitti esimerkiksi silloin, kun tiedät haluavasi muuttaa pumppusi asetuksia: avaa **Kokoonpano → Pumppu** ja napauta sitten ”**Asetukset**” valitun pumpun alla.

Tämä on ”oikotie” samoihin asetuksiin, jotka näkyvät yleisessä **Asetukset**-näkymässä.
