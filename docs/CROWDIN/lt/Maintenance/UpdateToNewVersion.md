# Atnaujinimas į naują versiją arba atšaką

## Kurti sau, o ne parsisiųsti

**AAPS** negalima atsisiųsti dėl medicinos prietaisams taikomų teisės aktų. Sukurti programėlę savo reikmėms yra teisėta, bet jos kopijos negalima duoti kitiems! Daugiau informacijos rasite [DUK puslapyje](../UsefulLinks/FAQ.md).

## Svarbios pastabos

- Kai išleidžiama nauja **AAPS** versija, atnaujinkite programėlę kuo greičiau.
- Kai išleidžiama nauja versija, pačioje **AAPS** programėlėje pamatysite informacinį pranešimą apie naują versiją.
- Nauja versija išleidimo metu taip pat paskelbiama Facebook.
- Kai nauja versija išleista, prieš atnaujindami atidžiai perskaitykite [versijų pastabas](ReleaseNotes.md) ir neaiškius klausimus išsiaiškinkite su bendruomene Facebook arba Discord.
- Atnaujinate iš **AAPS** 3.x? Pirmiausia perskaitykite [Kas pasikeitė AAPS v4](V4Changes.md): ten išvardytos perkeltos, pervadintos arba pašalintos funkcijos.
- Nepamirškite [eksportuoti savo nustatymų](ExportImportSettings.md). Jei po atnaujinimo turėsite juos vėl importuoti (pavyzdžiui, iš naujo įdiegę programėlę su nauja raktų saugykla), pasirinksite, ar pakeisti ir pompos nustatymus.

## AAPS atnaujinimas naršyklėje

AAPS programėlę jau kūrėte naršyklėje? Vadovaukitės instrukcijomis pagal būdą, kurį naudojote:

- **AAPS Builder**: programėlę kuriate savo privačios saugyklos (dažniausiai pavadintos `my-aaps`) puslapyje **Build AAPS** ir atsisiunčiate ją iš GitHub. Vadovaukitės [AAPS atnaujinimas su AAPS Builder](#aaps-builder-updates). Nereikia sinchronizuoti jokio fork.
- **Fork ir paruošiamasis failas**: darbo eigą **AAPS-CI** paleidžiate savo AndroidAPS kopijoje (fork) – saugykloje, pavadintoje `AndroidAPS`, jūsų GitHub paskyroje, o programėlė atsiranda jūsų Google Drive. Vadovaukitės [Atnaujinimas naršyklėje (fork)](./UpdateBrowserBuild.md).

## AAPS atnaujinimas su Android Studio

Vadovaukitės [šiomis instrukcijomis](./UpdateComputerBuild.md).

## AAPS atnaujinimas komandinėje eilutėje

Naudokite [tas pačias instrukcijas](../SettingUpAaps/CLIBuild.md) kaip ir anksčiau kurdami AAPS, tik naujus pakeitimus parsisiųskite su git.

(Update-to-new-version-check-aaps-version-on-phone)=

## Po atnaujinimo

Šie žingsniai vienodi visiems kūrimo būdams. Patikrinkite [versijų pastabose](../Maintenance/ReleaseNotes.md), ar po atnaujinimo reikia atlikti kokių nors papildomų veiksmų.

Įdiegę naują apk:

- **AAPS** versiją telefone galite patikrinti atidarę **meniu** (☰) viršuje kairėje ir pasirinkę **Apie** (kaip parodyta paveikslėlyje žemiau). galite pamatyti dabartinę **AAPS** versiją;
- jei pirmiausia turėjote pašalinti **AAPS**, įsitikinkite, kad importavote savo nustatymus; ir
- patikrinkite **AAPS** nustatymus skiltyje **Nustatymai** ir įsitikinkite, kad jie vis dar teisingi.

![Langas „Apie“ su įdiegta AAPS versija](../images/update/about_dialog_version.png)