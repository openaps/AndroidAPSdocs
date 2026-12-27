# Cum se editează documentația

**Această descriere este doar pentru editarea documentației în limba engleză. Toate informațiile noi trebuie adăugate mai întâi în limba engleză. Dacă doriți să traduceți în alte limbi (vă mulțumim), folosiți [crowdin](https://crowdin.com/project/androidapsdocs).**

Pentru indicii despre formatarea textului (titluri, aldin etc.) și despre crearea linkurilor, consultați secțiunea ["sintaxa codului"](#edit-the-docs-code-syntax) din această pagină.

## General

Pentru întrebări, comentarii sau idei noi, puteți contacta echipa de documentație pe [discord](https://discord.gg/4fQUWHZ4Mw).

La un moment dat vi se va sugera să faceți un pull request (PR), prin care modificările dumneavoastră din documentație ajung efectiv pe paginile web AAPS, stocate în GitHub. De fapt, nu este foarte greu să faceți un PR și este o modalitate excelentă de a contribui. Citiți această documentație chiar acum pentru că oameni ca dumneavoastră au făcut PR-uri. Nu vă faceți griji că veți greși sau că veți edita din greșeală documentele nepotrivite. Modificările dumneavoastră sunt verificate înainte de a fi integrate în depozitul "oficial" al documentației AAPS. Nu puteți strica originalele prin accidente în timpul procesului. Procesul general este:

- Faceți modificări și îmbunătățiri ale codului sau ale documentației editând conținutul existent.
- Verificați încă o dată că modificările dumneavoastră arată bine.
- Notați pe scurt ce s-a schimbat, ca oamenii să înțeleagă modificările.
- Creați un pull request, prin care le cereți administratorilor să preia modificările dumneavoastră.
- Aceștia vor face o verificare și fie (1) vor integra modificările dumneavoastră, fie (2) vă vor răspunde cu comentarii despre modificări, fie (3) vor începe un document nou cu modificările dumneavoastră.

(Notă de margine: Dacă sunteți o persoană care învață vizual, există un video YouTube [aici](https://youtu.be/4b6tsL0_kzg) care arată fluxul de lucru PR.)

Pentru exemplul nostru vom face o modificare în AndroidAPSdocs. Acest lucru se poate face pe orice PC Windows, Mac etc. (orice computer cu acces la Internet).

1. Mergeți la <https://github.com/openaps/AndroidAPSdocs> și apăsați Fork în dreapta sus pentru a crea propria copie a depozitului.

![Fork al depozitului](../images/docs_pr_fork_repository.png)

2. Mergeți la orice pagină și navigați la pagina pe care doriți să o editați. Puteți apăsa pe linkul "Edit in GitHub" din colțul din dreapta sus. Acest lucru este posibil doar pentru paginile în limba engleză. 

![editarea documentului](../images/docs_pr_edit_on_github.png)

Sau apăsați pictograma creion care apare în bara de sus a conținutului paginii de editat. Pentru aceasta trebuie să fiți deja autentificat în contul dumneavoastră GitHub (dacă nu aveți unul, este simplu de creat).

![RTD io](../images/docs_pr_pencil_icon.png)

3. Una sau alta dintre opțiunile din Pasul 2 va crea o ramură nouă în depozitul DUMNEAVOASTRĂ, în care vor fi salvate modificările dumneavoastră. Faceți modificările în fișier.

Folosim Markdown pentru paginile documentației. Fișierele au sufixul ".md". Specificația Markdown nu este fixă și momentan folosim myst_parser pentru fișierele noastre Markdown. Aveți grijă să folosiți sintaxa corectă, așa cum este [descrisă mai jos](#edit-the-docs-code-syntax).

![Editați ramura](../images/docs_pr_edit_file.png)

4. Ați lucrat în fila "<>Edit file". Selectați fila „Preview changes” (previzualizați modificările) pentru a verifica încă o dată dacă tot ce ați schimbat arată așa cum ați dorit (verificați greșelile de scriere). Dacă observați o îmbunătățire necesară, reveniți la fila de editare pentru a mai face modificări. 

![mod previzualizare](../images/docs_pr_preview_changes.png)

5. Când ați terminat modificările, derulați până în partea de jos a paginii. În caseta din partea de jos, scrieți comentariile în câmpul de text care conține "Add an optional extended description...". Titlul implicit conține numele fișierului. Încercați să includeți o propoziție care explică **motivul** modificării. Indicarea motivului îi ajută pe cei care verifică să înțeleagă ce încercați să realizați cu PR-ul.

![trimite comentarii](../images/docs_pr_commit_description.png)

6. Apăsați butonul verde "Propose file changes" sau "Commit changes". În pagina care apare, apăsați "Create Pull Request" și, în pagina următoare, apăsați din nou "Create Pull Request".

![inițiați o cerere de fuziune (pull request)](../images/docs_pr_create_pull_request.png)

7. Aceasta încheie deschiderea unui pull request (PR). GitHub atribuie PR-ului un număr, aflat după titlu și după semnul #. Reveniți la această pagină pentru a vedea comentariile (sau, dacă primiți pe e-mail notificările GitHub, veți primi e-mailuri despre orice activitate legată de PR). Modificarea va apărea acum într-o listă de PR-uri pe care echipa le va verifica și la care poate da comentarii înainte de a le integra în documentația principală AAPS! Dacă doriți să verificați cum evoluează PR-ul, apăsați pictograma clopoțel din colțul din dreapta sus al contului dumneavoastră GitHub și vedeți toate PR-urile dumneavoastră.

![Monitorizare cereri de fuziune (PR)](../images/docs_pr_tracking.png)

PS: Fork-ul și ramura dumneavoastră vor rămâne în contul personal de GitHub. După ce primiți o notificare că PR-ul a fost integrat (merged), puteți șterge ramura, dacă nu mai aveți nevoie de ea (zona de notificări de la Pasul 7 va oferi un link pentru ștergerea ramurii, după ce aceasta a fost închisă sau integrată). La modificările viitoare, dacă urmați această procedură, modificările vor începe întotdeauna de la o versiune actualizată a depozitelor AndroidAPSdocs. Dacă alegeți altă metodă pentru a începe un PR (de exemplu, editarea pornind de la ramura master a depozitului dumneavoastră obținut prin fork), trebuie să vă asigurați că depozitul este actualizat: faceți mai întâi un „compare” (comparare) și integrați toate actualizările apărute de când ați actualizat ultima dată fork-ul. Deoarece oamenii tind să uite să-și actualizeze depozitele, vă recomandăm să folosiți procesul PR descris mai sus până când vă obișnuiți să faceți "compare" (comparări).

(edit-the-docs-code-syntax)=

## Sintaxa codului

Folosim Markdown pentru paginile documentației. Fișierele au sufixul ".md".

Markdown este un limbaj foarte simplu de formatare a textului, care separă conținutul textului de formatarea textului.

Autorul doar marchează, de exemplu, un titlu ca titlu de nivel 1, iar procesorul Markdown generează codul HTML necesar în timpul procesării pentru a afișa titlul în HTML.

Ideea din spatele acestui lucru este ca

- autorul să se gândească mai întâi la text, nu la formatare,
- textul Markdown să poată fi folosit în diferite unelte Markdown, în loc de unelte proprietare, de exemplu Microsoft Word, și
- să se poată genera mai multe formate de ieșire dintr-un singur fișier Markdown.

Markdown nu este un standard 100% fix și încercăm să rămânem cât mai aproape de standard, pentru a

- să rămânem flexibili și să putem schimba uneltele Markdown atunci când este necesar sau când suntem obligați de evoluția uneltelor Markdown și a serviciilor SaaS Markdown și
- putea folosi servicii de traducere pentru a traduce limba engleză într-o limbă țintă, precum franceza sau germana. Acestea pot lucra cu Markdown, dar nu cu coduri complexe de formatare, deoarece nu pot separa conținutul de aspect, ceea ce ar putea fi fatal.

### Titluri

- Titlul 1: `# titlu`
- Titlu 2: `## titlu`
- Titlul 3: `### titlu`
- Titlu de nivel 4: `#### headline`

Încercăm să evităm nivelurile suplimentare de titluri.

### Format text

- **aldin (bold)**: `**text**`
- *cursiv (italic)*: `*text*`
- ***aldin cursiv (bold italic)***: `***text***`

### Listă ordonată

    1. primul
    1. al doilea
    1. al treilea
    

1. primul
2. al doilea
3. al treilea

### Listă neordonată

    - un element
    - alt element
    - încă un element
    

- un element
- alt element
- încă un element

### Listă pe mai multe niveluri

Puteți insera liste în liste prin indentarea nivelului următor cu încă 4 spații spre dreapta față de nivelul anterior.

    1. primul
    1. al doilea
    1. al treilea
      1. un element
      1. alt element
      1. încă un element
    1. al patrulea
    1. al cincilea
    1. al șaselea
    

1. primul
2. al doilea
3. al treilea 
    1. un element
    2. alt element
    3. încă un element
4. al patrulea
5. al cincilea
6. al șaselea

### Imagini

Pentru a include imagini, folosiți această sintaxă Markdown.

- imagini: `![alt text](../images/file.png)`

Tipul imaginii trebuie să fie PNG sau JPEG.

Numele imaginilor trebuie să respecte una dintre următoarele reguli de denumire. În exemplu folosesc png ca sufix. Dacă folosiți JPEG, folosiți în schimb jpeg ca sufix.

- `filename-image-xx.png`, unde xx este un număr unic format din două cifre pentru imaginile din acest fișier.
- `filename-image-xx.png`, unde xx este un nume semnificativ ales de autorul fișierului md.

Imaginile se află în folderul images pentru limba engleză și sunt propagate automat în celelalte limbi de către Crowdin. Nu trebuie să faceți nimic pentru aceasta!

Momentan nu traducem imaginile: imaginile trebuie să conțină **cât mai puțin text posibil**, pentru a fi accesibile cititorilor care nu vorbesc engleza.

(make-a-PR-image-size)=

Utilizați o dimensiune rezonabilă pentru imaginile care trebuie să poată fi citite pe PC, tablete și mobile.

- Capturile de ecran ale paginilor web trebuie să aibă lățimea de cel mult **1050 de pixeli**.
- Diagramele fluxurilor de proces trebuie să aibă lățimea de cel mult **1050 de pixeli**.
- Capturile de ecran din aplicație trebuie să aibă lățimea de cel mult **500 de pixeli**. Nu le plasați una lângă alta dacă nu este necesar.
- Capturile de ecran de la ceas (**Wear OS**) trebuie să aibă lățimea de cel mult **360 de pixeli**. Nu măriți niciodată o captură de ecran mai mică.

### Linkuri

#### Linkuri externe

Linkurile externe sunt linkuri către site-uri web externe.

- link extern: `[alt text](www.url.tld)`

#### Linkuri interne către începutul unui fișier md

Linkurile interne către pagini sunt linkuri către începutul unui fișier md găzduit pe propriul nostru server.

- link intern către pagina .md: `[alt text](../folder/file.md)`

#### Linkuri interne către referințe inline cu nume

Linkurile interne către referințe inline cu nume sunt linkuri către orice punct dintr-un fișier md găzduit pe propriul nostru server, unde a fost definită o referință către care se face linkul.

Adăugați o referință cu nume în locul din fișierul md țintă la care doriți să se facă saltul.

`(name-of-my-md-file-this-is-my-fancy-named-reference)=`

Referința cu nume trebuie să fie unică în toate fișierele md AndroidAPSDocs, nu doar în fișierul md în care se află!

De aceea, este o practică bună să începeți cu numele fișierului, apoi cu numele referinței pe care o alegeți.

Folosiți doar litere mici și separați cuvintele prin cratimă.

Lăsați un rând gol după referința cu nume. Fără acesta, Crowdin poate uni referința cu rândul următor, iar linkul nu funcționează în paginile traduse. Dacă aveți nevoie de două referințe în același loc, puneți un rând gol și între ele.

Apoi faceți linkul către această referință în textul pe care îl scrieți, cu următorul tip de link.

- Linkuri interne către referințe inline cu nume: `[alt text](name-of-my-md-file-this-is-my-fancy-named-reference)`

### Note, avertismente, note restrânse

Puteți adăuga în documentație casete cu note și avertismente.

În plus, puteți adăuga note restrânse pentru informații detaliate, astfel încât utilizatorii care nu sunt interesați de detalii să nu fie descurajați să citească textul. Vă rugăm să le folosiți cu grijă, deoarece documentația trebuie să fie cât mai ușor de citit.

#### Note

Scrieți o notă astfel:

    ```{note}
    **Titlul notei**
    
    Aceasta este o notă.
    ```
    

Arată astfel:

```{note}
**Titlul notei**

Aceasta este o notă.
```

#### Atenționări

Scrieți un avertisment astfel:

    ```{warning}
    **Titlul avertismentului**
    
    Acesta este un avertisment.
    ```
    

Arată astfel:

```{warning}
**Titlul avertismentului**

Acesta este un avertisment.
```

Puteți folosi și `{tip}`, `{important}` și `{danger}`.

Puneți titlul cu aldine pe primul rând din interiorul casetei, nu pe rândul cu apostrofurile inverse (backticks). Pe unele pagini mai vechi, Crowdin strică o casetă care are titlul lângă apostrofurile inverse, iar pagina tradusă își pierde apoi aspectul.

#### Note restrânse

Scrieți o notă restrânsă astfel:

    ```{admonition} mai multe lecturi detaliate pentru cititorii interesați
    :class: dropdown
    
    Această casetă a fost restrânsă,
    ceea ce înseamnă că puteți adăuga aici conținut mai lung,
    fără ca acesta să ocupe prea mult spațiu pe pagină.
    ```
    

Nu folosiți o notă restrânsă pe o pagină mai veche fără să verificați apoi pagina tradusă.

## Tabele

Evitați tabelele cu texte lungi: conținutul este greu de aranjat în Markdown, de obicei nu încape pe lățimea ecranului unui telefon mobil și probabil nu va arăta la fel după traducere.

## Ghid de stil

### Cuprins

1. Sfaturi pentru scrierea în limba engleză

2. Note de scriere specifice AAPS

3. Referințe utile

### ![Imagine](../images/styleguide01.png) 1\. Sfaturi pentru scrierea în limba engleză

#### Folosiți un limbaj adecvat pentru cititor

Folosiți o engleză simplă (plain English) ori de câte ori este posibil. Aceasta îi ajută pe cititorii care nu sunt vorbitori nativi și ușurează traducerea documentelor AAPS în alte limbi. Scrieți într-un stil conversațional cu utilizatorul; imaginați-vă că stați față în față, la birou, cu persoana pentru care scrieți. Rețineți: majoritatea utilizatorilor AAPS nu au pregătire în programare. Și diabetul în sine are mult jargon și multe abrevieri. Țineți cont că unele persoane pot fi diagnosticate recent, pot să nu aibă aceeași experiență ca dumneavoastră cu diabetul sau pot să fi primit o instruire diferită despre diabet. Dacă folosiți o prescurtare sau o abreviere, scrieți-o integral prima dată când o folosiți, punând abrevierea imediat după ea, între paranteze, de exemplu “super micro bolus (SMB)”. De asemenea, faceți un link către glosar. Termenii tehnici care ar putea să nu fie familiari cititorului pot fi adăugați, de asemenea, între paranteze.

Instead of: *“What causes high postprandial BG peaks in closed loop?”* (În loc de: „Ce provoacă vârfuri mari de după masă ale glicemiei în bucla închisă?”)

Use: *“What causes a high BG peak **after lunch** (postprandial) in closed loop?”* (Folosiți: „Ce provoacă un vârf mare al glicemiei după prânz (postprandial) în bucla închisă?”)

##### Folosiți cuvinte simple pe care le înțelege oricine

Găsiți aici o listă de la A la Z de cuvinte alternative, care vă ajută să scrieți mai ușor de înțeles (în engleză):

<https://www.plainenglish.co.uk/the-a-z-of-alternative-words.html>

#### Probleme de confidențialitate și de licențiere:

În special dacă înregistrați video sau capturi de ecran, aveți grijă să nu dezvăluiți detalii private (cheia API, parole). Asigurați-vă că conținutul YouTube nu este listat public și că necesită un link din documentație pentru a fi vizionat. Evitați să atrageți atenția asupra materialelor protejate prin drepturi de autor care sunt încălcate (BYODA etc.).

#### Folosiți propoziții scurte, mergeți direct la subiect

- O scriere clară ar trebui să aibă o lungime medie a propoziției de 15–20 de cuvinte.

- Aceasta nu înseamnă că toate propozițiile trebuie să aibă aceeași lungime. Fiți concis și direct (“Be punchy”). Variați scrierea combinând propoziții scurte (ca cea de mai sus) cu propoziții mai lungi (ca aceasta).

- Rămâneți la o singură idee principală într-o propoziție, plus, poate, încă un punct înrudit.

- Se poate totuși să scrieți din când în când câte o propoziție lungă, mai ales când încercați să explicați un lucru complicat. Dar majoritatea propozițiilor lungi pot fi împărțite într-un fel sau altul.

- Eliminați cuvintele slabe din engleză: “you can”, “there is/are/were”, “in order to” („puteți”, „există”, „pentru a”).

- Plasați cuvintele-cheie aproape de începutul titlurilor, propozițiilor și paragrafelor.

- Fiți vizual! Ori de câte ori este posibil, oferiți o diagramă scurtă, o captură de ecran sau un video.

#### Nu vă temeți să dați instrucțiuni

Comenzile sunt cea mai rapidă modalitate de a da instrucțiuni, dar autorii se tem uneori să dea comenzi și scriu “you should do this” („ar trebui să faceți aceasta”) în loc de simplu “do this” („faceți aceasta”). Poate oamenii se tem că poruncile sună prea dur. Adesea puteți rezolva acest lucru punând cuvântul 'please' („vă rugăm”) în față. Totuși, dacă ceva trebuie făcut, este mai bine să nu spuneți ‘please’, deoarece îi dă cititorului posibilitatea de a refuza.

Instead of: *“You should just think of it as a complete statement.”* (În loc de: „Ar trebui să vă gândiți la aceasta ca la o declarație completă.”)

Folosiți: *“Think of it as a complete statement.”* (Gândiți-vă la aceasta ca la o declarație completă.)

#### Folosiți mai ales verbe la diateza activă, nu la cea pasivă

Exemplu de **verb activ**:

- *“The pump (subject) delivers (verb) the insulin (object).” („Pompa (subiect) administrează (verb) insulina (complement).”)*

“delivers” („administrează”) este aici un verb activ. Propoziția spune mai întâi ce face administrarea și apoi ce este administrat.

Exemplu de **verb pasiv**:

- *“The insulin (subject) is delivered (verb) by the pump (object).” („Insulina (subiect) este administrată (verb) de pompă (complement).”)*

*“delivered”* („administrată”) este aici un verb pasiv. Subiectul și complementul sunt inversate, față de propoziția cu verb activ. A trebuit să facem propoziția mai lungă introducând “is” și “by the” (în engleză). Luați în considerare și începerea cu verbul activ.

În loc de: *“You can connect your pump with the phone through the AAPS pump menu, and there are a number of pumps available for you to connect with.”* (Puteți conecta pompa cu telefonul prin meniul pompei din AAPS și există mai multe pompe pe care le puteți conecta.)

Folosiți: *“Connect your desired pump to the phone through the AAPS pump menu.”* (Conectați pompa dorită la telefon prin meniul pompei din AAPS.)

Verbele pasive pot cauza probleme:

- Pot crea confuzie.

- Adesea fac scrierea mai greoaie.

- Fac scrierea mai puțin vie.

##### Utilizări bune ale pasivului

Uneori poate fi potrivit să folosiți pasivul.

- Pentru a face ceva mai puțin ostil - 'this bill has not been paid' (pasiv; „factura nu a fost plătită”) sună mai blând decât 'you have not paid this bill' (activ; „nu ați plătit această factură”).

- Pentru a evita asumarea vinei - 'a mistake was made' (pasiv; „s-a făcut o greșeală”) în loc de 'You made a mistake' (activ; „ați făcut o greșeală”).

- Când nu știți cine sau ce este autorul acțiunii - 'the England team has been picked' („echipa Angliei a fost aleasă”).

- Dacă pur și simplu sună mai bine.

#### Evitați nominalizările

O nominalizare este numele a ceva care nu este un obiect fizic, cum ar fi un proces, o tehnică sau o emoție. Nominalizările se formează din verbe.

Spre exemplu:

| Verb                    | Nominalizare (nominalization) |
| ----------------------- | ----------------------------- |
| complet                 | completion (finalizare)       |
| introduce (a introduce) | introduction (introducere)    |
| provide (a furniza)     | provision (furnizare)         |
| fail (a eșua)           | failure (eșec)                |

Ele sunt adesea folosite **în loc** de verbele din care provin, dar pot da impresia că nu se întâmplă nimic de fapt. Prea multe dintre ele pot face scrisul foarte plictisitor și greu de parcurs.

În loc de: *“The implementation of the method has been done by a team.”* (Implementarea metodei a fost făcută de o echipă.)

Folosiți: *“A team has implemented the method.”* (O echipă a implementat metoda.)

#### Folosiți liste acolo unde este potrivit

Listele sunt excelente pentru a împărți informațiile. Există două tipuri principale de liste:

- O propoziție continuă cu mai multe puncte enumerate, evidențiate la început, la mijloc sau la sfârșit.

- Puncte separate (buline), cu o propoziție introductivă.

În lista cu buline de mai sus, fiecare punct este o propoziție completă, așa că fiecare începe cu majusculă și se termină cu punct (reguli ale limbii engleze). Folosiți buline în loc de numere sau litere, deoarece atrag atenția asupra fiecărui punct fără a oferi informații suplimentare de reținut.

#### Dezmințirea miturilor

- Puteți începe o propoziție cu **and, but, because, so sau however** (și, dar, deoarece, deci sau totuși).

- Puteți despărți infinitivele (“split infinitives”, o regulă a limbii engleze). Deci puteți spune **“to boldly go”** (a merge cu îndrăzneală).

- Puteți încheia o propoziție cu o prepoziție. De fapt, este ceva pentru care **ar trebui să luptăm** (“we should stand up for”).

- Și **puteți** folosi același **cuvânt** de două ori într-o propoziție dacă **nu** găsiți un **cuvânt** mai bun.

#### Optimizarea stilului de scriere în funcție de scop

Pentru ca documentația să rămână clară și scurtă, scriem diferitele secțiuni ale documentației în stiluri diferite.

Un stil de „explicație” este folosit pentru secțiunile de introducere, context și dezvoltare a cunoștințelor.

Un stil de „ghid practic” („How-to-guide”, cu explicații minime) este folosit pentru construirea și configurarea AAPS și pentru unele dintre secțiunile de depanare.

Un tutorial îl ajută pe cursant să dobândească competențe de bază. Utilizatorul va **învăța făcând**.

![Imagine](../images/styleguide02.png)

##### ![Imagine](../images/styleguide03.png) Tutoriale (de ex. cum înveți un copil să bată albușuri de ou)

- naratorul vorbește direct cititorului: În acest tutorial **vei** (noi) ar putea fi folosit pentru a transmite ideea de "suntem împreună în asta" în unele cazuri rare

- Timpul viitor -> pentru a arăta ținta finală

- Modul imperativ -> pentru realizarea sarcinilor -> Pași concreți - evitați conceptele abstracte

- Timpul trecut -> pentru a arăta sarcinile îndeplinite -> Rezultate vizibile rapide și imediate

- Explicații minime -> strict cele necesare pentru a îndeplini sarcina - **ce și de ce**

- Ignorați opțiunile, alternativele etc. Fără ambiguitate

- Tranziții între pași: încheiați un pas cu o propoziție care duce la pasul următor, într-un flux logic. Exemplu: *You have now installed the Let’s Encrypt client, but before obtaining certificates, you need to make sure that all required ports are open. To do this, you will update your firewall settings in the next step.* (În română: „Ați instalat acum clientul Let’s Encrypt, dar înainte de a obține certificate trebuie să vă asigurați că toate porturile necesare sunt deschise. Pentru aceasta, veți actualiza setările firewall-ului în pasul următor.”)

- Titlul **tutorialului** (titlu de nivel 1)

- Introducere (fără titlu)

- Cerințe preliminare (titlu de nivel 2)

- Pași:

- Pasul 1 — Efectuarea primului lucru (titlu de nivel 2)

- Pasul 2 — Efectuarea următorului lucru (titlu de nivel 2)

- Pasul n — Efectuarea ultimului lucru (titlu de nivel 2)

- Concluzie (titlu de nivel 2)
    
    - **Limbajul tutorialelor**
        
        *In this tutorial, you will… (În acest tutorial veți…)*
        
        Descrieți ce va realiza cursantul (atenție: nu “you will learn…” / „veți învăța…”).
        
        *First, do x. (Mai întâi, faceți x.) Now, do y. (Acum, faceți y.) Now that you have done y, do z. (Acum că ați făcut y, faceți z.)*
        
        Fără loc de ambiguitate sau îndoială.
        
        *We must always do x before we do y because… (see Explanation for more details). (Trebuie să facem întotdeauna x înainte de y pentru că… - vezi Explicația pentru mai multe detalii.)*
        
        Oferiți o explicație minimă a acțiunilor, în cel mai simplu limbaj posibil. Faceți un link către o explicație mai detaliată.
        
        *The output should look something like this… (Rezultatul ar trebui să arate cam așa…)*
        
        Oferiți cursantului așteptări clare.
        
        *Notice that… Remember that… (Observați că… Rețineți că…)*
        
        Oferiți cursantului multe indicii care să-l ajute să confirme că este pe drumul cel bun și să se orienteze.
        
        *You have built a secure, three-layer hylomorphic stasis engine… (Ați construit un motor de stază hilomorfic, sigur, cu trei straturi…)*
        
        Descrieți (și admirați, discret) ce a realizat cursantul (atenție: nu “you have learned…” / „ați învățat…”)

##### ![Imagine](../images/styleguide05.png) Ghiduri practice (How-To; de ex. o rețetă)

Scopul unui ghid practic este să-l ajute pe utilizatorul deja competent să îndeplinească corect o anumită sarcină.

- CUM SĂ (HOW-to)

- naratorul vorbește direct cititorului: În acest ghid **veți**

- Timpul viitor -> pentru a arăta ținta finală

- Imperativ condițional -> pentru a obține X, faceți y -> Pași concreți - evitați conceptele abstracte

- Explicații minime -> strict cele necesare pentru a îndeplini sarcina -> **ce și de ce**

- Ignorați opțiunile, alternativele etc. Fără ambiguitate, dar puteți face un link către intrarea de referință sau către cea de explicație

- **Cum să**: Titlu (titlu de nivel 1)

- Paragraf de introducere

- Cerințe preliminare opționale (paragraf sau titlu de nivel 2, dacă sunt mai multe de unul)

- Pași:

- Pasul 1 — Efectuarea primului lucru (titlu de nivel 2)

- Pasul 2 — Efectuarea următorului lucru (titlu de nivel 2)

- Pasul n — Efectuarea ultimului lucru (titlu de nivel 2)

- Paragraf de concluzie
    
    - **Limbajul ghidurilor practice**
        
        *This guide shows you how to… (Acest ghid vă arată cum să…)*
        
        Descrieți clar problema sau sarcina pe care ghidul îl învață pe utilizator să o rezolve.
        
        *If you want x, do y. (Dacă doriți x, faceți y.) To achieve w, do z. (Pentru a obține w, faceți z.)*
        
        Folosiți imperative condiționale.
        
        *Refer to the x reference guide for a full list of options. (Consultați ghidul de referință x pentru o listă completă de opțiuni.)*
        
        Nu încărcați ghidul practic cu tot ce ar putea face utilizatorul în legătură cu x.

##### ![Imagine](../images/styleguide07.png) Explicație (de ex. știința din spatele faptului că albușurile se întăresc când sunt bătute)

O explicație clarifică, aprofundează și lărgește înțelegerea unui subiect de către cititor.

- DE CE (WHY)

- Începeți cu **Despre**

- Oferiți context, faceți link către TOATE referințele relevante

- Discutați opțiunile și alternativele

- Nu dați instrucțiuni și nu oferiți referințe (faceți link către ele)

- Menționați necunoscutele, țintele în mișcare etc.

- **Despre** Titlu (titlu de nivel 1)

- Introducere (fără titlu)

- Cerințe preliminare opționale (titlu de nivel 2)

- Subtemă 1 (titlu de nivel 2)

- Concluzie (titlu de nivel 2)
    
    - **Limbajul explicațiilor**
    
    *The reason for x is because historically, y… (Motivul pentru x este că, din punct de vedere istoric, y…)*
    
    Explicați.
    
    *W is better than z, because… (W este mai bun decât z, deoarece…)*
    
    Oferiți judecăți și chiar opinii acolo unde este potrivit.
    
    *An x in system y is analogous to a w in system z. (Un x din sistemul y este analog cu un w din sistemul z.) However… (Totuși…)*
    
    Oferiți context care ajută cititorul.
    
    *Some users prefer w (because z). (Unii utilizatori preferă w, din cauza lui z.) This can be a good approach, but… (Aceasta poate fi o abordare bună, dar…)*
    
    Cântăriți alternativele.
    
    *An x interacts with a y as follows:… (Un x interacționează cu un y astfel:…)*
    
    Dezvăluiți secretele interne ale mecanismului, pentru a ajuta la înțelegerea motivului pentru care ceva face ceea ce face.

### 2\. Note de scriere/actualizare specifice AAPS

#### Autor & editor

Pentru scrierea/actualizarea documentației AAPS, considerați procesul ca fiind format din două etape. Acestea pot fi făcute de aceeași persoană în momente diferite sau de mai multe persoane.

Un **autor (de ex. dumneavoastră!)** scrie/editează o secțiune a documentației într-un ton conversațional concis, apoi o trece editorului.

**Editorul (de ex. un alt utilizator AAPS sau persoana care primește pull request-ul)** verifică respectarea ghidului de stil, editează secțiunea pentru claritate și accesibilitate, eliminând cât mai multe cuvinte (mai ales pentru secțiunile de tutorial și de ghid practic). Citirea textului cu voce tare poate ajuta.

#### Puncte generale AAPS

- Pentru valorile glicemiei, indicați atât mg/dL, cât și mmol/L la fiecare apariție (luați în considerare acest lucru și pentru capturile de ecran, dacă este posibil).

- Pentru consecvență, folosiți „AAPS” în loc de „Android APS”.

- Menționați clar versiunea de Android Studio/AAPS pentru care scrieți sau din care provin capturile de ecran.

### 3\. Referințe utile

<https://dev.readthedocs.io/en/latest/style-guide.html>

[Diátaxis (diataxis.fr)](https://diataxis.fr/)

[Exemple de ghiduri de stil pentru autori tehnici | Technical Writer HQ](https://technicalwriterhq.com/writing/technical-writing/technical-writer-style-guide/)

[Ghidul de scriere tehnică DigitalOcean | DigitalOcean](https://www.digitalocean.com/community/tutorials/digitalocean-s-technical-writing-guidelines)

[Top 10 sfaturi pentru stilul și tonul Microsoft - Microsoft Style Guide | Microsoft Learn](https://learn.microsoft.com/en-us/style-guide/top-10-tips-style-voice?source=recommendations)

<https://www.plainenglish.co.uk/how-to-write-in-plain-english.html>

<https://developers.google.com/style>

<https://www.mongodb.com/docs/meta/style-guide/screenshots/screenshot-guidelines/>