(aaps-ci-option2)=

# Opțiunea 2 – Încărcați keystore-ul existent

```{note}
Aceasta face parte din [Pasul 2 – Creați keystore-ul de semnare](BrowserBuildKeystore.md) din [Construirea în browser](BrowserBuild.md). Asigurați-vă că ați citit [alegerea între Opțiunea 1 și Opțiunea 2](#aaps-ci-preparation).
```

Opțiunea 2 refolosește fișierul JKS creat deja la o construire anterioară a AAPS de pe un computer, în Android Studio. Este potrivită pentru utilizatorii care au deja un JKS și cunosc parola și aliasul acestuia.

Pentru `KEYSTORE_PASSWORD`, `KEY_ALIAS` și `KEY_PASSWORD`, introduceți în GitHub parola și aliasul dumneavoastră reale – cele din Android Studio; vedeți mai jos unde le-ați folosit.

```{warning}
**Parole cu caractere speciale.** Introduceți parolele exact așa cum sunt. Nu adăugați backslash și niciun alt caracter de evitare (escape): fluxul de construire (workflow) păstrează toate caracterele neschimbate, iar un backslash adăugat devine parte din parolă.

Dacă construirea eșuează totuși la pasul de semnare, iar parola dumneavoastră conține `$`, un backtick, `"` sau `\`, fișierul workflow din fork-ul dumneavoastră este depășit. [Sincronizați fork-ul](#Update-to-new-version-update-your-repo) cu cea mai recentă versiune dev și rulați din nou construirea. Consultați [Construirea în browser: depanare](#aaps-ci-password-special-characters).
```

```{admonition} KEY + PASSWORDS
:class: dropdown

![Rețineți parolele](../images/Building-the-App/044_RememberPwd.png)
```

## Alegeți dispozitivul

```{tip}
Construiți de pe un **telefon Android**? Folosiți în schimb [AAPS Builder](BrowserBuildAapsBuilder.md): nu are nevoie de fișier de pregătire.
```

Urmați pagina care corespunde dispozitivului de pe care construiți:

- **[Computer](BrowserBuildO2Computer.md)** – Windows, Mac sau Linux.

```{tip}
Puteți schimba dispozitivul oricând – deschideți pur și simplu pagina corespunzătoare.
```

```{toctree}
:hidden:

Computer <BrowserBuildO2Computer.md>
```
