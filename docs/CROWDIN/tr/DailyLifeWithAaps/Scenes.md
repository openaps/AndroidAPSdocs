(scenes)=
# Senaryolar (duruma göre ön ayarlar)

**Senaryo**, **birkaç eylemi tek seferde** uygulayan, adı olan bir ön ayardır — örneğin profilinizi değiştiren, geçici bir hedef koyan, SMB'yi açıp kapatan ve tek dokunuşla bir careportal notu ekleyen bir *Uyku*, *Egzersiz* veya *Hastalık Günü* ön ayarı; isterseniz belirli bir süre için.

```{contents} Table of contents
:depth: 2
:local: true
```

---

## Senaryo nedir

Tekrarlanan bir durum her ortaya çıktığında birkaç şeyi elle değiştirmek yerine, bunları bir kez senaryo olarak ayarlarsınız ve tek dokunuşla etkinleştirirsiniz. Bir senaryo şu eylemlerin herhangi birini bir araya getirebilir:

- **Profil değişimi** — profili değiştirir ve/veya yüzde ile ölçeklendirir (ör. %70).
- **Geçici hedef** — bir geçici hedef koyar (ör. *Aktivite*, *Yakında Yenecek* veya özel bir değer).
- **SMB on/off** — turn super-micro-boluses on or off while the scene is active. The scene does not change your **Enable SMB** setting: while it runs, the scene decides, and the setting applies again when the scene ends.
- **Döngü modu** — çalışma modunu değiştirir (ör. daha temkinli bir moda).
- **Careportal notu** — bir olayı kaydeder (ör. *Egzersiz*, *Hastalık*), böylece olay grafikte ve Nightscout'ta görünür.

Bir senaryonun ayrıca bir **süresi** — sabit bir süre (dakika/saat/gün) veya *Belirsiz (manuel sonlandırma)* — ve bittiğinde çalışan bir **bitiş eylemi** vardır: ya bir **bildirim** gösterilir ya da senaryo başka bir senaryoya **bağlanır** (örneğin *Hastalık Günü → Egzersiz*).

---

## Senaryoları yönetme

Senaryolarınızı görmek, oluşturmak, düzenlemek, etkinleştirmek/devre dışı bırakmak ve yeniden sıralamak için **Yönet → Senaryolar** ekranını açın.

![Senaryolar yönetim ekranı](../images/v4/Scenes/scenes_list.png)

Her senaryo kartında şunlar vardır:

- senaryoyu etkinleştirmek/devre dışı bırakmak için bir **onay kutusu**,
- bir **simge** ve **ad**,
- bir özet — *“N eylem, süre”* — ve senaryo başka bir senaryoya bağlanıyorsa **→ bağlı senaryo**,
- ve üç düğme: **▶ etkinleştir**, **✏️ düzenle**, **🗑️ sil**.

Yeni bir senaryo oluşturmak için **+** düğmesine dokunun.

---

## Senaryo oluşturma veya düzenleme

### Bir şablondan başlama

Bir senaryo **oluşturmak** için Senaryolar ekranındaki **+** düğmesine dokunun. İlk adım **Bir şablondan başla** adımıdır: sık görülen bir durum için hazır bir senaryo seçin — *Egzersiz*, *Hastalık Günü*, *Hastalık Günü — Kusma*, *Uyku*, *Egzersiz Sonrası Gece*, *Yemek öncesi*, *Alkol*, *Araç kullanmak*, *Banyo yapma*, *Luteal Evre*, *Sıcak Hava*, *Tıbbi Prosedür* — veya *Boş* bir senaryodan başlayın. Her şablon **önerilen eylemleri önceden doldurur** ve sonraki adımlarda her şeyi değiştirebilirsiniz. Örneğin *Uyku* şablonu 8 saat sürer ve bir geçici hedef ayarlar: *Özel* geçici hedef ön ayarınız varsa onu seçer; yoksa *Geçici hedef* adımında bir ön ayar seçersiniz.

![“Bir şablondan başla” — bir başlangıç noktası seçin](../images/v4/Scenes/templates_picker.png)

Bir şablon seçtikten sonra, devam etmeden önce şablonun amacı — *ne zaman* ve *neden* kullanılacağı — açıklanır:

![Bir şablonun açıklaması](../images/v4/Scenes/template_explanation.png)

### Eylemleri adım adım geçme

Düzenleyicinin geri kalanı kısa, **adım adım** ilerleyen bir sihirbazdır. Her adım, *“Senaryoya … dahil et”* anahtarı olan bir eylem türüdür — anahtarı yalnızca bu senaryonun yapmasını istediğiniz eylemler için açın, diğerlerini kapalı bırakın.

![Senaryo düzenleyicisi — Profil değişimi adımı](../images/v4/Scenes/scene_editor.png)

Adımları **İleri**/**Geri** ile geçin: *Profil değişimi*, *Geçici hedef*, *SMB*, *Döngü modu*, *Careportal notu*, ardından **süre**, **bitiş eylemi** (bildirim veya başka bir senaryoya bağlanma) ve son olarak senaryonun **adı ve simgesi**. Bitirdiğinizde kaydedin. (Mevcut bir senaryoyu **düzenlemek** için onun **✏️** düğmesine dokunun — doğrudan bu adımlara gidersiniz.)

Her adım, eylemin ne yaptığını anlatan kısa bir açıklama ile başlar. Adımlar şöyle görünür, burada *Egzersiz* şablonu ile:

**Temporary target** — enter the target value. The **Load target from** buttons under it copy the target of one of your temp target presets. The scene keeps its own value: if you change the preset later, the scene does not change.

![Geçici hedef adımı](../images/v4/Scenes/scene_editor_step3.png)

**SMB** — senaryo etkin olduğu sürece SMB'yi etkinleştirin veya devre dışı bırakın:

![SMB adımı](../images/v4/Scenes/scene_editor_step4.png)

**Çalışma modu** — isterseniz döngü modunu değiştirin:

![Çalışma modu adımı](../images/v4/Scenes/scene_editor_step5.png)

**Careportal** — kaydedilecek olay türü ve not:

![Careportal adımı](../images/v4/Scenes/scene_editor_step6.png)

**Süre** — senaryonun ne kadar etkin kalacağı; 0, siz kendiniz sonlandırana kadar demektir:

![Süre adımı](../images/v4/Scenes/scene_editor_step7.png)

**Devam senaryosu** — isterseniz bu senaryo bittiğinde başlayacak senaryo:

![Devam senaryosu adımı](../images/v4/Scenes/scene_editor_followup.png)

**Senaryo** — ad ve simge. Kaydetmek için **Bitir** düğmesine basın:

![Ad ve simge adımı](../images/v4/Scenes/scene_editor_step9.png)

---

## Bir senaryoyu etkinleştirme

Bir senaryoyu **Senaryolar** listesinden (**▶** düğmesi) veya alt gezinme çubuğundaki **Senaryolar** girdisinden etkinleştirin. Alt gezinme çubuğunun **Senaryolar** panelinde her senaryo, Senaryolar listesindeki aynı özeti gösterir. Panelin üstündeki **kalem**, senaryolarınızı oluşturmak veya düzenlemek için **Yönet → Senaryolar** ekranını açar.

![Alt gezinme çubuğunun Senaryolar paneli](../images/v4/Scenes/scenes_sheet.png)

[Bolus koruması](#Preferences-protection) açıksa, **AAPS** bir senaryo başlamadan veya bitmeden önce bunu sorar. Bir senaryoyu değiştirmek için ise [ayar koruması](#Preferences-settings-protection) gerekir.

Herhangi bir şey uygulanmadan önce, senaryonun tam olarak ne yapacağını listeleyen bir **onay** görürsünüz, böylece kontrol edebilirsiniz:

![Bir araya getirilen eylemleri listeleyen senaryo etkinleştirme onayı](../images/v4/Scenes/scene_confirmation.png)

Senaryo başka bir senaryoya bağlanıyorsa, onay **→** ve devam senaryosunun adı ile biter; Senaryolar listesinde gösterildiği gibi.

Senaryoyu alt gezinme çubuğunun **Senaryolar** girdisinden başlattığınızda, onay aynı eylem listesini içeren daha basit bir iletişim kutusudur. Etkinleştirmek için **Tamam** düğmesine basın:

![Alt gezinme çubuğundan başlatıldığında senaryo onayı](../images/v4/Scenes/scene_confirmation_from_sheet.png)

Onayladıktan sonra eylemler uygulanır ve **etkin senaryo**, genel bakış ekranının üstünde bir **Senaryoyu sonlandır** düğmesi ile gösterilir. Senaryo başka bir senaryoya bağlanıyorsa, şerit devam senaryosunun adını da gösterir:

![Genel bakış ekranındaki etkin senaryo şeridi ve Senaryoyu sonlandır düğmesi](../images/v4/Scenes/scene_active_banner.png)

Senaryonun eylemleri şu durumlardan biri olana kadar geçerli kalır:

- **süresi** biter (**bitiş eylemi** çalışır — bir bildirim veya bir sonraki senaryoya bağlanma) veya
- elle sonlandırmak için **Senaryoyu sonlandır** düğmesine dokunursunuz. Senaryo başka bir senaryoya bağlanıyorsa iki seçeneğiniz vardır: devam senaryosuna **Atla** (etkin senaryo biter ve devam senaryosu hemen başlar) veya **Senaryoyu sonlandır** (etkin senaryo biter ve devam senaryosu başlamaz).

Devam senaryosu olmayan bir senaryo yalnızca onay ister:

![Senaryoyu sonlandır iletişim kutusu](../images/v4/Scenes/scene_end_dialog.png)

Bir senaryoyu sonlandırmak, senaryonun yaptığı değişiklikleri **geri alır** (örneğin başlattığı profil değişimini ve geçici hedefi). **Senaryoyu sonlandır** penceresi neyin geri alınacağını listeler, örneğin *Geçici hedefi iptal et*, *Profil değişikliğini geri al*, *SMB'yi yeniden etkinleştir* veya *Çalışma modu geçersiz kılmasını iptal et*. Senaryonun oluşturduğu Careportal kayıtları kalır: pencere bu durumda *CarePortal kayıtları geri alınmayacaktır* der. Onay penceresi *"..." senaryosu sonlandırılıp değişiklikler geri alınsın mı?* diye sorar ve geri alınacakları her değişiklik için bir satır olarak listeler: örneğin *Geçici hedefi iptal et*, *Profil değişikliğini geri al*, *SMB'yi yeniden etkinleştir* veya *Çalışma modu geçersiz kılmasını iptal et*. Careportal notları kalır: bu durumda liste *CarePortal kayıtları geri alınmayacaktır* ile biter. Senaryoyu ana ekrandaki şeritten de Senaryolar ekranından da sonlandırsanız aynı onay penceresini görürsünüz.

While a scene is active, the **Scenes** sheet of the bottom navigation stays available to start another scene:

![Bir senaryo etkinken Senaryolar paneli](../images/v4/Scenes/scenes_sheet_active.png)

Süre kendiliğinden dolduğunda değişiklikler hemen geri alınır ve şerit, bir **Kapat** düğmesi ile **Senaryo sonlandı** olarak değişir. Kapatmak yalnızca şeridi ekrandan kaldırır — senaryonun kendisi zaten bitmiştir, bu yüzden otomasyon kuralları ve bağlı bir senaryo onu beklemeden devam eder.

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

## Senaryoları Otomasyon ile tetikleme

Bir senaryonun elle başlatılması gerekmez — **Otomasyon** onu sizin için çalıştırabilir. Bir otomasyon kuralına eylem eklediğinizde (**Yönet → Otomasyon**), eylem seçicide bir **Senaryolar** kategorisi vardır:

- **Senaryoyu çalıştır** — kuralın tetikleyicileri çalıştığında bir senaryoyu etkinleştirir (örneğin belirli bir saatte, bir yere vardığınızda veya glikoz bir eşiği geçtiğinde).
- **Stop scene** — end a scene before its duration runs out, for example when you leave a place. It only ends the selected scene if that scene is the one running now, and it does not start the follow-up scene.
- **Senaryoyu etkinleştir** / **Senaryoyu devre dışı bırak** — bir senaryoyu etkinleştirmeden kullanılabilir (veya kullanılamaz) yapar.

![Otomasyon eylem seçicisindeki “Senaryolar” eylemleri](../images/v4/Scenes/automation_scene_action.png)

Otomasyon bir senaryoya **tepki de verebilir**: tetikleyici listesinde bir **Senaryo** tetikleyicisi vardır, böylece bir kural yalnızca belirli bir senaryo etkinken çalışabilir. Bir senaryonun **bitiş eylemi** (geri alma, bildirim veya başka bir senaryoya bağlanma) ile birlikte bu, senaryoların otomatik olarak başlamasını, birbirini izlemesini ve bitmesini sağlar.

While a scene runs, the Automation actions that start or stop a temp target, switch the profile or change the profile percentage do not run, because the scene owns these values. To let one rule switch from one scene to the next, or set a temp target after a scene, put **Stop scene** first in the rule's list of actions — see [the order of the actions](#Automations-order-of-actions).

---

## Ana birim/İstemci ve saat ile senaryolar

**O anda etkin olan senaryo, eşleştirilmiş tüm cihazlarınız arasında eşitlenir** — bir telefonda etkinleştirin, diğerleri de onu gösterir.

A paired **client** (**AAPSClient**) can also activate, change or end a scene, and start the Ongoing scene: the request is sent to the **master**, which authors the confirmation and applies it on its own state. This needs the *Caregiver* [role](#client-master-control-roles) or higher, and the same **AAPS** version on both phones. Bunun nasıl çalıştığını öğrenmek için bkz. [Ana birim ↔ İstemci kontrolü](../RemoteFeatures/ClientMasterControl.md).

(scenes-from-watch)=
### Wear OS saatinden

Senaryolar, bir **Wear OS saatinde** **Senaryo paneli** olarak kullanılabilir. Saatin panel karuselinde **Senaryo** paneline kaydırın (henüz orada değilse önce karuselin panel listesinden ekleyin) ve başlatmak istediğiniz senaryoya dokunun:

![Wear OS saatinde Senaryo paneli](../images/v4/Scenes/scene_watch_tile.png)

Kutucukta dört yer vardır. Varsayılan olarak her yer, telefondaki sıralarına göre etkin senaryolarınızdan bir sonrakiyle **otomatik olarak** dolar. Kendiniz seçmek için **panele uzun basın** ve ayarlarını açın: dört yerin her biri için **Otomatik** ayarını koruyabilir, **belirli bir senaryoyu** sabitleyebilir veya yeri boş bırakmak için **Hiçbiri** seçebilirsiniz. Sabitlendiği senaryo sonradan silinmiş veya devre dışı bırakılmış bir yer **Mevcut değil** gösterir — o yer için başka bir senaryo seçin.

Saat ardından bir onay gösterir — etkinleştirmek için **✓** simgesine dokunun veya iptal etmek için geri kaydırın:

![Saatte bir senaryoyu onaylama](../images/v4/Scenes/scene_watch_confirm.png)

Tıpkı istemcide olduğu gibi, **onayı ana birim oluşturur ve senaryoyu ana birim çalıştırır**; saat yalnızca isteği iletir (saat bir istemciyle eşleştirilmişse istemci telefon üzerinden).

Bir senaryo çalışırken — veya telefonda hâlâ **Senaryo sonlandı** şeridi görünürken — panel, altında senaryonun adı olan bir **Sonlandır** düğmesi gösterir. Etkin senaryoyu sonlandırmak veya kalan şeridi temizlemek için bileğinizden ona dokunun.

Çalışan senaryo başka bir senaryoya bağlanıyorsa, panel ayrıca altında devam senaryosunun adı olan bir **Atla** düğmesi gösterir. Bunlar telefondaki iki seçeneğin aynısıdır:

- **Sonlandır** — etkin senaryo biter. Onay, devam senaryosunun başlamayacağını söyler.
- **Atla** — etkin senaryo biter ve devam senaryosu hemen başlar. Onay iki senaryonun da adını gösterir.

Saatin [Döngü durumu ekranı](#WearOsSmartwatch-loop-status) da etkin senaryoyu, kalan süresini ve devam senaryosunu gösterir.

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
