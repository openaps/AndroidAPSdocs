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
- **SMB on/off** — turn super-micro-boluses on or off while the scene is active. The scene does not change your **Enable SMB** setting: while it runs, the scene decides, and the setting applies again when the scene ends.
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

**Temporary target** — enter the target value. The **Load target from** buttons under it copy the target of one of your temp target presets. The scene keeps its own value: if you change the preset later, the scene does not change.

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

While a scene is active, the **Scenes** sheet of the bottom navigation stays available to start another scene:

![Panelen Scener medan en scen är aktiv](../images/v4/Scenes/scenes_sheet_active.png)

När varaktigheten tar slut av sig själv återställs ändringarna direkt, och banderollen ändras till **Scen avslutad** med knappen **Avfärda**. Avfärda tar bara bort banderollen från skärmen – själva scenen är redan slut, så automationsregler och en länkad scen fortsätter utan att vänta på den.

(scenes-change-running)=
### Changing the running scene

You do not have to end a scene to adjust it. While a scene runs, a card at the top of the **Scenes** sheet shows what it does now: the **profile percentage**, the **target**, **SMB** and the **end** time. To open the sheet, tap **Scenes** in the bottom navigation or tap the scene banner on the main screen.

- Change a value with **−** and **+**. The profile percentage moves in steps of 5. A changed value is shown in the accent colour.
- Tap **Apply**. As when you start a scene, you get a confirmation that lists the change before anything is applied.
- **End** ends the scene.

A value that the scene does not set shows what applies now. If you change it, it becomes part of the scene and ends with it. A scene without an end shows *Until you end it*: its end cannot be moved. Changing the end does not send anything new to the pump; a follow-up scene moves with the new end.

(scenes-ongoing)=
### The Ongoing scene

When no scene is running, the card at the top of the **Scenes** sheet is called **Ongoing** (*Change the profile percentage, the target or SMB for a while*). Tap it to open it, set the values you want and the end time, then tap **Start**. This starts a scene made of these values only:

- It is not saved in your list of scenes.
- It always has an end. The card proposes one hour from now; move it as you need.
- Once it runs, it behaves like any other scene: you can change it or end it from the same card.

Because of the Ongoing scene, the **Scenes** button of the bottom navigation is there even when you have not created any scene.

(scenes-locks)=
### What you cannot change while a scene runs

A running scene owns the temporary target and the profile, so that its end can undo what it set. While a scene runs:

- A **profile switch** or a **temporary target** on its own is refused, with the message *Scene "…" is running. Change it in the scene or end the scene first.* This is the same from the phone, **AAPSClient**, SMS commands and the watch. Change the value in the scene instead (see above), or end the scene.
- On the main screen, a tap on the profile or on the target opens the **Scenes** sheet instead of the Profile or Temporary Target screen.
- A **Hypo** temporary target is always allowed, and so is ending it. While a Hypo temp target runs, the target on the main screen opens the Temporary Target screen as usual.
- A bolus with an *Eating soon* temp target is still given. Only the temp target is left out, and the confirmation says *Temp target not set: scene "…" is running*.
- [Autotune](../AdvancedOptions/Autotune.md) keeps its tuned profile, but waits with the profile switch until the scene has ended.
- The **running mode** and the **Enable SMB** setting are not locked. Under **Enable SMB**, a note tells you when a scene decides SMB, for example *Scene Sport turns SMB off. This setting applies again when the scene ends.* When a scene turns SMB off, the loop result says *SMB turned off by scene …*. A scene can turn SMB on too, but your objectives, your pump, the running mode and max IOB can still forbid SMB.

---

## Starta scener från Automation

Du behöver inte starta en scen för hand – **Automation** kan köra den åt dig. När du lägger till en åtgärd i en automationsregel (**Hantera → Automation**) finns kategorin **Scener** i listan med åtgärder:

- **Kör scen** – aktiverar en scen när regelns utlösare gäller (till exempel vid en viss tid, när du kommer fram till en plats eller när blodsockret passerar ett gränsvärde).
- **Stop scene** — end a scene before its duration runs out, for example when you leave a place. It only ends the selected scene if that scene is the one running now, and it does not start the follow-up scene.
- **Aktivera scen** / **Inaktivera scen** – gör en scen tillgänglig (eller inte tillgänglig) utan att aktivera den.

![Åtgärderna i kategorin ”Scener” i listan med åtgärder i Automation](../images/v4/Scenes/automation_scene_action.png)

Automation kan också **reagera på** en scen: listan med utlösare har utlösaren **Scen**, så att en regel bara körs medan en viss scen är aktiv. Tillsammans med en scens **slutåtgärd** (återställa, avisera eller länka till en annan scen) kan scener på så sätt starta, följa på varandra och avslutas automatiskt.

While a scene runs, the Automation actions that start or stop a temp target, switch the profile or change the profile percentage do not run, because the scene owns these values. To let one rule switch from one scene to the next, or set a temp target after a scene, put **Stop scene** first in the rule's list of actions — see [the order of the actions](#Automations-order-of-actions).

---

## Scener med huvudenhet/klient och en klocka

Den **scen som är aktiv just nu synkroniseras** mellan alla dina parkopplade enheter – aktivera den på en telefon så visas den på de andra också.

A paired **client** (**AAPSClient**) can also activate, change or end a scene, and start the Ongoing scene: the request is sent to the **master**, which authors the confirmation and applies it on its own state. This needs the *Caregiver* [role](#client-master-control-roles) or higher, and the same **AAPS** version on both phones. Se [Styrning huvudenhet ↔ klient](../RemoteFeatures/ClientMasterControl.md) för hur det fungerar.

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
