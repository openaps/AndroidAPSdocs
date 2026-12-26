(aapsclient-app)=
# AAPSClient uygulaması

**AAPSClient**, **AAPS**'in yardımcı uygulamasıdır: ikinci bir telefon (genellikle bir bakım verenin telefonu) için, **AAPS** kullanan kişiyi **takip eden** bir uygulamadır. **AAPS** 4 sürümünden itibaren bakım veren, imzalı komutlarla döngüyü uzaktan **kontrol** da edebilir. İki telefon **Nightscout** siteniz üzerinden iletişim kurar; telefonlar arasında doğrudan bağlantı gerekmez.

```{admonition} Wording used on this page
:class: note
- **İstemci** = **AAPSClient** çalıştıran telefon.
- **Ana birim** = pompaya sahip olan ve döngüyü çalıştıran ana **AAPS** telefonu.
```

```{admonition} Which devices can run AAPSClient?
:class: note
**AAPS** 4 sürümünden itibaren **AAPSClient**, Android telefon ve tabletlerde, Wear OS saatlerde ve bilgisayarlarda (Windows, Mac ve Linux) çalışır. iPhone için hazır bir indirme yoktur: uygulamayı kendiniz oluşturursunuz. Bkz. [cihaza göre indirmeler tablosu](#aapsclient-platforms).
```

```{contents} Table of contents
:depth: 2
:local: true
```

## AAPSClient nedir (ve ne değildir)

**AAPSClient**, **AAPS** gibi görünür ve hissettirir, ancak **kendi döngüsü yoktur**:

- **APS algoritması**, **Görevler** ve **pompa sürücüleri** içermez; asla kendi başına doz vermez.
- Yalnızca ana uygulamanın kullandığı eklentiler (**SMS Komünikatör**, **Tidepool**, **Open Humans**) da dahil değildir.
- *İçerdikleri*: **NSClientV3** senkronizasyonu, KŞ kaynağı eklentileri, **xDrip+** yayını ve **Wear OS** / **Garmin** bağlayıcıları; yani takip etmek ve komutları iletmek için gereken her şey. İstemciye bağlı bir **Garmin** saat verileri gösterebilir, ancak gönderdiği karbonhidratlar girilmez ve pompayı bağlayamaz veya bağlantısını kesemez: istemci bir mesaj gösterir ve bunları bunun yerine **AAPS**'te girersiniz.

**AAPSClient**'tan başlattığınız her şey kontrol edilir, sınırlanır, onaylanır ve **ana birim tarafından yürütülür** (pompanın bağlı olduğu telefon). Ayrı [Ana birim ↔ İstemci kontrolü](ClientMasterControl.md) sayfası bunun nasıl çalıştığını açıklar: iki telefonun nasıl eşleştirileceği, ana birimin gördüğünüz onay metnini nasıl yazdığı, istemcide başlatılan bir bolusun nasıl verildiği ve ana birim çevrimdışıyken ne olduğu.

## Sürümler: AAPSClient, AAPSClient2 ve AAPSClient3

Aynı takipçi telefona yan yana en fazla üç istemci uygulaması yüklenebilir; her biri **farklı** bir kişiyi takip eder: **AAPSClient** (sarı baykuş simgesi), **AAPSClient2** (mavi baykuş) ve **AAPS** 4 sürümünde yeni olan **AAPSClient3** (yeşil baykuş). İşlevleri aynıdır. Onları birbirinden ayırt edebilmeniz için yalnızca adları ve renkleri farklıdır (uygulama simgesi, widget arka planı ve ana ekrandaki durum bölümü). Her uygulama kendi ana birimiyle eşleştirilir. Ayrıntılar için bkz. [AAPSClient, AAPSClient2 ve AAPSClient3 hakkında](#remotecontrol-aapsclient-versions).

(aapsclient-platforms)=
## Uygulamayı edinme

Tüm hazır dosyalar, [GitHub](https://github.com/nightscout/AndroidAPS/releases/)'daki en son sürümün *Assets* (dosyalar) listesindedir (listeyi açmak için sürümün altındaki *Assets*'e tıklayın). Tabloda *x.y.z* sürüm numarası anlamına gelir. Cihazınıza uyan dosyayı seçin:

| Cihaz                       | İndirilecek dosya                   | Notlar                                                                                                                                                                            |
| --------------------------- | ----------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Android telefon veya tablet | `app-aapsclient-release_x.y.z.apk`  | Ana uygulama gibi yükleyin: bkz. [AAPSClient'in indirilmesi ve yüklenmesi](#RemoteControl_aapsclient) ve [Aktarma ve yükleme](../SettingUpAaps/TransferringAndInstallingAaps.md). |
| Wear OS saat                | `wear-aapsclient-release_x.y.z.apk` | Telefondaki AAPSClient uygulamasıyla birlikte kullanılır. Bkz. [Wear OS akıllı saat](../WearOS/WearOsSmartwatch.md).                                                              |
| Windows bilgisayar          | `AAPSClient-x.y.z.msi`              | Yüklemek için dosyayı açın.                                                                                                                                                       |
| Mac                         | `AAPSClient-x.y.z.dmg`              | Tablonun altındaki macOS notuna bakın.                                                                                                                                            |
| Linux (Debian, Ubuntu)      | `aapsclient_x.y.z_amd64.deb`        | Paket yöneticinizle yükleyin.                                                                                                                                                     |
| iPhone                      | yok                                 | App Store sürümü ve indirme yoktur. Uygulamayı kendiniz oluşturursunuz, bkz. [iPhone'da AAPSClient](#aapsclient-iphone).                                                          |

**İki kişiyi mi takip ediyorsunuz?** Yukarıdaki her dosya *aapsclient2* / *AAPSClient2* olarak da vardır. Bu, birincisinin yanına yüklenen ikinci bir istemci uygulamasıdır. Böylece bir cihaz iki kişiyi takip edebilir (bkz. [AAPSClient, AAPSClient2 ve AAPSClient3 hakkında](#remotecontrol-aapsclient-versions)). **AAPSClient3** sürüm dosyaları arasında yoktur: kendiniz oluşturun ([oluşturma varyantları](#browserbuild-variant)).

**Dikkate almayın:** *pumpcontrol* dosyaları (`app-pumpcontrol-release_…`, `wear-pumpcontrol-release_…`) bir istemci değildir. Bunları kullanmayın.

**Mac: ilk başlatma.** Uygulama Apple tarafından onaylanmamıştır (notarized değildir), bu yüzden macOS onu ilk açtığınızda engeller. *Done* (Bitti) düğmesine tıklayın, ardından *System Settings → Privacy & Security* (Sistem Ayarları → Gizlilik ve Güvenlik) bölümünü açın, aşağı kaydırın ve *Open Anyway* (Yine de Aç) düğmesine tıklayın.

**Bilgisayar: nasıl bağlanılır.** Bilgisayarda kamera yoktur, bu yüzden QR kodu taranamaz. İstemcide **Nightscout**'u kurun, ardından ana birimde istemciyi bir **PIN** ile ekleyin ve 8 haneli PIN'i istemciye yazın (**Ana birimle eşleştir**). Bkz. [Ana birimle eşleştirme](#aapsclient-pairing-with-the-master).

**Her yerde aynı sürüm.** Ana birim ve tüm istemcileri aynı **AAPS** sürümünü çalıştırmalıdır. Ana birimi güncellediğinizde istemcileri de güncelleyin.

(aapsclient-iphone)=
### iPhone'da AAPSClient

App Store'da **AAPSClient** yoktur ve indirilecek hazır bir dosya da yoktur. Bu yüzden uygulamayı kendiniz oluşturursunuz:

- **Xcode** yüklü bir Mac'e ve bir Apple geliştirici hesabına ihtiyacınız vardır.
- Proje, [GitHub'daki AndroidAPS deposunun](https://github.com/nightscout/AndroidAPS/tree/master/ios) `ios` klasörüdür.
- Gerçek bir iPhone için yapılan oluşturma, kendi Apple geliştirici ekibinizle imzalanır. iPhone simülatörü için yapılan oluşturmada buna gerek yoktur.
- Henüz adım adım bir kılavuz yoktur. Bir kılavuz olduğunda bu sayfa güncellenecektir.

iPhone sürümü ana birimle diğerleri gibi eşleşir. Bilgisayar sürümlerinden farklı olarak iPhone, ana birimin QR kodunu kamerasıyla tarayabilir.

## İlk başlatma: daha kısa bir Kurulum Sihirbazı

**AAPSClient** ilk başlatmada **AAPS**'ten bildiğiniz **Kurulum Sihirbazı**'nı çalıştırır, ancak çok daha az adımla: bir takipçide profil, insülin, pompa, APS veya görev yapılandırması yoktur:

1. **Hoş geldiniz**, **lisans sözleşmesi**, **izinler** ve **ana parola**: ana uygulamayla aynıdır, bkz. [AAPS Kurulum Sihirbazı](../SettingUpAaps/SetupWizard.md).
2. İstemci **birimleri** veya **düşük/yüksek işaretlerini** **sormaz**: Nightscout'a bağlanır bağlanmaz bunları ana telefondan alır. Bunları daha sonra **Ayarlar** içinde görebilirsiniz; orada küçük bir **telefon simgesi**, bunların [ana telefonla senkronize edildiğini](#client-master-config-prefs) gösterir. Yalnızca ana birime ulaşılabildiği sürece düzenlenebilirler.
3. **Ana birimden kurulumu yapın** — ana birimde **Yönet → Yetkili istemciler**'i açın, **İstemci kontrolüne izin ver** seçeneğini açın, bu telefonu bir **QR kodu** ile ekleyin ve burada **QR kodunu tarayın**'a dokunun. Tek bir tarama, Nightscout'u bu telefona ait bir belirteç ile kurar ve eşleştirme yapan bir kodla telefonu da eşleştirir. Telefon, ana birimde eklendiği adı da kurulum adı olarak alır (aksanlı harfler düz harflere dönüşür, "Miloš" "Milos" olur). **Taramadan sonra kurulum tamamlanır**: sonraki adımlar yalnızca kodun yaptığını göstereceği için sihirbaz kapanır. QR kodu yoksa bu adımı atlayın. (Bilgisayarda olmaz: kamerası yoktur, bkz. [Uygulamayı edinme](#aapsclient-platforms).)

   ![QR kodunu tarayın düğmesiyle Ana birimden kurulumu yapın adımı](../images/v4/AapsClient/aapsclient_wizard_from_master.png)

4. **İletişim**: eklenti listesi yalnızca bir takipçinin ihtiyaç duyduklarını sunar (NSClientV3, xDrip+, Wear, Harici yardımcı uygulamalar, Garmin). QR kodu taramadıysanız **NSClientV3**'ü etkinleştirin ve ana telefondakiyle **aynı Nightscout URL'sini** ve bir erişim belirtecini girin — tam olarak [Senkronizasyon](#RemoteControl_aapsclient) bölümünde anlatıldığı gibi. **AAPSClient** her zaman bir websocket kullanır; uzaktan kontrol için bu gereklidir.

   ![İstemcide İletişim adımı](../images/v4/AapsClient/aapsclient_wizard_communication.png)

5. **Ana birimle eşleştir**: bu adım **yalnızca** istemcide vardır. Bu cihazı güvenli komut kanalı üzerinden PIN ile ana birime bağlar ve QR kodunda olduğu gibi telefonun ana birimde eklendiği adı alır. **Eşleştirmeden sonra kurulum tamamlanır.** Bu adımı atlayıp daha sonra istediğiniz zaman **Yönet → Ana birimle eşleştir** bölümünden de eşleştirebilirsiniz.

   ![İstemci sihirbazında Ana birimle eşleştir adımı](../images/v4/AapsClient/aapsclient_wizard_pair_step.png)

6. **Bu telefonu kim kullanıyor?**: yalnızca sihirbazda eşleştirme yapmadıysanız görünür; bu telefonu kullanan kişinin adıdır. Bu kurulumu raporlarda ve senkronizasyonda diğerlerinden ayırt eder.

(aapsclient-pairing-with-the-master)=

## Ana birimle eşleştirme

**Ana birimde** **Yönet → Yetkili istemciler**'i açın, **İstemci kontrolüne izin ver** seçeneğini açın (varsayılan olarak kapalıdır) ve bir istemci ekleyin. Eşleştirmenin iki yolu vardır:

- **QR kodu ile** (telefonda kamera varsa en hızlısı): kodu "**Ana birimden kurulumu yapın**" sihirbaz adımında veya **Yönet → Ana birimle eşleştir → QR kodunu tarat** bölümünde tarayın ve "**Kullan**" ile onaylayın. Bu, Nightscout'u da kurar.
- **PIN ile**: **istemcide** yukarıdaki sihirbaz adımını (veya **Yönet → Ana birimle eşleştir**) açın, ana birimde gösterilen tek kullanımlık PIN'i yazın ve "**Eşleştir**" düğmesine basın. İstemci ardından kime güvenmek üzere olduğunu gösterir; "**Eşleştir**" ile onaylayın:

![Eşleştirmeyi tamamlamadan önce istemcideki onay](../images/v4/AapsClient/aapsclient_pair_confirm.png)

Sihirbazdan yapılan başarılı bir eşleştirme kurulumu tamamlar ve ana ekranı açar. Ana birimde istemci, [Yetkili istemciler](#client_master_master_setup) listesinde **Etkin** olarak görünür. Sonrasında **Yönet → Ana birimle eşleştirin**, "*Zaten eşleştirilmiş*" ifadesini ve telefonun rolünü gösterir:

![Eşleştirilmiş bir istemcide Yönet → Ana birimle eşleştirin: Zaten eşleştirilmiş, Rol: Bakıcı](../images/v4/ClientMaster/pair_with_master_client.png) Tam eşleştirme yöntemi, güvenlik ayrıntıları ve sorun giderme [Ana birim ↔ İstemci kontrolü](#client_master_client_setup) sayfasındadır.

Eşleştirmeden sonra istemci, ana birimden (ana birimde bir yönetici (admin) belirteci varsa) yalnızca bir istemcinin ihtiyaç duyduğu haklara sahip kendi Nightscout belirtecini alır ve girmiş olabileceğiniz belirteci kullanmayı bırakır. **AAPSClient** asla Nightscout'a kendisi tedavi veya KŞ yazmaz: yaptığı her şey ana birime gönderilir ve onu ana birim yazar. Bkz. [İstemcinin kendi Nightscout belirteci](#client-master-control-own-token).

Ana birim, bu telefonun neler yapabileceğine telefonun **[rolü](#client-master-control-roles)** ile karar verir (Salt okunur, Yemekler, Bakıcı veya Yönetici). **Yönet → Ana birimle eşleştir** telefonun rolünü gösterir.

## Ana ekran

İstemcinin ana ekranı takip edilen döngüyü yansıtır:

![AAPSClient ana ekranı](../images/v4/AapsClient/aapsclient_home.png)

- **KŞ, grafikler, AİNS/AKRB ve profil**, ana birimin yüklediği şekliyle Nightscout'tan gelir.
- Gösterilen **döngü durumu** **ana birimin** döngü durumudur (istemcinin kendi döngüsü yoktur). Until the client has received the master's running mode from Nightscout, the profile pill shows a **question mark** (unknown) in place of the running mode.
- **Durum kartı**, Nightscout cihaz durumundan alınan **takip edilen pompanın** rezervuarını ve pilini ve uploader pilini gösterir; istemcinin pompası yoktur, bu yüzden uygulamanın hiçbir yerinde yerel pompa durumu ve pompa yönetimi yoktur.
- İstemci eşleştirildikten sonra alt çubukta **Tedaviler**, **Senaryolar** ve **Yönet** bulunur (eşleştirmeden önce yalnızca **Yönet**); pompa veya görev sekmeleri yoktur.

## Tedaviler ve işlemler

**Yönet** altındaki her şey ana uygulamadaki gibi çalışır, tek önemli farkla: istemcide tedaviyi değiştirecek işlemler (bolus, karbonhidrat, geçici hedefler, senaryolar…) **cihaz eşleştirilene kadar gizlidir** ve eşleştirildikten sonra onay ve yürütme için **ana birime iletilir**; bkz. [Uzaktan kontrolü kullanma](#client-master-control).

**Profil** girişi bir istisnadır: **eşleştirilmemiş** bir istemcide bile gösterilir, ancak **yalnızca görüntüleme** modunda açılır. İstemci, Nightscout üzerinden aldığı profilleri (kendi hesaplamaları için bunlara ihtiyaç duyar) düzenleme veya etkinleştirme düğmeleri olmadan gösterir. İstemci **eşleştirildikten** sonra profil listesi ana birimle senkronize edilir ve profilleri, diğer uzaktan işlemler gibi istemciden düzenleyip etkinleştirebilirsiniz.

**Eşleştirilmemiş** bir istemcide **Yönet** yalnızca **Profil** ve **Ana birimle eşleştir** seçeneklerini sunar:

![Eşleştirilmemiş bir istemcide Yönet ekranı: yalnızca Profil ve Ana birimle eşleştir](../images/v4/AapsClient/aapsclient_manage_unpaired.png)

"*Ana birime ulaşılamıyor. Bağlantı yeniden sağlanana kadar düzenleme devre dışı bırakılmıştır.*" kırmızı bandı eşleştirilmemiş bir istemcide de görünür. Bu beklenen bir durumdur: henüz ulaşılacak bir ana birim yoktur. İstemci eşleştirildiğinde ve ana birim çevrimiçi olduğunda bant kaybolur.

İstemci eşleştirildikten sonra tedavi işlemleri görünür:

![Eşleştirilmiş bir istemcide, Ana birimle eşleştir girişi dahil Yönet ekranı](../images/v4/AapsClient/aapsclient_manage.png)

**Pompa girişi yoktur**: istemcinin pompası yoktur.

Ana birime ulaşılamıyorsa, aynı bant eşleştirilmiş bir istemcide de görünür: tedavi işlemleri gri görünür ve denediğiniz her şey gönderilmeden önce engellenir. İstemci, bir işlem denediğinizde ana birimin çevrimdışı olduğunu fark eder ve ana birim tekrar çevrimiçi olduğunda işlemleri yeniden etkinleştirir.

![Ana birim çevrimdışıyken eşleştirilmiş bir istemcide Yönet ekranı: bandın altında gri işlemler](../images/v4/AapsClient/aapsclient_manage_master_offline.png)

## Ana birimle senkronize edilen ayarlar

Etkin eklenti **konfigürasyonu** ve birçok **tercih**, ana birim ile eşleştirilmiş istemcileri arasında senkronize tutulur; senkronize edilen öğeler küçük bir **telefon simgesiyle** işaretlenir ve ana birime ulaşılamadığı sürece (bir "*Ana birime ulaşılamıyor*" bandıyla) devre dışıdır. Bu konu [Konfigürasyonu ve tercihleri değiştirme](#client-master-config-prefs) bölümünde açıklanmıştır.

## Akıllı saatte AAPSClient

Bir Wear OS saat, **istemci** telefonla eşleştirilebilir; saatin işlemleri istemci üzerinden ana birime iletilir. Bkz. [Wear OS](../WearOS/WearOsSmartwatch.md) ve [Uzaktan kontrol bölümündeki akıllı saat seçenekleri](#RemoteControl_smartwatches).
