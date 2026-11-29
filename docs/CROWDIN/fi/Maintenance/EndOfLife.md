# Tuen päättyminen (End of life)

Vaikka nykyinen AAPS-järjestelmäsi toimisi juuri niin kuin haluat, päivittäminen kannattaa silti, koska uudet versiot tuovat turvallisuuskorjauksia ja virheiden korjauksia, joita et ehkä huomaa ennen kuin niillä on merkitystä, säilyttävät yhteensopivuuden uusien puhelinkäyttöjärjestelmien, CGM-sovellusten, pumppujen laiteohjelmistojen ja Nightscoutin muutosten kanssa, tuovat algoritmiparannuksia ja ominaisuuksia, jotka laajempi yhteisö on testannut, ja varmistavat, että käytät versiota, jota tuetaan edelleen ja jonka vianmäärityksessä muut voivat oikeasti auttaa sinua. Joillakin aiemmilla AAPS-versioilla ei tarkoituksella ole vanhenemispäivää, jotta ne toimisivat edelleen vanhemmissa Android-versioissa. Siksi se, ettei vanhenemisvaroitusta tule, ei tarkoita, että versiosi olisi yhä ajan tasalla tai tuettu.

Jokaisella AAPS-versiolla voi olla päättymispäivä. Tämän päivämäärän jälkeen AAPS voi [rajoittaa loopia](#version-enforcement). AAPS varoittaa sinua ennen kuin versio vanhenee. Suunnittele päivitys ennen päättymispäivää ja noudata [päivitysohjetta](UpdateToNewVersion.md).

## Näin käytät tätä sivua

1. Avaa AAPS:ssä vasemmasta yläkulmasta **valikko** (☰) ja valitse **Tietoja**. Näet siellä AAPS-versiosi.
2. Etsi sama versio alla olevasta ensimmäisestä taulukosta. Lue päättymispäivä sen vierestä. Päivämäärät on kirjoitettu muodossa **vuosi-kuukausi-päivä**. Esimerkiksi `2026-10-30` tarkoittaa 30.10.2026.
3. Lue [julkaisutiedot](ReleaseNotes.md) ja [päivitysohje](UpdateToNewVersion.md) ennen kuin päivität. Käytettävissä oleva versio riippuu myös puhelimesi Android-versiosta.

Taulukossa ei ole päättymispäivää jokaiselle AAPS-versiolle. Jos versiosi puuttuu, sen päättymispäivää ei ehkä ole vielä asetettu. Tämä ei tarkoita, että sitä tuetaan ikuisesti.

## AAPS-versioiden päättymispäivät

<div id="aaps-eol-status" role="status" aria-live="polite">Ladataan AAPS-versiotietoja…</div>
<noscript>
  Ota JavaScript käyttöön, jotta näet taulukot.
</noscript>

<div id="aaps-eol-versions" class="wy-table-responsive" hidden>
  <table>
    <thead><tr><th scope="col">AAPS-versio</th><th scope="col">Päättymispäivä</th></tr></thead>
    <tbody></tbody>
  </table>
</div>

## Androidin API-tasot

Android antaa jokaiselle järjestelmäversiolle **API-tason**, joka on sovellusten käyttämä numero. Esimerkiksi API-taso 30 on Android 11. Alla oleva taulukko käyttää AAPS-versiotietojen API-tasoja. Kunkin rivin AAPS-versio on se arvo, joka on ilmoitettu näytetylle API-tasolle. Tämä ei ole täydellinen luettelo versioista, jotka voit asentaa.

Kun valitset puhelimellesi AAPS-versiota, käytä [julkaisutietojen Android-versio-ohjeita](#maintenance-android-version-aaps-version).

<div id="aaps-eol-android" class="wy-table-responsive" hidden>
  <table>
    <thead><tr><th scope="col">Androidin API-taso</th><th scope="col">Ilmoitettu AAPS-versio</th></tr></thead>
    <tbody></tbody>
  </table>
</div>

```{raw} html

<script>
document.addEventListener('DOMContentLoaded', async () => {
  const status = document.getElementById('aaps-eol-status');
  if (!status) return;

  function showRows(id, rows) {
    const container = document.getElementById(id);
    const body = container.querySelector('tbody');
    for (const values of rows) {
      const row = body.insertRow();
      for (const value of values) row.insertCell().textContent = value;
    }
    container.hidden = rows.length === 0;
  }

  try {
    const response = await fetch('https://raw.githubusercontent.com/nightscout/AndroidAPS/refs/heads/versions/definition.json');
    if (!response.ok) throw new Error(`HTTP ${response.status}`);
    const data = await response.json();
    if (!Array.isArray(data)) throw new Error('Invalid version data');

    const versions = data.filter(entry =>
      entry && typeof entry.version === 'string' &&
      typeof entry.endDate === 'string' && /^\d{4}-\d{2}-\d{2}$/.test(entry.endDate)
    ).sort((a, b) => b.version.localeCompare(a.version, undefined, { numeric: true }));
    const android = data.filter(entry =>
      entry && Number.isInteger(entry.minAndroid) && Number.isInteger(entry.maxAndroid) &&
      typeof entry.supported === 'string' && entry.supported
    ).sort((a, b) => b.minAndroid - a.minAndroid);
    if (!versions.length && !android.length) throw new Error('No version data');

    // Merge neighbouring versions that share an end date and the same x.y.z prefix
    // (for example 3.2.0.0 to 3.2.0.3) into a single row.
    const groups = [];
    for (const entry of versions.slice().reverse()) {
      const prefix = entry.version.split('.').slice(0, 3).join('.');
      const last = groups[groups.length - 1];
      if (last && last.endDate === entry.endDate && last.prefix === prefix) {
        last.versions.push(entry.version);
      } else {
        groups.push({ prefix, endDate: entry.endDate, versions: [entry.version] });
      }
    }
    const label = list => list.length === 1 ? list[0]
      : list.length === 2 ? `${list[0]} ja ${list[1]}`
      : `${list[0]}–${list[list.length - 1]}`;
    showRows('aaps-eol-versions', groups.reverse().map(g => [label(g.versions), g.endDate]));
    showRows('aaps-eol-android', android.map(entry => [
      entry.minAndroid === entry.maxAndroid
        ? String(entry.minAndroid) : `${entry.minAndroid}–${entry.maxAndroid}`,
      entry.supported
    ]));
    status.remove();
  } catch {
    status.textContent = 'AAPS-versiotietoja ei voitu ladata. Yritä myöhemmin uudelleen.';
  }
});
</script>
```
