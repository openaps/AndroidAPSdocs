# Cum să traduceți textele pentru aplicația AAPS sau pentru documentație

* Pentru frazele folosite în aplicație, mergeți la <https://crowdin.com/project/androidaps> și autentificați-vă folosind contul GitHub
* Pentru documentație, vizitați <https://crowdin.com/project/androidapsdocs> și autentificați-vă cu contul dumneavoastră GitHub

* Trimiteți o cerere de alăturare către echipa documentației. Pentru aceasta, apăsați pe steagul limbii dorite și apoi pe butonul „Join” (alăturați-vă) din colțul din dreapta sus al paginii următoare. Vă rugăm să menționați limba, oferiți câteva informații despre dumneavoastră și experiența AAPS și dacă dorești să fii traducător sau corector (numai persoane competente în traducere + utilizatori avansați AAPS).

```{admonition} Time for Approval :class: note

Aprobarea este un pas manual. Ca organizație non-profit, nu oferim SLA dar, în general, aprobarea va fi făcută în < 1 zi. Dacă nu, vă rugăm să contactați echipa Doc prin Facebook sau Discord.

    <br />* Când vă aprobăm, apăsați pe steagul
       ! Când vă aprobăm, apăsați pe steagul](../images/translation_flags.png)
    
    ## Traducerea aplicației
    
    (translations-translate-strings-for-AAPS-app)=
    ### Traducere fraze pentru aplicația AAPS
    
    * Dacă nu aveți preferințe pentru frazele pe care le traduceți doar selectați butonul "Traducere Toate" pentru a începe. Vă va arăta frazele care necesită traducere.
    
       ![Apăsați pe toate](../images/translations-click-translate-all.png)
    
    * Dacă doriți să traduceți un fișier individual, vă rugăm să căutați fișierul prin bara de căutare sau prin structura arborescentă și apăsați pe numele fișierului pentru a începe activitatea de traducere pentru frazele din acel fișier.
    
       ![Apăsați pe fraze. ml](../images/translations-click-strings.png)
    
    * Traduceți propoziții în stânga prin adăugarea de text tradus sau folosiți & editare sugestie 
    
       ! Traducere aplicație](../images/translations-translate.png)
    
    
    ### Corectați frazele pentru aplicația AAPS
    
    * Corectorii încep prin selectarea "Proofread" la începerea din ecranul de pornire al limbii.
    
       ![Modul de corectare pentru aplicație](../images/translations-proofreading-mode.png)
    
    
      și aprobați textele traduse
    
       ![aprobați textul](../images/translations-proofreading.png)
    
    Când un corector aprobă o traducere, aceasta va fi adăugată în următoarea versiune a AAPS.
    
    (translations-translation-of-the-documentation)=
    ## Traducerea documentației
    
    * Apăsați pe numele paginii de documentație pe care doriți să o traduceți
    
    ![Apăsați pe pagina de documentație](../images/translation_WikiPage.png)
    
    
    * Traduceți propoziție cu propoziție
    
        1. Textul galben este textul la care lucrați în acest moment.
    
        1. Textul verde este deja tradus. Nu este nevoie să faceți din nou acest lucru.
    
        1. Textul roșu este textul rămas, care trebuie încă tradus.
    
        1. Acesta este textul sursă la care lucrați în acest moment
    
        1. Aceasta este traducerea pe care o pregătiți. Puteți copia textul de mai sus sau puteți selecta una dintre sugestiile de mai jos.
    
        1. Acestea sunt sugestiile pentru o traducere. Puteți vedea în special cât de bine consideră Crowdin că se potrivește sugestia sau dacă textul a fost deja tradus în trecut și a revenit doar pentru că a fost mutat, nu schimbat.
        1. Apăsați butonul "Save" (salvare) pentru a salva o propunere de traducere. Apoi va fi transmisă unui corector pentru verificarea finală.
    
    ![Traducerea documentației](../images/translation_WikiTranslate.png)
    
    * O pagină tradusă nu va fi publicată în documentație înainte de
    
        1. traducerea este corectată
    
        1. sincronizarea dintre Crowdin și GitHub s-a încheiat (o dată pe oră) și creează un pull request (PR) în GitHub.
    
        1. PR-ul din GitHub a fost aprobat.
    
    În general, acest lucru durează 1–3 zile, dar în perioada sărbătorilor poate dura puțin mai mult.
    
    ### Traducerea linkurilor
    
    ```{admonition} Linkurile nu mai sunt traduse
    :class: note
    
    Linkurile nu mai sunt traduse. În trecut exista aici o secțiune despre acest subiect, dar ea nu mai este necesară: prin trecerea la Markdown și la myst_parser, creăm explicit etichete în textul englezesc, iar acestea sunt transmise automat în celelalte limbi.
    
    

Traduceți textul care reprezintă linkul. Aveți grijă să **nu** ștergeți linkul, care este reprezentat de o pereche de etichete `<0></0>` (sau de alte numere, dacă într-un paragraf sunt mai multe linkuri).

Este sarcina corectorilor să verifice cu atenție acest lucru!

### Corectare

* Corectorii trebuie să treacă pe modul de corectare
    
    ![Documentația despre modul de corectare](../images/translation_WikiProofreadingmode.png)
    
    și aprobă texte traduse
    
    ![aprobați textul](../images/translations-proofreading.png)

* Când un corector aprobă o traducere, aceasta va fi adăugată la următoarea construire a documentației, care nu are un program fix, ci se face la cerere, aproximativ o dată pe săptămână, cu excepția perioadelor de sărbători. Pentru a accelera procesul, puteți informa echipa docs despre traducerile noi.