(omnipod5)=
# Omnipod 5

Bu talimatlar, **Omnipod 5** Pod'larını **AAPS** ile kullanmak içindir.

```{admonition} In development
:class: warning
Omnipod 5 sürücüsü geliştirme aşamasındadır. Henüz yayımlanmış bir **AAPS** sürümünün parçası değildir ve yalnızca test sürümlerinde çalışır. Bu sayfadaki ekranlar ve adımlar yayımlanmadan önce hâlâ değişebilir.
```

```{contents} Table of contents
:depth: 1
:local: true
```

(omnipod5-how-it-works)=
## AAPS, Omnipod 5'i nasıl kullanır

Omnipod 5 sürücüsü, [Omnipod DASH sürücüsü](../CompatiblePumps/OmnipodDASH.md) ile neredeyse aynı şekilde çalışır:

- **AAPS**, Pod'a telefonun Bluetooth'u üzerinden bağlanır. RileyLink veya başka bir köprü cihazı gerekmez.
- **AAPS** yalnızca bir komut göndermek (örneğin bir bolus veya bir **GBO**) ya da Pod durumunu okumak için bağlanır ve hemen ardından bağlantıyı keser.
- **AAPS**, Pod'u normal bir pompa gibi kontrol eder: bazal oranları, **GBO**'ları, bolusları ve **SMB**'leri ayarlar. Pod'un kendi otomatik modu hiçbir zaman kullanılmaz.
- Dozlar ve sınırlar DASH ile aynıdır: bolus 0,05 Ü adımlarla, bazal oranlar 0,05 Ü/sa adımlarla (en az 0,05 Ü/sa), **GBO**'lar en fazla 30 Ü/sa ve en fazla 12 saat.
- Yayma boluslar desteklenmez.

DASH'ten temel farkı **kişisel sertifikadır**. **AAPS**, bir Omnipod 5 Pod'u ile eşleşmek için bu sertifikaya ihtiyaç duyar. Sertifikayı ilk Pod'unuzu etkinleştirmeden önce bir kez, GitHub hesabınızla oturum açarak alırsınız (bkz. [Omnipod 5 sertifikanızı alın](#omnipod5-certificate)).

(omnipod5-requirements)=
## Gereksinimler

- Omnipod 5 Pod'ları.
- Bluetooth Low Energy destekli uyumlu bir Android telefon (bkz. [Telefonlar](../Getting-Started/Phones.md)).
- Omnipod 5 sürücüsünü içeren bir **AAPS** sürümü.
- Doğrulanmış bir e-posta adresi olan ve en az 7 günlük bir [GitHub hesabı](#omnipod5-github-account).
- İlk kez bir Pod etkinleştirdiğinizde telefonda internet bağlantısı.
- **AAPS**'e her zamanki gibi bağlanmış, desteklenen bir [Sürekli Glikoz Monitörü (CGM)](../Getting-Started/CompatiblesCgms.md).

### Önce Güvenlik

Aşağıdakiler olmadan **AAPS**'i bir Pod'a ilk kez bağlamayın:

1. Yedek Pod'lar (3 veya daha fazla).
2. Yedek insülin ve enjeksiyon malzemeleri.
3. **AAPS** çalışmazsa diye çalışan bir Omnipod 5 kontrol cihazı veya uygulaması.

### Pod yalnızca AAPS ile konuşur

Bir Pod'u etkinleştiren cihaz, onu kontrol edebilen tek cihazdır. **AAPS** bir Pod'u etkinleştirdikten sonra, Omnipod 5 kontrol cihazınızı veya uygulamanızı o Pod ile kullanamazsınız. Yine de kontrol cihazınızı veya uygulamanızı bir sonraki Pod için yedek olarak saklayın.

### Pod, AAPS olmadan da insülin vermeye devam eder

Etkinleştirme sırasında **AAPS**, etkin [**Profil**](../SettingUpAaps/YourAapsProfile.md)inizin bazal oranlarını Pod'a programlar. **AAPS** tarafından ayarlanan **GBO**'lar sınırlı bir süre çalışır. Telefonun Pod ile bağlantısı kesilirse, **GBO** bittiğinde Pod bu bazal oranlara geri döner.

### Profil sınırları

DASH ile aynı sınırlar geçerlidir:

- **AAPS** profilleri yalnızca tam saatte başlayan bazal oranları destekler. 09:30'da başlayan bir oran 09:00'a veya 10:00'a taşınmalıdır.
- Bir **Profil**de 0 Ü/sa bazal oranlar desteklenmez. Bunun yerine sıfır **GBO**, **Pompa bağlantısını kes** veya **Döngüyü askıya al** kullanın.

(omnipod5-select)=
## AAPS'te Omnipod 5'i seçme

1. Ana ekranın sol üst köşesindeki **menüyü** (☰) açın ve **Konfigürasyon**'u seçin.
2. **Pompa**'ya dokunun ve **Omnipod 5**'i seçin (*"Omnipod 5 için pompa entegrasyonu."*).
3. **Omnipod 5** kartında artık iki düğme gösterilir:
   - **Ayarlar**, [Omnipod 5 ayarlarını](#omnipod5-settings) açar.
   - **Eklentiyi aç**, [Omnipod 5 pompa ekranını](#omnipod5-pump-screen) açar.

![Konfigürasyon > Pompa içinde seçilmiş Omnipod 5 eklentisi](../images/v4/Pumps/omnipod5_enabled.png)

(omnipod5-pump-screen)=
## Omnipod 5 pompa ekranı

Bu ekranı **Yönet** > **Pompa** ile veya **Omnipod 5** kartındaki **Eklentiyi aç** ile açın. Burada Pod'ları etkinleştirir ve devre dışı bırakır, Pod durumunu yeniler ve Pod geçmişine bakarsınız.

Etkin bir Pod yokken **Pod Durumu** alanında **Aktif Pod Yok** yazar ve **Pod'u Etkinleştir** düğmesi gösterilir:

![Etkin Pod olmadan Omnipod 5 pompa ekranı](../images/v4/Pumps/omnipod5_pump_screen.png)

Etkin bir Pod varken ekran Pod bilgilerini ve **Pod'u Devre Dışı Bırak** düğmesini gösterir:

![Etkin bir Pod ile Omnipod 5 pompa ekranı](../images/v4/Pumps/omnipod5_pump_screen_active.png)

Alanlar ve düğmeler DASH pompa ekranındakilerle aynıdır: bkz. [Alanlar](#omnipod-dash-tab) ve altındaki düğme listesi. Birkaç not:

- **İletim Durumu** yalnızca mühendislik modu sürümlerinde gösterilir.
- **Rezervuar**, Pod'da 50 üniteden az kalana kadar *50,00 Ü üzeri kaldı* gösterir. Ardından tam miktarı gösterir.
- Bir Pod hatasından sonra **PDM Bildirimi** alanı hatayı Omnipod 5 uygulamasının göstereceği şekilde gösterir, örneğin *Tıkanma tespit edildi*, *Pod'da İnsülin Kalmadı*, *Pod Süresi Doldu*, *Pod Kapandı* veya *Pod Hatası*.
- Pod'u askıya almak için bir düğme yoktur. İnsülin iletimini bir süre durdurmak için sıfır **GBO** ayarlayın.

Sağ üst köşedeki **Ayarlar** (dişli) simgesi [Omnipod 5 ayarlarını](#omnipod5-settings) açar.

(omnipod5-certificate)=
## Omnipod 5 sertifikanızı alın

**AAPS**, Omnipod 5 Pod'ları ile eşleşmek için kişisel bir sertifikaya ihtiyaç duyar. Bu sertifikayı bir kez, GitHub ile oturum açarak alırsınız. Bundan sonra yeni Pod'ları internet bağlantısı olmadan etkinleştirebilirsiniz.

Bu adımı kendiniz başlatmanız gerekmez: **Pod'u Etkinleştir**'e bastığınızda henüz bir sertifika yüklü değilse **AAPS** önce **Sertifikayı içe aktar** ekranını açar.

(omnipod5-github-account)=
### GitHub hesabınız

**AAPS**'i oluşturmak için kullandığınız GitHub hesabını kullanın. Hesabın şu koşulları sağlaması gerekir:

- **doğrulanmış bir e-posta adresi** olmalıdır: GitHub'ın size gönderdiği onay bağlantısına tıklamış olmanız gerekir,
- en az **7 günlük** olmalıdır.

Henüz bir GitHub hesabınız yoksa bkz. [AAPS'i oluşturma](../SettingUpAaps/BuildingAaps.md). Hesabı, Omnipod 5'e başlamayı planladığınız tarihten en az bir hafta önce oluşturun.

### Adımlar

1. Telefonun internete bağlı olduğundan emin olun. Omnipod 5 pompa ekranını açın ve **Pod'u Etkinleştir**'e basın.

   İnternet bağlantısı yoksa **AAPS** şunu gösterir: *Bağlanılamıyor. Omnipod 5 sertifikanızı almak için internet bağlantısı gerekir.* Telefonu internete bağlayın ve **Tekrar dene**'ye basın.

   ![İnternet bağlantısı olmadan Sertifikayı içe aktar ekranı](../images/v4/Pumps/omnipod5_certificate_no_internet.png)

2. **Sertifikayı içe aktar** ekranı açılır ve **Connect O5 to AAPS** sayfasını yükler. Sayfayı okuyun ve **Sign in with GitHub**'a (GitHub ile oturum aç) basın.

   GitHub girişiniz yalnızca bu adım için kullanılır. **AAPS** tarafından saklanmaz.

   ![Connect O5 to AAPS sayfası](../images/v4/Pumps/omnipod5_certificate_github.png)

3. GitHub oturum açma sayfası açılır: *Sign in to GitHub to continue to OSAID Keymanager*. OSAID Keymanager, sertifikanızı veren hizmettir. GitHub kullanıcı adınızı veya e-posta adresinizi ve parolanızı girin ve **Sign in**'e (Oturum aç) basın.

   ![GitHub oturum açma sayfası](../images/v4/Pumps/omnipod5_certificate_sign_in.png)

4. GitHub'da iki faktörlü kimlik doğrulama kullanıyorsanız oturum açmayı her zamanki gibi onaylayın. Örneğin GitHub Mobile uygulamasını açın ve telefonda gösterilen rakamları girin.

   ![GitHub iki faktörlü kimlik doğrulama sayfası](../images/v4/Pumps/omnipod5_certificate_2fa.png)

5. Kısa bir süre *You are being redirected to the authorized application* (yetkilendirilmiş uygulamaya yönlendiriliyorsunuz) mesajı gösterilir. Bekleyin: bağlantıya dokunmanız gerekmez.

   ![Yönlendirme sayfası](../images/v4/Pumps/omnipod5_certificate_redirect.png)

6. **AAPS**, *Omnipod 5 sertifikası içe aktarıldı* mesajını gösterir ve etkinleştirme sihirbazı **Pod'u Doldur** adımında açılır. [Pod'u Etkinleştirme](#omnipod5-activate-pod) bölümünün 2. adımıyla devam edin.

GitHub size, hesabınız için *user:email* kapsamına sahip bir üçüncü taraf uygulamaya (*OSAID Keymanager*) yetki verildiğini bildiren bir e-posta gönderir. Bu beklenen bir durumdur: hizmet, hesabınızı kontrol etmek için yalnızca e-posta adresinizi okur.

![Oturum açtıktan sonra gelen GitHub e-postası](../images/v4/Pumps/omnipod5_certificate_github_email.png)

```{admonition} New phone or reinstall
:class: note
Sertifika telefonda şifrelenmiş olarak saklanır. Dışa aktarılan ayarların bir parçası değildir. **AAPS**'i yeniden kurduktan sonra veya yeni bir telefonda, bir sonraki **Pod'u Etkinleştir**'e basışınızda **AAPS** sizden tekrar GitHub ile oturum açmanızı ister. O anda telefonun internet bağlantısı olduğundan emin olun.
```

(omnipod5-activate-pod)=
## Pod'u Etkinleştirme

1. Omnipod 5 pompa ekranını açın (**Yönet** > **Pompa**) ve **Pod'u Etkinleştir**'e basın.

   İlk seferde **AAPS** sizden önce [sertifikanızı almanızı](#omnipod5-certificate) ister.

   Daha önce **AAPS**'te hiç **Profil** etkinleştirmediyseniz, sihirbaz önce **Profil gerekli** adımını gösterir: etkinleştirmede uygulanacak profili seçin ve devam edin.

2. **Pod'u Doldur** adımında yeni bir Pod'u 3 gün yetecek kadar, **en az 80 ünite** insülinle doldurun. Pod'dan iki bip sesi gelmesini dinleyin: bu sesler en az 80 ünitenin doldurulduğu anlamına gelir. İki bip sesinden sonra bile doldurma şırıngasını tamamen boşaltın. Pod'un iğne kapağını henüz çıkarmayın.

   ***NOT:** Pod'u hazırlamak (prime) yaklaşık 3-10 ünite kullanır. 3 gün için gereken insülini hesaplarken bunu unutmayın.*

   Yeni Pod'u telefona yakın tutun ve **İleri**'ye basın.

   ![Pod'u Doldur adımı](../images/v4/Pumps/omnipod5_wizard_fill_pod.png)

3. **AAPS**'te birden fazla insülin kullanıyorsanız **İnsülin Seçin** adımı gösterilir. **Etkinleştirilecek**, **AAPS**'in kullanacağı insülini gösterir. Pod'u farklı bir insülinle doldurduysanız **Değiştir**'e basın ve o insülini seçin. Etkinleştirme bittiğinde **AAPS** bu insülinle bir **Profil değişimi** uygular. **İleri**'ye basın.

   ![İnsülin Seçin adımı](../images/v4/Pumps/omnipod5_wizard_select_insulin.png)

4. **Pod'u Başlat** adımında **AAPS** yeni Pod ile eşleşir ve onu hazırlar (prime). Pod kendini hazırlarken bir tık sesi ve ardından bir dizi tıkırtı sesi duyarsınız. Bu işlem bittiğinde **İleri** düğmesi görünür. **İleri**'ye basın.

   ![Eşleşme sırasında Pod'u Başlat adımı](../images/v4/Pumps/omnipod5_wizard_initialize_pod.png)    ![Bittiğinde Pod'u Başlat adımı](../images/v4/Pumps/omnipod5_wizard_initialize_pod_done.png)

   *Tarama başarısız oldu* veya *Çok fazla Pod bulundu* gibi bir hata gösterilirse **Tekrar dene**'ye basın. *Çok fazla Pod bulundu* hatasında önce etkinleştirilmeyi bekleyen diğer Pod'lardan uzaklaşın.

5. Pompa bölge rotasyonunu **AAPS**'te yönetiyorsanız ([Bölge Rotasyonu](#Aapsscreens-site-rotation) ayarlarında **Pompa bölge rotasyonunu yönetin**), **Bölge konumu** adımı gösterilir. Vücut şemasında Pod'u yerleştireceğiniz yere dokunun ve **İleri**'ye basın ya da **Atla**'ya basın.

   ![Bölge konumu adımı](../images/v4/Pumps/omnipod5_wizard_site_location.png)

6. İnfüzyon bölgesini hazırlayın: ellerinizi yıkayın, cildi sabun ve suyla veya alkollü mendille temizleyin ve tamamen kurumasını bekleyin.

   **Pod'u Tak** adımında Pod'un iğne kapağını çıkarın. Kanül veya başka bir şey Pod'dan dışarı çıkıyorsa **DURUN**: **Vazgeç**'e basın ve yeni bir Pod ile baştan başlayın. Her şey normal görünüyorsa yapışkanın koruyucu kağıdını çıkarın ve Pod'u seçtiğiniz bölgeye yapıştırın. **İleri**'ye basın.

   ![Pod'u Tak adımı](../images/v4/Pumps/omnipod5_wizard_attach_pod.png)

7. Bir iletişim kutusu onay ister: *Tamam'a bastığınızda kanül yerleştirilecektir.* **Tamam'a yalnızca Pod vücudunuza takılıysa basın.**

   ![Kanül yerleştirilmeden önceki onay](../images/v4/Pumps/omnipod5_wizard_attach_pod_confirm.png)

8. **Kanül Yerleştir** adımında **AAPS** bazal programınızı ayarlar ve Pod kanülü yerleştirir. Bu işlem 1-2 dakika sürebilir. Kanül yerleştirildiğinde **İleri** düğmesi görünür. **İleri**'ye basın.

   ***NOT:** Kanül yerleştirilmeden önce Pod'un yakınındaki cildi sıkıştırmak, kanülün sorunsuz girmesine yardımcı olur.*

   ![Devam eden Kanül Yerleştir adımı](../images/v4/Pumps/omnipod5_wizard_insert_cannula.png)    ![Bittiğinde Kanül Yerleştir adımı](../images/v4/Pumps/omnipod5_wizard_insert_cannula_done.png)

9. **Pod Etkinleştirildi** adımı gösterilir. Kanülün doğru yerleştirildiğini kontrol edin. Doğru yerleştirilmediğini düşünüyorsanız Pod'u değiştirin. **Bitir**'e basın.

   ![Pod Etkinleştirildi adımı](../images/v4/Pumps/omnipod5_wizard_pod_activated.png)

10. Pompa ekranı artık etkin Pod'unuzu gösterir; **Pod Durumu** *Çalışıyor* olur. **Pod'u Etkinleştir**'in yerini **Pod'u Devre Dışı Bırak** alır: yeni bir Pod etkinleştirmeden önce etkin Pod'u devre dışı bırakmanız gerekir.

    ***NOT:** Her Pod etkinleştirmesinden sonra ayarlarınızı dışa aktarın ve dosyayı telefonunuzun dışında güvenli bir yere kopyalayın (bkz. [Ayarları dışa aktar](../Maintenance/ExportImportSettings.md)).*

Bir etkinleştirme Pod hazırlandıktan sonra durduysa, **Pod'u Etkinleştir**'e basmak işlemi **Pod'u Tak** adımından sürdürür.

(omnipod5-daily-use)=
## Devre dışı bırakma, alarmlar ve Pod geçmişi

Bunlar DASH ile aynı şekilde çalışır:

- [Pod'u Devre Dışı Bırakma](#omnipod-dash-deactivate-pod) ve Pod artık yanıt vermediğinde [Pod'u çıkarma](#omnipod-dash-discard-pod).
- Bir **Profil değişimi**nden sonra iletim askıda kaldığında [İnsülin İletimine Devam Etme](#omnipod-dash-resuming-insulin-delivery).
- Süre sonu ve düşük rezervuar alarmları için [Pod Alarmlarını Susturma](#omnipod-dash-silencing-pod-alerts).
- Sürücünün kendiliğinden gönderdiği küçük *Bazal düzeltme* bolusları dahil [Pod Geçmişini Görüntüleme](#omnipod-dash-view-pod-history).

Bir Pod'un süresi etkinleştirmeden 72 saat sonra dolar (**Pod Sona Erme**). Pod 8 saatlik ek süre boyunca insülin vermeye devam eder ve etkinleştirmeden 80 saat sonra, **Pod Zorunlu Sonu** zamanında durur.

(omnipod5-settings)=
## Omnipod 5 ayarları

Ayarları Omnipod 5 pompa ekranındaki **Ayarlar** (dişli) simgesiyle veya **Konfigürasyon** > **Pompa** içindeki **Omnipod 5** kartında **Ayarlar** ile açın.

Ayarlar DASH ayarlarıyla aynıdır ve üç bölümdedir:

- [Onay Bipleri](#omnipod-dash-settings): bolus, bazal, **SMB** ve **GBO** için Pod bip sesleri.
- **Alarmlar**: süre sonu hatırlatıcısı, süre sonu alarmı ve düşük rezervuar uyarısı. Bir Pod etkinken bunları değiştirdiğinizde **AAPS** yeni alarm ayarlarını Pod'a gönderir.
- **Bildirimler**: **AAPS**'in bir **GBO**, **SMB** veya bolusun iletildiğinden emin olmadığında ve iletim askıya alındığında ses çalıp çalmayacağı.

**Gelişmiş Ayarlar** bölümü yoktur: Bluetooth eşleşmesi Omnipod 5 için mevcut değildir.

(omnipod5-troubleshooting)=
## Troubleshooting

Çoğu sorun DASH ile aynıdır: bkz. [Sorun giderme](#omnipod-dash-troubleshooting) ve [Bluetooth sorunlarını giderme](../GettingHelp/BluetoothTroubleshooting.md). Aşağıdakiler Omnipod 5'e özgüdür.

### Sertifika sorunları

- *Bağlanılamıyor. Omnipod 5 sertifikanızı almak için internet bağlantısı gerekir.*: telefonu internete bağlayın ve **Tekrar dene**'ye basın.
- GitHub oturum açma isteği reddediliyor: GitHub hesabınızın e-posta adresinin doğrulandığını ve hesabın en az 7 günlük olduğunu kontrol edin.
- *Sertifika içe aktarılırken hata oluştu* veya *Sertifika içe aktarılamadı. Lütfen tekrar deneyin.*: pompa ekranına geri dönün ve tekrar **Pod'u Etkinleştir**'e basın.
- *Bu cihazın WebView bileşeni sertifika köprüsünü desteklemiyor.*: **Android System WebView** uygulamasını Google Play Store'dan güncelleyin ve tekrar deneyin.

### Belirsiz komutlar

Telefonun Pod ile bağlantısı bir komut gönderilirken kesilirse **AAPS**, komutun yerine getirilip getirilmediğinden emin olamayabilir. Bu durumda bir bildirim gösterir, örneğin *SMB bolusunun (0,55 Ü) başarılı olup olmadığı doğrulanamadı. Bu komutun sonucunu teyit etmek veya reddetmek için Pod durumunu yenileyin.*

Pod kapsama alanına girdiğinde Omnipod 5 pompa ekranında **Yenile**'ye basın. Belirsiz komut teyit edilene veya reddedilene kadar **AAPS** yeni bolus veya **GBO** göndermez (*Önceki bir doz Pod ile doğrulanamadı, bu yüzden yeni doz gönderilmedi.*).

### Pod hataları

Bir Pod arızalandığında insülin vermeyi durdurur ve bip sesi çıkarır. **AAPS**, hata kodunu içeren bir bildirim gösterir. Pompa ekranındaki **PDM Bildirimi** alanı, Omnipod 5 uygulamasının yapacağı gibi ne olduğunu size söyler, örneğin *Tıkanma tespit edildi. İnsülin iletimi durdu. Pod'u şimdi değiştirin. KŞ'nizi kontrol edin.*

Kan şekerinizi kontrol edin, ardından [Pod'u devre dışı bırakın](#omnipod-dash-deactivate-pod) ve yeni bir Pod etkinleştirin. Arızalanan bir Pod yeniden kullanılamaz.

(omnipod5-help)=
## Nereden yardım alabilirsiniz?

Omnipod 5 sürücüsü gönüllüler tarafından geliştirilmektedir. Önce bu sayfayı ve [Omnipod DASH sayfasını](../CompatiblePumps/OmnipodDASH.md) okuyun. Ardından **Discord**'daki *#AAPS* kanalında sorun ([davet bağlantısı](https://discord.gg/4fQUWHZ4Mw)) veya bkz. [Nereden yardım alabilirim?](../GettingHelp/WhereCanIGetHelp.md) Hataları [günlük dosyalarınızla](../GettingHelp/AccessingLogFiles.md) birlikte [GitHub issues](https://github.com/nightscout/AndroidAPS/issues) üzerinden bildirin.
