# Ayarlar

**AAPS** v4'te tercihler **Ayarlar** ekranında bulunur. Bu ayarlara üç yoldan ulaşabilirsiniz. Ayrıntılar için [AAPS yapılandırmanızda değişiklik yapma](../SettingUpAaps/ChangeAapsConfiguration.md) sayfasına bakın:

1. Ana ekranın sağ üst köşesindeki **Ayarlar** (dişli) simgesine dokunun: açılıp kapanabilen bölümlere ayrılmış tüm ayarlar.
2. **Konfigürasyon** ekranında, etkin bir eklentinin altındaki "**Ayarlar**"a dokunun: yalnızca o eklentinin ayarları.
3. Ana ekranın üst kısmındaki **arama çubuğunu** kullanın: aradığınız metnin bir kısmını yazmaya başlamanız yeterlidir. Bu şekilde tek tek ayarları (Ayarlar ekranında görünmeyenleri bile), diyalogları ve dokümantasyonu bulabilirsiniz.

!["hedef" için arama sonuçları](../images/preferences/settings_search.png)

- **Bölümler** üzerlerine dokunarak açılır ve kapanır. Gördüğünüz bölümler, etkinleştirdiğiniz eklentilere ve [Basit mod](#preferences-simple-mode) ayarına bağlıdır.

![Açılabilir bölümleriyle Ayarlar ekranı](../images/v4/Configuration/settings_overview.png)

```{contents}
:backlinks: entry
:depth: 2
```

(Preferences-general)=
## Genel

![Ayarlar > Genel](../images/preferences/settings_general.png)

**Birimler**

- Birimleri tercihinize göre mmol/L veya mg/dL olarak ayarlayın.

**Dil**

- **AAPS** varsayılan olarak telefonun dilini kullanır (önerilir).

- **AAPS**'i telefondan farklı bir dilde kullanmak istiyorsanız, dili burada seçin. Android 13 ve sonrasında **AAPS** bu dili Android'de kendi uygulama dili olarak kaydeder. Böylece tüm ekranları, ana ekran, widget'lar ve sayıların yazılış biçimi bu dili izler.
- Bu ayarın adı her zaman İngilizce **Language** olarak görünür ve her dil kendi adıyla listelenir (örneğin *Deutsch*, *Français* veya *Polski*). Böylece **AAPS** okuyamadığınız bir dile ayarlanmış olsa bile kendi dilinizi yeniden bulabilirsiniz.

- Dili değiştirdiğinizde **AAPS** metinleri hemen yeni dile geçer. Bazı metinler hâlâ eski dilde görünüyorsa **AAPS**'i yeniden başlatın.
- Android 12'de bu ayar gösterilmez: **AAPS** her zaman telefonun dilini kullanır.
- Ayar, [basit modda](#preferences-simple-mode) gizlidir.

(preferences-simple-mode)= **Basit mod**

**AAPS**'i ilk kez kurduğunuzda **basit mod** varsayılan olarak etkindir. **Basit modda** ayarların önemli bir kısmı gizlenir ve tercihlerin yerine önceden tanımlanmış değerler kullanılır. **AAPS** kullanıcı arayüzünü ve ayarlarını tanıdıktan sonra basit modu kapatmalısınız.

While Simple mode hides something in a settings list, a banner at the top of the list says "*Simple mode is on, so some settings are hidden*". Tap the banner to go to the switch in **General**.

**İnsülin konsantrasyonu desteği**

- Farklı insülin konsantrasyonları (U50, U200, ...) için desteği etkinleştirir. Bunu yalnızca gerçekten U100 dışında bir konsantrasyon kullanıyorsanız etkinleştirin ve uyarıları dikkatle okuyun.
- Ayar, [basit modda](#preferences-simple-mode) gizlidir.

**Ekranı açık tut**

- Android'in ekranı her zaman açık tutmasını sağlar. Bu, sunumlar vb. için kullanışlıdır. Ama çok fazla pil tüketir. Bu nedenle, telefonunuzu şarj kablosuna bağlamanız önerilir.

**Kurulum adı**

- Bu telefonu kullanan kişinin adı. Bu **AAPS** kurulumunu raporlarda ve senkronizasyonda diğerlerinden ayırır. Örneğin ailenizde tip 1 diyabetli iki çocuk **AAPS** kullanıyorsa.
- Dışa aktarılan ayar dosyalarının adlarında kullanılır.
- [Dual saat arayüzünde](../WearOS/WearOsSmartwatch.md) gösterilir.

(Preferences-skin)=
### Arayüz şablonu (skin)

**AAPS** 3.x'teki arayüz şablonu seçimi (Original, Low resolution, Large display...) **AAPS** 4'te artık yoktur. Yeni arayüz ekranınıza otomatik olarak uyum sağlar. Renk şeması [Görünüm](#preferences-appearance) bölümünde değiştirilebilir.

(preferences-appearance)=
## Görünüm

![Ayarlar > Görünüm](../images/preferences/settings_appearance.png)

(Preferences-range-for-visualization)=
### Görselleştirme Aralığı

**AAPS** ana ekranında ve akıllı saatte KŞ grafiğinin üst ve alt sınırlarını seçin. Bu yalnızca görselleştirme içindir. KŞ'nizin hedef aralığı değildir. Örnek: 70 - 180 mg/dL veya 3,9 - 10 mmol/L

(Preferences-show-notes-field-in-treatments-dialogs)=
### Diyaloglarda notları göster

Tedavilerinize kısa metin notları ekleme seçeneği sunar (bolus sihirbazı, karbonhidrat, insülin...)

Ayar, [basit modda](#preferences-simple-mode) gizlidir.

### Uyg. Renk Şeması

Açık tema, koyu tema veya telefonun sistem ayarını izleme arasında seçim yapın.

(Preferences-protection)=
## Koruma

![Ayarlar > Koruma](../images/preferences/settings_protection.png)

Hangi korumayı seçerseniz seçin (özel parola, PIN veya biyometrik), istem ekranı **ana parolanızı** da kabul eder. Özel parolanızı veya PIN'inizi unutursanız, bunun yerine ana parolayı girin.

Hiç girmediğiniz bir özel parola veya PIN, koruma olmadığı anlamına gelir: **AAPS** bunu sormaz.

(Preferences-master-password)=
### Ana parola

2.7 sürümünden beri ayarlar şifrelendiği için [ayarları dışa aktarabilmek](../Maintenance/ExportImportSettings.md) için zorunludur.

Ana parolanızı unuttuysanız [Ana parola nasıl sıfırlanır?](#FAQ-reset-master-password) bölümüne bakın.

**Biyometrik koruma, OnePlus telefonlarda çalışmayabilir. Bu, bazı OnePlus telefonlarında bilinen bir sorundur.**

![Ana parola tanımlama](../images/preferences/master_password_dialog.png)

(Preferences-settings-protection)=
### Ayar koruması

- Ayarlarınızı bir parola veya telefonun biyometrik kimlik doğrulaması ile koruyun (örneğin [**AAPS**'i bir çocuk kullanıyorsa](../RemoteFeatures/RemoteMonitoring.md)). Bu özelliği etkinleştirirseniz, Ayarlar ile ilgili herhangi bir ekranı her açmak istediğinizde kimlik doğrulaması istenir.

- Bu durumda yönetim ekranları (**Profil**, **İnsülin ayarları**, **Geçici Hedef**, **Hızlı Asistan**) **salt okunur** açılır. Bir kaydı yine etkinleştirebilir veya kullanabilirsiniz. Ancak ekleme, düzenleme, kopyalama ve silme, ayarlarınızın kilidini açana kadar gizlenir. Bkz. [Ayar koruması artık yönetim ekranlarını da kilitler](#v4changes-read-only-management).

- Ana parolayı yalnızca [dışa aktarılan ayarları](../Maintenance/ExportImportSettings.md) korumak için kullanmak, ayarları düzenlemek için ise farklı bir parola kullanmak istiyorsanız özel parola kullanılmalıdır.

- Özel bir parola kullanıyorsanız, parolayı [yukarıda](#Preferences-master-password) açıklandığı gibi ayarlamak için "Ayarlar parolası" satırına dokunun.

### Uygulama koruması

Uygulama korunuyorsa, **AAPS**'i açmak için ve [koruma zaman aşımından](#Preferences-password-and-pin-retention) sonra uygulamaya geri döndüğünüzde yeniden parolayı girmeniz veya telefonun biyometrik kimlik doğrulamasını kullanmanız gerekir. Bunu yapana kadar ekran örtülü kalır: istem ekranının arkasındaki KŞ, AİNS ve grafikleriniz okunamaz.

İstemi iptal ederseniz veya kimlik doğrulama başarısız olursa **AAPS** *Yetkilendirme başarısız oldu* mesajını gösterir ve ekranını kapatır. Daha önce başarıyla açıldıysa arka planda çalışmaya devam eder.

### Bolus koruması

- **AAPS**'i küçük bir çocuk kullanıyorsa ve siz [SMS ile bolus](../RemoteFeatures/SMSCommands.md) veriyorsanız, bolus koruması faydalı olabilir.

- **Bolus koruması** yalnızca **Ayar koruması** (Seviye 2) ayarlandıktan sonra seçilebilir.

- Aşağıdaki örnekte bolus koruması **Ana parola** kullanır: **AAPS**, **İnsülin** gibi bir tedavi diyaloğunu açmadan önce bu parolayı sorar. **Biyometrik** seçeneğinde, biyometrik kimlik doğrulama çalışmazsa bunun yerine ana parolayı girebilirsiniz.

![Ana parolayı soran Kimlik doğrulaması gerekli penceresi](../images/preferences/bolus_protection_prompt.png)

(Preferences-password-and-pin-retention)=
### Parola ve PIN geçerlilik süresi

**Koruma zaman aşımı**, parolayı başarıyla girdikten sonra ayarların veya bolus işlevlerinin ne kadar süre (saniye olarak) kilitsiz kalacağını belirler.

## Tedavi güvenliği

![Ayarlar > Güvenlik](../images/preferences/settings_safety.png)

(preferences-patient-type)=
### Hasta yaşı

- Güvenlik limitleri bu ayarda seçtiğiniz yaşa göre belirlenir.
- Bu sert sınırlara (maksimum bolus gibi) ulaşmaya başlarsanız, bir adım yukarı çıkmanın zamanı gelmiştir.
- Gerçek yaştan daha yüksek bir yaş seçmek kötü bir fikirdir. Çünkü insülin iletişim kutusuna yanlış bir değer girildiğinde (örneğin ondalık ayırıcı atlandığında) aşırı doza yol açabilir.
- Bu sabit güvenlik sınırlarının gerçek değerlerini öğrenmek istiyorsanız, [bu sayfada](../DailyLifeWithAaps/KeyAapsFeatures.md) kullandığınız algoritma özelliğine gidin.

(Preferences-maximum-bolus)=
### Maksimum bolus

- **AAPS**'in bir seferde verebileceği en fazla bolus insülin miktarını insülin ünitesi olarak belirler.
- Bu ayar, yanlış giriş veya kullanıcı hatası nedeniyle büyük miktarda bolus verilmesini önlemek için bir güvenlik sınırıdır.
- Bunu, bir öğün veya düzeltme dozu için ihtiyaç duyabileceğiniz maksimum bolus insülin dozuna karşılık gelen makul bir miktara ayarlamanız önerilir.
- Bu kısıtlama, bolus hesaplayıcısına da uygulanır.

### İzin verilen maksimum karb miktarı

- **AAPS** bolus hesaplayıcısının doz hesaplayabileceği en fazla karbonhidrat miktarını gram olarak belirler.
- Bu ayar, yanlış giriş veya kullanıcı hatası nedeniyle büyük miktarda bolus verilmesini önlemek için bir güvenlik sınırıdır.
- Bunu, bir yemek için ihtiyaç duyabileceğiniz maksimum karbonhidrat miktarına kabaca karşılık gelen makul bir miktara ayarlamanız önerilir.

## KŞ Kaynağı

Seçtiğiniz [KŞ kaynağının](#Config-Builder-bg-source) ayarları ayrı bir bölüm olarak görünür. Örneğin **xDrip+ KŞ** ile:

![Ayarlar > xDrip+ KŞ](../images/preferences/settings_xdrip.png)

- **Sensör değişimini kaydet**: sensör takıldığında otomatik olarak bir sensör değişimi tedavi olayı oluşturur.

## Ana ekran

**AAPS** 3.x'te bu ayarlar "Genel Bakış" (Overview) bölümünde toplanmıştı. **AAPS** 4'te ise doğrudan ait oldukları ana ekran öğelerinden yapılandırılırlar.

(Preferences-buttons)=
### Hızlı Başlatma düğmeleri

Ana ekranda hangi eylem düğmelerinin görüneceğini belirleyin: ana ekranın alt ortasındaki küçük **dişli** simgesine dokunun ("Hızlı Başlatma'yı yapılandırın") ve hızlı erişmek istediğiniz eylemleri **Ekle** ile ekleyin (tedaviler, CGM eylemleri, careportal kayıtları...).

![Hızlı Başlatma'yı yapılandırın](../images/preferences/quicklaunch_config.png)

(Preferences-quick-wizard)=
### Hızlı Asistan

Belirli standart öğünler veya atıştırmalıklar için ana ekranda gösterilecek özel düğmeler oluşturun. Sık yenen standart öğünler için kullanışlıdır.

Her düğme için karbonhidrat miktarını ve bolusun hesaplama yöntemini belirlersiniz. Ardından düğmenin ana ekranınızda hangi zaman aralığında görüneceğini belirlersiniz. Her zaman aralığı için yalnızca bir düğme olur. Belirlenen zaman aralığının dışındaysanız veya Hızlı Asistan düğmesinde tanımlanan karbonhidratı karşılayacak kadar AİNS'iniz varsa, düğme görünmez. Farklı öğünler için farklı zamanlar belirlerseniz, günün saatine göre ana ekranda her zaman uygun standart öğün düğmesi bulunur.

Hızlı Asistan ön ayarlarınızı yönetmek için ana ekrandaki arama çubuğuna "Hızlı Asistan" yazın ve **Hızlı Asistan - Hızlı Asistan ön ayarlarını yönetin** öğesini açın.

Hızlı Asistan düğmesine dokunursanız **AAPS**, mevcut oranlarınıza göre (ayarlanmışsa kan şekeri değerini veya aktif insülini de dikkate alarak) bu karbonhidratlar için bir bolus hesaplar ve önerir.

İnsülin verilmeden önce önerinin onaylanması gerekir.

(Preferences-default-temp-targets)=
### Varsayılan geçici hedefler

[Geçici hedefler (GH)](../DailyLifeWithAaps/TempTargets.md), kan şekeri hedefinizi belirli bir süre için değiştirmenizi sağlar. Varsayılan bir GH ayarladığınızda, hedefinizi aktivite, yakında yemek vb. için kolayca değiştirebilirsiniz.

**Geçici Hedef** ekranını açmak için ana ekrandaki **hedef aralığına** dokunun. Ön ayar kartları (Yakında Yenecek, Aktivite, Hipo) arasında kaydırın ve her ön ayarın hedefini ve süresini **Ön Ayarlar** altında değiştirin. Ön ayar değerleri şunlardır:

* Yakında Yenecek: hedef 90 mg/dL / 5,0 mmol/L, süre 45 dk
* Aktivite: hedef 140 mg/dL / 7,8 mmol/L, süre 90 dk
* Hipo: hedef 160 mg/dL / 8,9 mmol/L, süre 60 dk

![Geçici hedef ön ayarları](../images/preferences/temp_target_presets.png)

[Geçici hedefleri nasıl etkinleştireceğinizi buradan öğrenin](#TempTargets-where-can-i-select-a-temp-target).

### Hazırla/doldur için standart insülin miktarları

Hortumu doldurmak veya kanülü hazırlamak için **AAPS**'i kullanmak istiyorsanız, bunu ana ekrandaki genişletilmiş durum panelinde bulunan **Hazırla/doldur** düğmeleriyle yapabilirsiniz.

Üç doldurma düğmesinin varsayılan miktarları, kateterinizin uzunluğuna göre **Hazırla/doldur** ayarlarında belirlenebilir. Bu ayarları açmak için ana ekrandaki arama çubuğuna "hazırla" yazın.

![Hazırla/doldur standart miktarları](../images/preferences/settings_prime_fill.png)

(Preferences-status-lights)=
### Durum ışıkları

Durum ışıkları şunlar için görsel bir uyarı verir:

- Sensör yaşı
- İnsülin yaşı (rezervuarın kullanıldığı gün sayısı)
- Rezervuar seviyesi (Ü)
- Kanül yaşı
- Pompa pil yaşı
- Pompa pil seviyesi (%)

Uyarı eşiği aşılırsa değerler sarı renkte gösterilir. Kritik eşik aşılırsa değerler kırmızı renkte gösterilir.

Eşikleri değiştirmek için ana ekrandaki durum panelini genişletin (durum satırının sağındaki ok) ve "Durum" yanındaki küçük **Ayarlar** simgesine dokunun:

![Durum ışıkları](../images/preferences/status_lights.png)

Bir öğeye (**Kanül**, **İnsülin**, **Sensör** veya **Pompa pili**) dokunarak uyarı ve kritik eşiklerini açın:

![Kanül için durum ışıkları eşikleri](../images/preferences/status_lights_cannula.png)

Son seçenek, bu ayarlar Nightscout'ta tanımlıysa onları Nightscout'tan içe aktarmanızı sağlar. Daha fazla bilgi için [Nightscout dokümantasyonuna](https://nightscout.github.io/nightscout/setup_variables/#age-pills) bakın.

(Preferences-deliver-this-part-of-bolus-wizard-result)=
### Bolus sihirbazı ayarları

**Bolus sihirbazı** ayarlarını açmak için ana ekrandaki arama çubuğuna "bolus" yazın:

![Bolus sihirbazı ayarları](../images/preferences/settings_bolus_wizard.png)

**Bolus yüzdesi**, bolus sihirbazı kullanıldığında hesaplanan bolusun [varsayılan yüzdesini](#AapsScreens-section-j) belirler.

Varsayılan değer %100'dür: düzeltme yok. Burada farklı bir değer ayarlasanız bile, bolus sihirbazını her kullandığınızda bu değeri yine değiştirebilirsiniz. Bu ayar %75 ise ve 10 Ü bolus yapmanız gerekiyorsa, bolus sihirbazı yalnızca 7,5 ünitelik bir öğün bolusu önerir.

[SMB](#objectives-objective9) kullanan birçok kişi, gereken insülinin %100'ünü öğün bolusu olarak vermez. Yalnızca bir kısmını (örneğin %75) verir ve gerisini UAM (bildirilmemiş öğün algılama) ile SMB'ye bırakır. Burada %100'den düşük bir değer kullanmak şu durumlarda faydalı olabilir:
* sindirimi yavaş olan kişiler için: bolusun tamamını en başta vermek hipoya neden olabilir, çünkü insülin sindirimden daha hızlı etki eder.
* **KŞ yükselişiyle** kendi başına başa çıkması için **AAPS**'e daha fazla alan bırakmak. Her iki durumda da **AAPS**, gerekli gördüğünde/gördüğü anda bolusun eksik kısmını SMB'lerle telafi eder.

**Bolus danışmanını kullan**

Etkinleştirildiğinde, hiperglisemideyken bolus sihirbazını kullanırsanız bir uyarı alırsınız. Bu uyarı, ön bolus yapıp **KŞ** değeriniz hedef aralığa döndüğünde yemek yemek isteyip istemediğinizi sorar.

(Preferences-advanced-settings-overview)=
### Süperbolus

**AAPS** 3.x'teki Süperbolus seçeneği **AAPS** 4'te bir ayar olarak bulunmaz.

## Döngü

Döngü modunu şimdi değiştirmek için [AAPS ekranları > Ana ekran > Döngü durumu](#AapsScreens-loop-status) bölümüne bakın.

(Preferences-minimal-request-change)=
### Açık modda minimum değişiklik

**Açık Döngü** kullanırken, **AAPS** bazal oranının değiştirilmesini her önerdiğinde bildirim alırsınız. Bildirim sayısını azaltmak için [daha geniş bir KŞ hedef aralığı](#profile-glucose-targets) kullanabilir veya "**Açık modda minimum değişiklik**" ayarının yüzdesini artırabilirsiniz. Bu, bir bildirimi tetiklemek için gereken göreli değişikliği tanımlar.

![Ayarlar > Döngü](../images/preferences/settings_loop.png)

## Gelişmiş Öğün Yardımı (AMA) veya Süper Mikro Bolus (SMB)

[Konfigürasyon > APS](../SettingUpAaps/ConfigBuilder.md) ayarlarınıza bağlı olarak iki algoritma arasında seçim yapabilirsiniz:

- [Advanced meal assist (OpenAPS AMA) (Gelişmiş Öğün Yardımı)](#Open-APS-features-advanced-meal-assist-ama) - algoritmanın 2017'deki hâli
- [Super Micro Bolus (OpenAPS SMB) (Süper Mikro Bolus)](#Open-APS-features-super-micro-bolus-smb) - yeni başlayanlara önerilen en güncel algoritma

[**AAPS** 3.3 sürümünden](#version3300) itibaren [Dinamik İDF](../DailyLifeWithAaps/DynamicISF.md) özelliği OpenAPS SMB'nin içine taşınmıştır.

### OpenAPS AMA

OpenAPS AMA ile ilgili tüm ayarlar, [AAPS'in temel özellikleri > Advanced Meal Assist (AMA)](#Open-APS-features-advanced-meal-assist-ama) bölümünde açıklanmıştır.

(Preferences-openaps-smb-settings)=
### OpenAPS SMB

OpenAPS SMB ile ilgili tüm ayarlar, [AAPS'in temel özellikleri > Süper Mikro Bolus (SMB)](#Open-APS-features-super-micro-bolus-smb) bölümünde açıklanmıştır.

Gördüğünüz ayarların listesi, [Görevler](../SettingUpAaps/CompletingTheObjectives.md)deki ilerlemenize ve [Basit mod](#preferences-simple-mode) ayarına bağlıdır. Yeni bir kurulumda yalnızca **Dinamik hassasiyet kullanın** gösterilir. Görevler tamamlandığında bölüm şöyle görünür:

![Ayarlar > OpenAPS SMB, birinci kısım](../images/preferences/settings_openaps_smb_1.png)

![Ayarlar > OpenAPS SMB, SMB seçenekleri](../images/preferences/settings_openaps_smb_2.png)

![Ayarlar > OpenAPS SMB, UAM ve gereken karbonhidrat](../images/preferences/settings_openaps_smb_3.png)

Bölümün en altındaki **Gelişmiş Ayarlar**, normalde değiştirmeniz gerekmeyen değerleri içerir:

![Ayarlar > OpenAPS SMB > Gelişmiş Ayarlar](../images/preferences/settings_openaps_smb_advanced.png)

![Ayarlar > OpenAPS SMB > Gelişmiş Ayarlar, devamı](../images/preferences/settings_openaps_smb_advanced_2.png)

## Emilim ayarları

![Ayarlar > Emilim ayarları](../images/preferences/settings_absorption.png)

(Preferences-min_5m_carbimpact)=
### SMB min. 5 dk karb etkisi (min_5m_carbimpact)

Ayar, [basit modda](#preferences-simple-mode) gizlidir.

Algoritma, [karbonhidratların ne zaman emildiğini](../DailyLifeWithAaps/CobCalculation.md) belirlemek için KŞ etkisini (BGI, kan şekeri etkisi) kullanır.

Karbonhidrat emilimi kanınızın tepkilerine göre dinamik olarak hesaplanamadığı zamanlarda, **AAPS** karbonhidratlarınıza varsayılan bir azalma uygular. Temelde bir güvenlik önlemidir. Bu değer yalnızca **CGM** okumalarında boşluk olduğunda veya fiziksel aktivite, normalde **AAPS**'in AKRB'yi azaltmasına neden olacak kan şekeri yükselişini tamamen "tükettiğinde" kullanılır.

Basitçe söylemek gerekirse: Algoritma, mevcut insülin vb. dozundan etkilendiğinde KŞ'lerinizin nasıl davranması *gerektiğini* "bilir". Beklenen davranıştan pozitif bir sapma olduğunda, bir miktar karbonhidrat emilmiş/azalmış sayılır. Büyük değişiklik=çok karbonhidrat vs.

The min_5m_carbimpact is the minimum effect of carbs on your BG, in mg/dL per 5 minutes (also when you use mmol/L). While you have COB, **AAPS** takes at least this much away from COB every 5 minutes, even when your BG does not show it.

To see what the value means in grams of carbs, divide it by your carb sensitivity and multiply by 12. The carb sensitivity is your ISF divided by your IC: it tells how much 1 g of carbs raises your BG. The result is the minimum amount of carbs that leaves COB per hour.

For example, with an ISF of 40 mg/dL per unit and an IC of 10 g per unit, 1 g of carbs raises BG by 4 mg/dL. A value of 8 then means that COB goes down by at least 8 ÷ 4 × 12 = 24 g per hour.

There are two settings, each with its own default. Both take values from 1 to 12:

- **SMB min 5m carbs impact**, default 8: used with the sensitivity plugin **Sensitivity Oref1**.
- **AMA min 5m carbs impact**, default 3: used with the other sensitivity plugins.

You do not need to change one of them by hand when you change the sensitivity plugin or the algorithm. The defaults were chosen by the developers of the algorithm as a failsafe. They are not clinically tested values. The source is [OpenAPS's preferences and safety settings documentation](https://openaps.readthedocs.io/en/latest/docs/While%20You%20Wait%20For%20Gear/preferences-and-safety-settings.html?highlight=carbimpact#min-5m-carbimpact).

```{admonition} Be careful when you change this value
:class: warning
- A value that is **too high** brings COB to zero too early. The loop then gives less insulin, and your BG can stay high for some time.
- A value that is **too low** keeps COB for hours after the carbs are absorbed. The loop then gives insulin for carbs that are no longer there, which can cause hypoglycemia. This is the more dangerous side.

Change the value in small steps, and watch your COB and BG after meals for several days.
```

If COB often goes to zero too early, or if you often see the orange dots described below, check your IC and ISF first: see [Why does the algorithm not detect COB correctly?](#cob-calculation-why-not-detected). For a meal that is absorbed slowly, [extended carbs](../DailyLifeWithAaps/ExtendedCarbs.md) spread the carbs over several hours.

Ana ekrandaki AKRB grafiği, min_5m_carbimpact kullanıldığında AKRB eğrisinin üst kısmı boyunca turuncu noktalar gösterir.

![AKRB grafiği](../images/main/cob_graph_min_5m_carbimpact.png)

### Emilim kesme

Herhangi bir öğünün emilmiş sayıldığı süre; kalan karbonhidratlar silinir. Sık sık yüksek yağlı veya proteinli yemekler yiyorsanız, yemek emilim sürenizi artırmanız gerekecektir.

### Gelişmiş ayarlar - otoduyarlılık oranı

![Emilim gelişmiş ayarları](../images/preferences/settings_absorption_advanced.png)

- Minimum ve maksimum [Otoduyarlılık](#Open-APS-features-autosens) oranını belirleyin.
- Normalde standart değerler (maks. 1,2 ve min. 0,7) değiştirilmemelidir.

## Pompa

![Ayarlar > Pompa](../images/preferences/settings_pump.png)

### BT Watchdog

Gerekirse BT Watchdog'u etkinleştirin (örneğin Dana pompaları için). Pompaya bağlantı kurulamazsa Bluetooth'u bir saniyeliğine kapatır. Bu, Bluetooth yığınının donduğu bazı telefonlarda yardımcı olabilir.

## Pompa Ayarları

Buradaki seçenekler, [Konfigürasyon > Pompa](#Config-Builder-pump) bölümünde seçtiğiniz pompa sürücüsüne göre değişir. Pompanızı [pompa ile ilgili talimatlara](../Getting-Started/CompatiblePumps.md) göre eşleştirin ve ayarlayın.

Örneğin **Sanal pompa** ile bölümün adı **Sanal pompa ayarları** olur. You choose the **Pump type** the virtual pump imitates. The pump status is always uploaded to Nightscout, so the switch "Upload pump status to NS" is gone:

![Ayarlar > Sanal pompa ayarları](../images/preferences/settings_virtual_pump.png)

## Tidepool

Daha fazla bilgi özel [Tidepool](../SettingUpAaps/Tidepool.md) sayfasındadır.

(Preferences-nsclient)=
## NSClientV3

![Ayarlar > NSClientV3](../images/preferences/settings_nsclient.png)

NSClient eklentisi (konfigürasyon menüsünde **NSClientV3** olarak gösterilir) verilerinizi Nightscout ile senkronize eder. Nightscout API v3'ü kullanır.

```{admonition} Data uploaders
:class: warning

NSClientV3 kullanırken tüm yükleyiciler Nightscout API v3'ü kullanmalıdır. Başka bir yükleyici (örneğin CGM uygulamanız) API v3 uyumlu değilse, Nightscout'a **AAPS'in tüm verileri yüklemesine izin verin** (KŞ, tedaviler, ...) ve o yükleyiciyi devre dışı bırakın.
```

- *Nightscout URL*'nizi ayarlayın (örneğin <https://yoursitename.yourplatform.dom>).
- **URL'nin sonunda /api/v1/ OLMADAN olduğundan emin olun.**
- Nightscout'ta bir *[Yönetici belirteci (Admin token)](https://nightscout.github.io/nightscout/security/#create-a-token)* oluşturun (V3 API'yi kullanmak için [Nightscout 15](https://nightscout.github.io/update/update/) gerekir, **AAPS** 4.0.2 için ise Nightscout 15.0.9 veya daha yenisi gerekir) ve bunu **Nightscout erişim belirteci** alanına girin (API Secret'ınızı değil!). **AAPSClient**'ta bunun yerine ana telefonun QR kodunu tarayabilirsiniz. Bu, istemcinin kendi belirtecini ayarlar. PIN ile eşleştirilen bir istemci, eşleştirmeden sonra kendi belirtecini ana telefondan alır. Bkz. [İstemcinin kendi Nightscout belirteci](#client-master-control-own-token).
- 1. Görevde takılıp kalırsanız, burada yazım hatası olup olmadığını iki kez kontrol edin.

(Preferences-nsclient-synchronization)=
### Senkronizasyon

**AAPS** 4.0.2'den itibaren senkronizasyon ayarı yoktur. **AAPS** tüm verilerini Nightscout'a yükler ve ondan yalnızca KŞ'yi (KŞ kaynağınız Nightscout olduğunda), yiyecek listesini ve bir **Tam senkronizasyon**'un verilerini alır. Bkz. [Ana birimin Nightscout'tan aldıkları](#client-master-control-hardened-mode).

Bir websocket, Nightscout bağlantısını açık tutar, böylece veriler ve komutlar hemen ulaşır. **AAPSClient** her zaman bir websocket kullanır. Ana telefon yalnızca **İstemci kontrolüne izin ver** açıkken veya KŞ kaynağı Nightscout iken websocket kullanır; aksi halde Nightscout'u 5 dakikada bir kontrol eder.

### Alarm seçenekleri

![Alarm seçenekleri](../images/preferences/settings_nsclient_alarms.png)

- Alarm seçenekleri, uygulama üzerinden hangi Nightscout alarmlarının kullanılacağını seçmenizi sağlar. Bir Nightscout alarmı tetiklendiğinde **AAPS** alarm verir.
- Alarmların çalması için [Nightscout değişkenlerinizde](https://nightscout.github.io/nightscout/setup_variables/#alarms) Acil Yüksek, Yüksek, Düşük ve Acil Düşük alarm değerlerini ayarlamanız gerekir.
- Yalnızca Nightscout bağlantınız varken çalışırlar ve ebeveynler/bakım verenler için tasarlanmıştır.
- Ana telefonda yalnızca **İstemci kontrolüne izin ver** açıkken veya KŞ kaynağı Nightscout iken çalışırlar, çünkü telefon yalnızca o zaman bir websocket'i açık tutar.
- **CGM** kaynağı telefonunuzdaysa (örneğin xDrip veya BYODA), Nightscout alarmları yerine o uygulamanın alarmlarını kullanın.
- NS duyuruları, Nightscout [duyurularını](https://nightscout.github.io/nightscout/discover/#announcement) **AAPS** bildirimlerinde gösterir.
- Nightscout alarms and announcements arrive through the websocket connection. On a main phone they only work while **Allow client control** is on or Nightscout is the BG source; otherwise a note under both switches says so.
- Belirli bir süre Nightscout'tan veri gelmediğinde çalan eski veri ve acil eski veri alarmlarının eşiğini değiştirebilirsiniz.

### Uzaktan kontrol

**İstemci kontrolüne izin ver**, eşleştirilmiş **AAPSClient** telefonlarının bu telefona komut göndermesine izin verir. Basit modda da varsayılan olarak kapalıdır. Aynı anahtar, eşleştirilmiş istemcilerin yönetildiği **Yönet → Yetkili istemciler** ekranının en üstündedir. Açıkken telefon Nightscout'a bir websocket'i açık tutar; bu biraz daha fazla pil kullanır. Anahtar **AAPSClient**'ta gösterilmez. Ayrıntılar için [İstemci / Ana birim kontrolü](../RemoteFeatures/ClientMasterControl.md) sayfasına bakın.

### Bağlantı Ayarları

![NSClient bağlantı ayarları](../images/preferences/settings_nsclient_connection.png)

- Bağlantı ayarları, Nightscout bağlantısının ne zaman etkin olacağını belirler.
- Nightscout yüklemesini yalnızca Wi-Fi ile veya hatta belirli Wi-Fi SSID'leri ile sınırlayın.
- Yalnızca belirli bir Wi-Fi ağını kullanmak istiyorsanız, o ağın Wi-Fi SSID'sini girebilirsiniz.
- Birden çok SSID noktalı virgülle ayrılabilir.
- Tüm SSID'leri silmek için alana boşluk girin.

(Preferences-advanced-settings-nsclient)=
### Gelişmiş ayarlar (NSClientV3)

![NSClient gelişmiş ayarları](../images/preferences/settings_nsclient_advanced.png)

Gelişmiş ayarlardaki seçenekler kendi kendini açıklar.

## SMS Komünikatör

Daha fazla bilgi özel [SMS Komutları](../RemoteFeatures/SMSCommands.md) sayfasındadır.

(preferences-wear)=
## Wear

Bu bölüm, **Wear** eklentisi [Konfigürasyon > İletişim](#Config-Builder-wear) bölümünde etkinleştirildiğinde gösterilir. Daha fazla bilgi özel [Wear OS akıllı saat](../WearOS/WearOsSmartwatch.md) ve [Wear OS akıllı saatiniz üzerinden AAPS'in kullanımı](../RemoteFeatures/RemoteControlWearOS.md) sayfalarındadır.

![Ayarlar > Wear](../images/preferences/settings_wear.png)

- **Wear kontrolü**: tedavilerin ve diğer eylemlerin saatten gönderilmesine izin verir. Bu ayar kapalıysa saat yalnızca verileri gösterir: telefon saatten gelen her komutu reddeder ve bir kontrol ekranı açacak bir komplikasyona dokunmak bunun yerine saatte **AAPS** menüsünü açar.

**Wear Sihirbazı Ayarları**, saatteki bolus sihirbazının sonucuna hangi hesaplamaların dahil edileceğini belirler. Saatte yalnızca karbonhidratı girersiniz. Bu anahtarlar, telefondaki bolus sihirbazında yapacağınız seçimlerin yerini alır:

- **Sihirbaza KŞ'yi dahil et**: mevcut glikozunuz ile hedefiniz arasındaki fark için bir düzeltme ekler.
- **Sihirbaza geçici hedefi dahil et**: bu düzeltme için profil hedefi yerine çalışan geçici hedefi kullanır.
- **Sihirbaza eğilimi dahil et**: mevcut glikoz eğilimini hesaba katar.
- **Sihirbaza AKRB dahil et**: hâlâ aktif olan karbonhidratlar için insülin ekler.
- **Sihirbaza AİNS dahil et**: hâlâ aktif olan insülini çıkarır.

![Ayarlar > Wear > Wear Sihirbazı Ayarları](../images/preferences/settings_wear_wear_wizard.png)

**Özel saat arayüzü ayarları**, **Özel saat arayüzlerine izin ver** seçeneğini içerir. Özel bir saat arayüzü dosyası, bazı saat ayarları için değerler içerebilir. Bu anahtar açıkken, böyle bir saat arayüzünün yüklenmesi saatteki bu ayarları değiştirebilir. Kapalıyken saat arayüzü yüklenir ama ayarlar olduğu gibi kalır:

![Ayarlar > Wear > Özel saat arayüzü ayarları](../images/preferences/settings_wear_custom_watchface.png)

**Genel Ayarlar**, her SMB verildiğinde saatte bildirim almak için **SMB'yi bildir** seçeneğini içerir:

![Ayarlar > Wear > Genel Ayarlar](../images/preferences/settings_wear_general.png)

## OtoAyar

Bu bölüm, **OtoAyar** eklentisi [Konfigürasyon > Genel](#Config-Builder-autotune) bölümünde etkinleştirildiğinde gösterilir. Ayarlar özel [OtoAyar](../AdvancedOptions/Autotune.md) sayfasında açıklanmıştır.

![Ayarlar > OtoAyar](../images/preferences/settings_autotune.png)

## Otomasyon

![Ayarlar > Otomasyon](../images/preferences/settings_automation.png)

Hangi konum hizmetinin kullanılacağını seçin:

- Pasif konumu kullan: **AAPS** konumu yalnızca başka uygulamalar istediğinde alır
- Ağ konumunu kullan: Wi-Fi'nizin konumu
- GPS konumunu kullan (Dikkat! Aşırı pil tüketimine neden olabilir!)

## Yerel uyarılar

![Ayarlar > Yerel uyarılar](../images/preferences/settings_local_alerts.png)

Ayarlar açıklayıcı olmalıdır.

**Rahatsız Etmeyin modunu geçersiz kıl** (varsayılan olarak açık): **AAPS** alarmları, telefon sessizdeyken veya Rahatsız Etmeyin modundayken bile çalar. **AAPS**'in bu modlara uyması gerekiyorsa bunu kapatın: bu durumda alarmlar çalmaz, Rahatsız Etmeyin modunda ise telefonda ve saatte yalnızca titreşir. Rahatsız Etmeyin modunda gelen döngü önerileri sessiz gösterilir.

Bir alarm çaldığında alarm ekranı **5 dakika sessize al**, **Alarmı sessize al** (ekran açık kalır, böylece mesajı okuyabilirsiniz) ve **Sessize al ve kapat** seçeneklerini sunar. Bildirim alanında alarm bildirimini kaydırarak kapatmak alarmı susturur. Daha sonra **AAPS**'i açtığınızda, yanıtlamadığınız bir alarm yeniden gösterilir.

(preferences-alarm-sound-volume-vibration)=
### Alarm sesi, ses düzeyi ve titreşim

- **Ses**: **AAPS** alarm sesleri uygulamaya yerleşiktir ve değiştirilemez.
- **Ses düzeyi**: **AAPS**'in kendine ait bir ses düzeyi ayarı yoktur. **Rahatsız Etmeyin modunu geçersiz kıl** açıkken alarmlar telefonun alarm ses düzeyini izler. Kapalıyken bildirim ses düzeyini izler.
- **Bildirim ses düzeyini kademeli olarak artırın** (varsayılan olarak açık): Alarm sessiz başlar ve giderek yükselir. Alarmın hemen tam ses düzeyinde çalması için bunu kapatın.
- **Titreşim**: Telefonun ayarlarında **Uygulamalar** > **AAPS** > **Bildirimler** bölümüne gidin. **AAPS alarmları** listesi ilk alarmdan sonra orada görünür. Bir alarmın **Titreşim** ayarını açmak veya kapatmak için o alarma dokunun. Bu alarmları açık tutun.

![Telefonun bildirim ayarlarındaki AAPS alarmları](../images/preferences/settings_alarm_channels.png) ![Bir AAPS alarmının titreşim ayarı](../images/preferences/settings_alarm_channel.png)

- Glikoz alarmları (yüksek, düşük, veri yok) CGM uygulamanızdan veya Nightscout'tan gelir: Bunların sesini ve titreşimini orada ayarlayın.

(preferences-maintenance-settings)=
## Bakım ayarları

![Ayarlar > Bakım](../images/preferences/settings_maintenance.png)

**E-Posta alıcısı**: Günlüklerin standart alıcısı <logs@aaps.app> adresidir.

**Gönderilecek günlük kaydı sayısı**: günlükleri gönderdiğinizde en son günlük dosyalarından kaç tanesinin ekleneceği.

**Veri seçenekleri**

![Veri seçenekleri](../images/preferences/settings_data_choices.png)

Geliştiricilere çökme raporları göndererek **AAPS**'in daha da geliştirilmesine yardımcı olabilirsiniz.

**Gözetimsiz Ayarlar Dışa Aktarımı**<br/> Bu özelliği etkinleştirerek **AAPS**'in ayarları sizin müdahaleniz olmadan dışa aktarmasına izin verirsiniz. Bunun için ana parola, bir sonraki elle dışa aktarmada güvenli bir şekilde (yalnızca) telefonunuzda saklanır. Saklanan parola en fazla 4 hafta boyunca kullanılır. 4 hafta sonra parolanın süresinin dolmak üzere olduğu size bildirilir. 1 haftalık ek süre boyunca parola, bakım menüsünden ayarları manuel olarak dışa aktararak yenilenebilir.

1 haftalık ek süre dolduktan sonra saklanan parolanın süresi biter. Otomatik ayar dışa aktarımları iptal edilir ve kullanıcıya bildirim gönderilerek parolayı yeniden girmesi istenir. [(**Otomatik ayar dışa aktarımları**)](../DailyLifeWithAaps/Automations.md#automating-preference-settings-export), Tedaviler altındaki **AAPS** 'Careportal' ve 'Kullanıcı girişi' listelerine kaydedilir.

Bu seçeneği etkinleştirdikten sonra mutlaka manuel bir ayar dışa aktarımı yapın. Bu sırada parolanız istenir ve **AAPS** onu saklayabilir.

### Günlük dosyaları

AAPS, sorun giderme için günlükleri kaydeder.

Bu özelliği devre dışı bırakmayın: bir sorun çıktığında nedenini anlamaya yardımcı olur.

Günlükleri geliştiricilere göndermeniz gerekiyorsa, e-postada sorunu doğru bir şekilde açıkladığınızdan emin olun. Günlükleri yalnızca sizden istendikten sonra, [GitHub'daki bir sorun bildirimine](https://github.com/nightscout/AndroidAPS/issues) bağlı olarak göndermeniz tercih edilir.

AAPS günlüklerini telefon belleğinizde -> Android -> data -> info.nightscout.androidaps -> files konumunda bulabilirsiniz.

Günlük işlemleri (günlük ayarları, günlükleri gönderme ve silme) ve dosya yönetimi, ana ekranın sol üst köşesindeki **menüden** (☰) açılan **Bakım** ekranında bulunur:

![Bakım ekranı](../images/preferences/maintenance_file_management.png)

(preferences-maintenance-logdirectory)=

### Yerel AAPS dizinini ayarlama

**Bakım** ekranında **AAPS dizini** de bulunur. Bu ayar, kullanıcının telefonunda **AAPS**'in tercihleri, günlükleri ve diğer dosyaları saklayacağı bir dizin seçmesini sağlar. Bir dizin seçildiğinde, yolu (örneğin `Documents/AAPS`) **AAPS dizini** altında gösterilir. Böylece dosyalarınızın nereye kaydedildiğini her zaman görebilirsiniz.

Doğrudan telefon belleğinizin ana klasöründe bir dizin kullanmanız şiddetle önerilir. Varsayılan AAPS'tir.

![Yerel dizin konumu](../images/preferences/maintenance_settings_directory.png)

AAPS'in bir alt dizinini seçerseniz bir hata mesajı görürsünüz. "Tamam" düğmesine dokunun ve doğru dizini (bir üst dizini) seçerek tekrar deneyin. Ne yaptığınızı tam olarak bilmiyorsanız "Kapat" seçeneğini seçmeyin.

![Yerel dizin konumu](../images/preferences/maintenance_settings_wrongdirectory.png)

Android, dizin iznini sessizce geri alabilir. Örneğin **AAPS**'i yeniden yüklediğinizde veya depolama alanını temizlediğinizde. Bu olduğunda **AAPS** kalıcı bir **AAPS dizinine erişim kaybedildi** bildirimi gösterir. Siz buraya dönüp dizini yeniden seçene kadar yerel ayar dışa aktarımı çalışmaz. Bunu hemen yapın. Aksi takdirde telefondaki yedekleriniz artık güncellenmez.

(preferences-maintenance-cloud)=

### Bulut dizini ayarlama

Ayarlarınızı, günlüklerinizi ve CSV verilerinizi bir bulut hizmetine aktarabilirsiniz.

1. **Menüyü** (☰) açın, **Bakım**'ı seçin ve **Bulut Dizini**'ne dokunun (**Dosya yönetimi** altında).

   ![Bakım menüsünde Bulut Dizini](../images/preferences/maintenance_settings_cloud.png)

2. **Depolama Türünü Seçin** penceresinde **Google Drive**'ı seçin.

   ![Depolama Türünü Seçin diyaloğu](../images/preferences/maintenance_cloud_select_storage.png)

3. Bir Google oturum açma sayfası açılır. Yedeklerinizi tutacak Google hesabını seçin ([AAPS için ayrı bir Google hesabı](../UsefulLinks/DedicatedGoogleAccountForAaps.md) kullanabilirsiniz).

   ![Google oturum açma sayfası: bir hesap seçin](../images/preferences/maintenance_cloud_google_account.png)

4. Hesabın doğru hesap olduğunu kontrol edin ve **AAPS**'e erişim vermek için **Devam**'a dokunun. Bulut dizinini daha önce ayarladıysanız, sayfada **AAPS**'in zaten bazı erişim izinleri olduğu yazar.

   ![AAPS'e erişim vermeyi soran Google sayfası ve Devam düğmesi](../images/preferences/maintenance_cloud_google_access.png)

5. **AAPS**'e döndüğünüzde ana ekranın altında **Bulut depo kimlik doğrulaması başarılı** mesajı görünür:

   ![Bulut depo kimlik doğrulaması başarılı mesajı](../images/preferences/maintenance_cloud_auth_success.png)

   **Bakım** menüsünde **Bulut Dizini** artık yeşil bir noktaya sahiptir ve **Kayıtları gönder**, **Ayarları dışa aktar**, **Ayarları içe aktar** ve **Kullanıcı Girişlerini Excel'e Aktar (csv)** yanındaki **Bulut** düğmeleri kullanılabilir.

   ![Bulut depolama ayarlanmış Bakım menüsü: Bulut düğmeleri kullanılabilir ve Bulut Dizini'nde temizleme simgesi var](../images/preferences/maintenance_settings_cloud_ready.png)

Buluta dışa aktarmayı durdurmak için **Bakım** menüsündeki **Bulut Dizini** satırının sonundaki **✕** (**Ayarları Temizle**) simgesine dokunun (bir bulut hizmeti ayarlandığında gösterilir) ve **Bulut Ayarlarını Temizle** ile onaylayın. Bu, yerel depolamaya geri döner ve yetkilendirmeyi siler.

## Open Humans

Verilerinizi araştırma projelerine bağışlayarak topluluğa yardımcı olabilirsiniz! Ayrıntılar [Open Humans sayfasında](../SupportingAaps/OpenHumans.md) açıklanmıştır.

**Ayarlar → Open Humans** bölümünde verilerin ne zaman yükleneceğini belirleyebilirsiniz
- sadece Wi-Fi'ye bağlıyken
- sadece şarj olurken
