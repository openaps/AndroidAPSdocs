(scenes)=
# Scener (förinställningar för olika situationer)

En **scen** är en förinställning med ett namn som utför **flera åtgärder på en gång**. Det kan till exempel vara en förinställning för *Sömn*, *Träning* eller *Sjukdag* som byter profil, ställer in ett tillfälligt målvärde, slår på eller av SMB och lägger till en Careportal-anteckning med ett enda tryck, om du vill under en bestämd tid.

```{contents} Table of contents
:depth: 2
:local: true
```

---

## Vad är en scen

I stället för att ändra flera saker för hand varje gång en situation återkommer, ställer du in dem en gång som en scen och aktiverar den med ett tryck. En scen kan innehålla alla dessa åtgärder:

- **Profilbyte** – byt profil och/eller ändra den med en procentsats (t.ex. 70 %).
- **Tillfälligt målvärde** – ställ in ett tillfälligt målvärde (t.ex. *Träning*, *Äta snart* eller ett eget värde).
- **SMB på/av** – slå på eller av supermikrobolusar medan scenen är aktiv. Scenen ändrar inte din inställning **Aktivera SMB**: medan den körs är det scenen som bestämmer, och inställningen gäller igen när scenen avslutas.
- **Körläge** – ändra körläget (t.ex. till ett mer försiktigt läge).
- **Careportal-anteckning** – registrera en händelse (t.ex. *Träning*, *Sjukdom*) så att den visas i grafen och i Nightscout.

En scen har också en **varaktighet** – en fast tid (minuter/timmar/dagar) eller *Obegränsad (avsluta manuellt)* – och en **slutåtgärd** som körs när scenen slutar: antingen en **avisering**, eller så kan den **länkas** till en annan scen (till exempel *Sjukdag → Träning*).

---

## Hantera scener

Öppna **Hantera → Scener** för att se, skapa, redigera, aktivera/inaktivera och ändra ordning på dina scener.

![Skärmen Scener](../images/v4/Scenes/scenes_list.png)

Varje scenkort visar:

- en **kryssruta** för att aktivera/inaktivera scenen,
- en **ikon** och ett **namn**,
- en sammanfattning – *”N åtgärder, varaktighet”* – och den **→ länkade scenen** om scenen leder vidare till en annan scen,
- och tre knappar: **▶ aktivera**, **✏️ redigera**, **🗑️ radera**.

Tryck på knappen **+** för att skapa en ny scen.

---

## Skapa eller redigera en scen

### Börja från en mall

För att **skapa** en scen trycker du på knappen **+** på skärmen Scener. Första steget är **Börja från en mall**: välj en färdig scen för en vanlig situation – *Träning*, *Sjukdag*, *Sjukdag — Kräkningar*, *Sömn*, *Natt efter träning*, *Innan måltid*, *Alkohol*, *Bilkörning*, *Bad*, *Lutealfas*, *Varmt väder*, *Medicinskt ingrepp* – eller börja från en *Tom* scen. Varje mall **fyller i de rekommenderade åtgärderna i förväg**, och du kan justera allt i nästa steg. Mallen *Sömn* varar till exempel i 8 timmar och ställer in ett tillfälligt målvärde: den väljer din förinställning för tillfälligt målvärde *Anpassad* om du har en, annars väljer du en förinställning i steget *Tillfälligt målvärde*.

![”Börja från en mall” – välj en startpunkt](../images/v4/Scenes/templates_picker.png)

När du har valt en mall förklaras dess syfte – *när* och *varför* du ska använda den – innan du går vidare:

![Förklaringen till en mall](../images/v4/Scenes/template_explanation.png)

### Gå igenom åtgärderna steg för steg

Resten av redigeraren är en kort guide **steg för steg**. Varje steg är en typ av åtgärd med ett reglage *”Inkludera … i scenen”*. Slå bara på det för de åtgärder som scenen ska utföra, och låt resten vara avslagna.

![Redigeraren för scener – steget Profilbyte](../images/v4/Scenes/scene_editor.png)

Gå igenom stegen med **Nästa**/**Tillbaka**: *Profilbyte*, *Tillfälligt målvärde*, *SMB*, *Körläge*, *Careportal-anteckning*, sedan **varaktigheten**, **slutåtgärden** (avisering eller länk till en annan scen) och till sist scenens **namn och ikon**. Spara när du är klar. (För att **redigera** en befintlig scen trycker du på dess knapp **✏️** – då kommer du direkt till dessa steg.)

Varje steg börjar med en kort förklaring av vad åtgärden gör. Så här ser stegen ut, här med mallen *Träning*:

**Tillfälligt målvärde** – ange målvärdet. Knapparna **Hämta målvärde från** under det kopierar målvärdet från en av dina förinställningar för tillfälliga målvärden. Scenen behåller sitt eget värde: om du ändrar förinställningen senare ändras inte scenen.

![Steget Tillfälligt målvärde](../images/v4/Scenes/scene_editor_step3.png)

**SMB** – aktivera eller inaktivera SMB medan scenen är aktiv:

![Steget SMB](../images/v4/Scenes/scene_editor_step4.png)

**Körläge** – ändra körläget om du vill:

![Steget Körläge](../images/v4/Scenes/scene_editor_step5.png)

**Careportal** – händelsetypen och anteckningen som ska registreras:

![Steget Careportal](../images/v4/Scenes/scene_editor_step6.png)

**Varaktighet** – hur länge scenen är aktiv; 0 betyder tills du själv avslutar den:

![Steget Varaktighet](../images/v4/Scenes/scene_editor_step7.png)

**Uppföljningsscen** – om du vill, den scen som startar när denna scen slutar:

![Steget Uppföljningsscen](../images/v4/Scenes/scene_editor_followup.png)

**Scen** – namnet och ikonen. Tryck på **Slutför** för att spara:

![Steget med namn och ikon](../images/v4/Scenes/scene_editor_step9.png)

---

## Aktivera en scen

Aktivera en scen från listan **Scener** (knappen **▶**) eller från **Scener** i den nedre navigeringen. I panelen **Scener** i den nedre navigeringen visar varje scen samma sammanfattning som i listan Scener. **Pennan** högst upp i panelen öppnar **Hantera → Scener**, där du skapar eller redigerar dina scener.

![Panelen Scener i den nedre navigeringen](../images/v4/Scenes/scenes_sheet.png)

Om [bolusskydd](#Preferences-protection) är på frågar **AAPS** efter det innan en scen startar eller avslutas. För att ändra en scen krävs i stället [skydd för inställningar](#Preferences-settings-protection).

Innan något utförs får du en **bekräftelse** som visar exakt vad scenen kommer att göra, så att du kan kontrollera det:

![Bekräftelse av en scen, med en lista över åtgärderna som ingår](../images/v4/Scenes/scene_confirmation.png)

Om scenen leder vidare till en annan scen slutar bekräftelsen med **→** och namnet på uppföljningsscenen, på samma sätt som i listan Scener.

När du startar scenen från **Scener** i den nedre navigeringen är bekräftelsen en enklare dialogruta med samma lista över åtgärder. Tryck på **OK** för att aktivera:

![Bekräftelse av en scen som startas från den nedre navigeringen](../images/v4/Scenes/scene_confirmation_from_sheet.png)

När du har bekräftat utförs åtgärderna, och den **aktiva scenen** visas högst upp på huvudskärmen med knappen **Avsluta scen**. Om scenen leder vidare till en annan scen visar banderollen också namnet på uppföljningsscenen:

![Banderollen för aktiv scen på huvudskärmen, med knappen Avsluta scen](../images/v4/Scenes/scene_active_banner.png)

Scenens åtgärder gäller tills:

- dess **varaktighet** tar slut (**slutåtgärden** körs – en avisering, eller nästa scen startar), eller
- du trycker på **Avsluta scen** för att avsluta den manuellt. Om scenen leder vidare till en annan scen får du två val: **Hoppa till** uppföljningsscenen (den aktiva scenen avslutas och uppföljningsscenen startar nu), eller **Avsluta scen** (den aktiva scenen avslutas och uppföljningsscenen startar inte).

En scen utan uppföljningsscen ber dig bara att bekräfta:

![Dialogrutan Avsluta scen](../images/v4/Scenes/scene_end_dialog.png)

När en scen avslutas **återställs** ändringarna som den gjorde (till exempel profilbytet och det tillfälliga målvärdet som den startade). Dialogrutan **Avsluta scen** visar vad som kommer att ångras, till exempel *Avbryt tillfälligt målvärde*, *Återställ profilbyte*, *Återaktivera SMB* eller *Avbryt åsidosättande av körläge*. Careportal-poster som scenen har skapat finns kvar: dialogrutan visar då *Careportal-poster återställs inte*. Bekräftelsen frågar *Avsluta scen "..." och återställ ändringar?* och listar vad som kommer att återställas, en rad per ändring: till exempel *Avbryt tillfälligt målvärde*, *Återställ profilbyte*, *Återaktivera SMB* eller *Avbryt åsidosättande av körläge*. Careportal-anteckningar finns kvar: listan slutar då med *Careportal-poster återställs inte*. Du får samma bekräftelse oavsett om du avslutar scenen från banderollen på huvudskärmen eller från skärmen Scener.

Medan en scen är aktiv finns panelen **Scener** i den nedre navigeringen kvar, så att du kan starta en annan scen:

![Panelen Scener medan en scen är aktiv](../images/v4/Scenes/scenes_sheet_active.png)

När varaktigheten tar slut av sig själv återställs ändringarna direkt, och banderollen ändras till **Scen avslutad** med knappen **Avfärda**. Avfärda tar bara bort banderollen från skärmen – själva scenen är redan slut, så automationsregler och en länkad scen fortsätter utan att vänta på den.

(scenes-change-running)=
### Ändra scenen som körs

Du behöver inte avsluta en scen för att justera den. Medan en scen körs visar ett kort högst upp i panelen **Scener** vad den gör just nu: **procent av profil**, **målvärdet**, **SMB** och **sluttiden**. För att öppna panelen trycker du på **Scener** i den nedre navigeringen eller på scenens banderoll på huvudskärmen.

- Ändra ett värde med **−** och **+**. Procent av profil ändras i steg om 5. Ett ändrat värde visas i accentfärgen.
- Tryck på **Använd**. Precis som när du startar en scen får du en bekräftelse som listar ändringen innan något tillämpas.
- **Avsluta** avslutar scenen.

Ett värde som scenen inte ställer in visar det som gäller just nu. Om du ändrar det blir det en del av scenen och upphör tillsammans med den. En scen utan slut visar *Tills du avslutar den*: dess slut kan inte flyttas. När du ändrar slutet skickas inget nytt till pumpen; en uppföljningsscen flyttas med det nya slutet.

(scenes-ongoing)=
### Scenen Pågående

När ingen scen körs heter kortet högst upp i panelen **Scener** **Pågående** (*Ändra profilprocenten, målet eller SMB för en tid*). Tryck på det för att öppna det, ställ in de värden du vill ha och sluttiden, och tryck sedan på **Starta**. Då startas en scen som bara består av dessa värden:

- Den sparas inte i din lista med scener.
- Den har alltid ett slut. Kortet föreslår en timme från nu; flytta det efter behov.
- När den väl körs fungerar den som vilken annan scen som helst: du kan ändra eller avsluta den från samma kort.

Tack vare scenen Pågående finns knappen **Scener** i den nedre navigeringen även när du inte har skapat någon scen.

(scenes-locks)=
### Det här kan du inte ändra medan en scen körs

En scen som körs äger det tillfälliga målvärdet och profilen, så att den kan ångra det den har ställt in när den slutar. Medan en scen körs:

- Ett **profilbyte** eller ett **tillfälligt målvärde** för sig nekas, med meddelandet *Scen ”…” körs. Ändra den i scenen eller avsluta scenen först.* Det är likadant från telefonen, **AAPSClient**, SMS-kommandon och klockan. Ändra värdet i scenen i stället (se ovan), eller avsluta scenen.
- På huvudskärmen öppnar ett tryck på profilen eller på målvärdet panelen **Scener** i stället för skärmen Profil eller Tillfälligt målvärde.
- Ett tillfälligt målvärde **Hypo** är alltid tillåtet, och det är också att avsluta det. Medan ett tillfälligt målvärde Hypo pågår öppnar målvärdet på huvudskärmen skärmen Tillfälligt målvärde som vanligt.
- En bolus med ett tillfälligt målvärde *Äta snart* ges ändå. Bara det tillfälliga målvärdet utelämnas, och bekräftelsen säger *Tillfälligt målvärde ej satt: scenen ”…” körs*.
- [Autotune](../AdvancedOptions/Autotune.md) behåller sin justerade profil, men väntar med profilbytet tills scenen har avslutats.
- **Körläget** och inställningen **Aktivera SMB** är inte låsta. Under **Aktivera SMB** talar en anmärkning om när en scen bestämmer över SMB, till exempel *Scen Träning stänger av SMB. Denna inställning gäller igen när scenen avslutas.* När en scen stänger av SMB säger loopens resultat *SMB avstängt av scen …*. En scen kan också slå på SMB, men dina mål, din pump, körläget och max IOB kan fortfarande förbjuda SMB.

---

## Starta scener från Automation

Du behöver inte starta en scen för hand – **Automation** kan köra den åt dig. När du lägger till en åtgärd i en automationsregel (**Hantera → Automation**) finns kategorin **Scener** i listan med åtgärder:

- **Kör scen** – aktiverar en scen när regelns utlösare gäller (till exempel vid en viss tid, när du kommer fram till en plats eller när blodsockret passerar ett gränsvärde).
- **Stoppa scen** – avslutar en scen innan dess tid har gått ut, till exempel när du lämnar en plats. Den avslutar den valda scenen bara om det är den scen som körs just nu, och den startar inte uppföljningsscenen.
- **Aktivera scen** / **Inaktivera scen** – gör en scen tillgänglig (eller inte tillgänglig) utan att aktivera den.

![Åtgärderna i kategorin ”Scener” i listan med åtgärder i Automation](../images/v4/Scenes/automation_scene_action.png)

Automation kan också **reagera på** en scen: listan med utlösare har utlösaren **Scen**, så att en regel bara körs medan en viss scen är aktiv. Tillsammans med en scens **slutåtgärd** (återställa, avisera eller länka till en annan scen) kan scener på så sätt starta, följa på varandra och avslutas automatiskt.

Medan en scen körs körs inte de åtgärder i Automation som startar eller avbryter ett tillfälligt målvärde, byter profil eller ändrar procent av profil, eftersom scenen äger dessa värden. Om en enda regel ska byta från en scen till nästa, eller ställa in ett tillfälligt målvärde efter en scen, lägger du **Stoppa scen** först i regelns lista med åtgärder – se [åtgärdernas ordning](#Automations-order-of-actions).

---

## Scener med huvudenhet/klient och en klocka

Den **scen som är aktiv just nu synkroniseras** mellan alla dina parkopplade enheter – aktivera den på en telefon så visas den på de andra också.

En parkopplad **klient** (**AAPSClient**) kan också aktivera, ändra eller avsluta en scen och starta scenen Pågående: begäran skickas till **huvudenheten**, som skapar bekräftelsen och tillämpar den på sitt eget tillstånd. Detta kräver [rollen](#client-master-control-roles) *Vårdgivare* eller högre, och samma version av **AAPS** på båda telefonerna. Se [Styrning huvudenhet ↔ klient](../RemoteFeatures/ClientMasterControl.md) för hur det fungerar.

(scenes-from-watch)=
### Från en Wear OS-klocka

Scener finns på en **Wear OS-klocka** som brickan **Scen** (tile). Svep till brickan **Scen** bland klockans brickor (lägg först till den från listan över brickor om den inte finns där ännu) och tryck på den scen som du vill starta:

![Brickan Scen på en Wear OS-klocka](../images/v4/Scenes/scene_watch_tile.png)

Brickan har fyra platser. Som standard fylls varje plats **automatiskt** med nästa av dina aktiverade scener, i samma ordning som på telefonen. Om du vill välja själv **trycker du länge på brickan** och öppnar dess inställningar: för var och en av de fyra platserna kan du behålla **Automatisk**, fästa en **viss scen** eller välja **Inget** för att lämna platsen tom. En plats som är fäst vid en scen som sedan har raderats eller inaktiverats visar **Ej tillgänglig** – välj en annan scen för den.

Klockan visar sedan en bekräftelse – tryck på **✓** för att aktivera, eller svep tillbaka för att avbryta:

![Bekräfta en scen på klockan](../images/v4/Scenes/scene_watch_confirm.png)

Precis som på en klient är det **huvudenheten som skapar bekräftelsen och kör scenen**. Klockan skickar bara vidare begäran (via klienttelefonen, om klockan är parkopplad med en klient).

Medan en scen körs – eller medan dess banderoll **Scen avslutad** fortfarande visas på telefonen – visar brickan knappen **Avsluta** med scenens namn under. Tryck på den för att avsluta den aktiva scenen, eller för att ta bort banderollen som finns kvar, direkt från handleden.

Om den pågående scenen leder vidare till en annan scen visar brickan också knappen **Hoppa över** med namnet på uppföljningsscenen under. Det är samma två val som på telefonen:

- **Avsluta** – den aktiva scenen avslutas. Bekräftelsen talar om att uppföljningsscenen inte startar.
- **Hoppa över** – den aktiva scenen avslutas och uppföljningsscenen startar nu. Bekräftelsen visar namnen på båda scenerna.

Klockans [skärm Loopstatus](#WearOsSmartwatch-loop-status) visar också den aktiva scenen, hur lång tid som är kvar och dess uppföljningsscen.

---


<!-- =====================================================================
     Screenshots captured from a real master device:
       - scenes_list.png        (Manage → Scenes management list)
       - templates_picker.png   (create: "Start from template" picker)
       - template_explanation.png (create: chosen template's explanation)
       - scene_editor.png       (scene editor, Profile switch step)
       - scene_confirmation.png (scene activation confirmation — also used on the Client/Master page)
       - scene_active_banner.png (overview active-scene banner with the End Scene button)
       - automation_scene_action.png (Automation action picker — Scenes category)
       - scene_watch_tile.png    (Wear OS Scene tile)
       - scene_watch_confirm.png (Wear OS scene confirmation)
     Maintainers: relocate page + images and fix cross-links as needed.
     ===================================================================== -->
