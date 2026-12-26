# Sfârșitul duratei de viață

Chiar dacă sistemul dumneavoastră AAPS actual funcționează exact așa cum doriți, actualizarea merită, deoarece versiunile noi aduc remedieri de siguranță și corecții de erori pe care s-ar putea să nu le observați până când contează, mențin compatibilitatea cu versiunile noi de sistem de operare ale telefonului, cu aplicațiile CGM, cu firmware-ul pompelor și cu modificările Nightscout, adaugă îmbunătățiri ale algoritmului și funcții testate de comunitatea largă și vă asigură că rămâneți pe o versiune care este încă acceptată și la depanarea căreia vă pot ajuta și alții. Unele versiuni AAPS anterioare nu au în mod deliberat o dată de expirare, pentru a putea funcționa în continuare pe versiuni Android mai vechi, deci lipsa unui avertisment de expirare nu înseamnă că versiunea dumneavoastră este actualizată sau acceptată.

Fiecare versiune AAPS poate avea o dată de încheiere. După această dată, AAPS poate [limita bucla](#version-enforcement). AAPS vă avertizează înainte ca o versiune să expire. Planificați actualizarea înainte de data de încheiere și urmați [ghidul de actualizare](UpdateToNewVersion.md).

## Cum se folosește această pagină

1. În AAPS, deschideți **meniul** (☰) din stânga sus și alegeți **Despre**. Acolo veți vedea versiunea dumneavoastră AAPS.
2. Găsiți aceeași versiune în primul tabel de mai jos. Citiți data de încheiere de lângă ea. Datele sunt scrise în formatul **an-lună-zi**. De exemplu, `2026-10-30` înseamnă 30 octombrie 2026.
3. Consultați [Note de lansare](ReleaseNotes.md) și [ghidul de actualizare](UpdateToNewVersion.md) înainte de a actualiza. Versiunea pe care o puteți folosi depinde și de versiunea Android a telefonului dumneavoastră.

Tabelul nu arată o dată de încheiere pentru fiecare versiune AAPS. Dacă versiunea dumneavoastră lipsește, este posibil ca data ei de încheiere să nu fi fost stabilită încă. Aceasta nu înseamnă că va fi acceptată pentru totdeauna.

## Datele de încheiere ale versiunilor AAPS

<div id="aaps-eol-status" role="status" aria-live="polite">Se încarcă datele versiunilor AAPS…</div>
<noscript>
  Activați JavaScript pentru a vedea tabelele.
</noscript>

<div id="aaps-eol-versions" class="wy-table-responsive" hidden>
  <table>
    <thead><tr><th scope="col">Versiunea AAPS</th><th scope="col">Data de încheiere</th></tr></thead>
    <tbody></tbody>
  </table>
</div>

## Nivelurile API Android

Android atribuie fiecărei versiuni de sistem un **nivel API**, adică un număr folosit de aplicații. De exemplu, nivelul API 30 este Android 11. Tabelul de mai jos folosește nivelurile API din datele versiunilor AAPS. Versiunea AAPS din fiecare rând este valoarea listată pentru nivelul API afișat. Aceasta nu este o listă completă a versiunilor pe care le puteți instala.

Pentru a alege o versiune AAPS potrivită telefonului dumneavoastră, folosiți [indicațiile despre versiunea Android din Notele de lansare](#maintenance-android-version-aaps-version).

<div id="aaps-eol-android" class="wy-table-responsive" hidden>
  <table>
    <thead><tr><th scope="col">Nivelul API Android</th><th scope="col">Versiunea AAPS listată</th></tr></thead>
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
      : list.length === 2 ? `${list[0]} and ${list[1]}`
      : `${list[0]} to ${list[list.length - 1]}`;
    showRows('aaps-eol-versions', groups.reverse().map(g => [label(g.versions), g.endDate]));
    showRows('aaps-eol-android', android.map(entry => [
      entry.minAndroid === entry.maxAndroid
        ? String(entry.minAndroid) : `${entry.minAndroid}–${entry.maxAndroid}`,
      entry.supported
    ]));
    status.remove();
  } catch {
    status.textContent = 'Nu s-au putut încărca datele despre versiunile AAPS. Vă rugăm să încercați din nou mai târziu.';
  }
});
</script>
```
