# AAPS dokümantasyonuna hoş geldiniz

![görsel](./images/basic-outline-of-AAPS.png)

```{admonition} Latest Release
:class: note

30 Kasım 2026: Sürüm 4.0.1 yayınlandı. Yenilikleri görmek için [Sürüm notları](#latestrelease) sayfasına bakın ve güncellemek için [güncelleme kılavuzundaki](./Maintenance/UpdateToNewVersion.md) talimatları izleyin.

```

Android APS (**AAPS**), insüline bağımlı diyabetle yaşayan kişiler için açık kaynaklı bir uygulamadır. Android akıllı telefonlarda çalışan bir yapay pankreas sistemidir (APS). **AAPS** bir OpenAPS yazılım algoritması kullanır ve gerçek bir pankreasın yaptığını yapmayı amaçlar: otomatik insülin dozlaması ile kan şekeri düzeylerini sağlıklı sınırlar içinde tutmak. **AAPS**'i kullanmak için **üç** uyumlu cihaza ihtiyacınız vardır: **(1)** bir Android telefon, **(2)** bir sürekli glikoz monitörü (CGM) ve **(3)** FDA/CE onaylı bir insülin pompası. Ayrıca **AAPS**'i uzaktan kontrol etmek, verilerinizi paylaşmak ve bir raporlama sunucusunda saklamak için **(4)** bulut hizmetleri ve **(5)** bir akıllı saat ekleyebilirsiniz.

Bu dokümantasyon, **AAPS**'in nasıl kurulacağını ve kullanılacağını açıklar. **AAPS** dokümantasyonunda soldaki menüyü (ve kullanışlı **dokümantasyonda arama** işlevini) veya bu sayfanın altındaki [dizini](#index-aaps-documentation-index) kullanarak gezinebilirsiniz.

## AAPS dokümantasyonuna genel bakış ("Dokümanlar")

**1) Başlarken** bölümünde [APS ve AAPS'e giriş](Getting-Started/Introduction.md), bir yapay pankreas sisteminin (APS) ne yapmak için tasarlandığına dair genel kavramı açıklar. Genel olarak döngü kullanımının arka planını, **AAPS**'in neden geliştirildiğini anlatır, **AAPS**'i diğer sistemlerle karşılaştırır ve güvenlik konusunu ele alır. Klinik ekibinizle **AAPS** hakkında nasıl konuşabileceğiniz konusunda öneriler verir, **AAPS** uygulamasını neden sadece indirmek yerine kendiniz oluşturmanız gerektiğini açıklar ve tipik bir **AAPS** sisteminin bağlantılarına genel bir bakış sunar. Ayrıca erişilebilirliği ve **AAPS**'ten kimlerin yararlanabileceğini de ele alır.

[AAPS ile başlamaya hazırlık](./Getting-Started/PreparingForAaps.md), güvenlikle ilgili konular ve **AAPS** ile uyumlu telefonlar, CGM'ler (Sürekli Glikoz Monitörleri) ve insülin pompaları hakkında daha fazla bilgi verir. İzleyeceğiniz sürece genel bir bakış sunar ve **AAPS**'in tüm işlevlerini kullanabilmeniz için gereken yaklaşık süreyi verir. Bu bölüm, **AAPS** kurulumunuzu olabildiğince hızlı ve verimli bir şekilde bir araya getirmeniz için sizi teknik olarak hazırlar. [Uyumlu CGM'ler](./Getting-Started/CompatiblesCgms.md) alt bölümü, CGM kurulumunuzu nasıl en iyi hale getireceğinizi ve hangi yumuşatma seçeneklerinin en iyi olduğunu açıklar.

Artık süreci iyi anladığınıza göre **AAPS** döngünüzü kurmaya başlayabilirsiniz.

**2) Uygulamayı oluşturma** bölümü, **AAPS** uygulamasını neden sadece indirmek yerine kendiniz oluşturmanız gerektiğini açıklar ve sizi adım adım [AAPS'i oluşturma](./SettingUpAaps/BuildingAaps.md) (tarayıcı, Android Studio veya komut satırı ile) ve ardından uygulamayı telefonunuza aktarma ve yükleme sürecinden geçirir. Bölüm, isteğe bağlı bir adımla başlar: oluşturduğunuz uygulamaları ve yedeklerinizi saklamak için [ayrı bir Google hesabı](./UsefulLinks/DedicatedGoogleAccountForAaps.md) açmak. Ayrıca [Android geliştirici doğrulamasını](#android-developer-verification) da açıklar. Bu, Google'ın Eylül 2026'dan itibaren kullanıma sunduğu ve kendi oluşturduğunuz uygulamaların nasıl yüklendiğini etkileyen bir değişikliktir.

**3) Raporlama sunucusunu kurma** bölümü, verilerinizi inceleyip paylaşabilmeniz için raporlama sunucunuzu (Nightscout veya Tidepool) seçmeyi ve [raporlama sunucusunu kurmayı](./SettingUpAaps/SettingUpTheReportingServer.md) anlatır.

**4) [AAPS'i yapılandırma](./SettingUpAaps/SetupWizard.md)** bölümü, **AAPS** uygulamasını Kurulum Sihirbazı ile kurmayı, uygulamayı CGM uygulamanıza ve gerçek ya da sanal bir insülin pompasına bağlamayı ve **AAPS**'i raporlama sunucunuza bağlamayı anlatır. Ardından güvenli, dikkatle ayarlanmış, adım adım bir süreçle **AAPS**'in yapabildiği her şeyi öğrenirsiniz. Bu süreç, bir sonraki aşamaya, yani genellikle bir sonraki "Görev" olarak adlandırılan aşamaya geçmeden önce, sizin (veya çocuğunuzun) tüm farklı seviyeleri ve menü ayarlarını iyice tanımanızı ve rahatça kullanmanızı sağlar. Uygulamadaki daha gelişmiş seçenekleri kullanmaya başlamak için yeterli deneyime sahip olana kadar bu şekilde ilerlemeye devam edersiniz. Bu Görevler, **AAPS**'in daha fazla özelliğini adım adım açmak ve Açık Döngü'den Kapalı Döngü'ye geçmek için özel olarak tasarlanmıştır.

**5) [AAPS ile günlük yaşam](./DailyLifeWithAaps/AapsScreens.md)** bölümü, **AAPS**'i kullanmanıza (ve kendinize göre ayarlamanıza) yardımcı olmak için **AAPS**'in temel özelliklerini anlatır. Buna ekranları anlamak, aktif karbonhidrat (AKRB), duyarlılık, Dinamik İDF, profil değişimi, geçici hedefler, yayma karbonhidratlar (veya yKarb), otomasyonlar ve [verilerinizi](./Maintenance/Reviewing.md) geçmiş tarayıcısında ve istatistiklerde inceleme dahildir. Ayrıca farklı öğün türlerinin nasıl yönetileceği, kanül ve sensör değişimleri, akıllı telefon güncellemeleri, yaz saati değişiklikleri, [AAPS ile seyahat](DailyLifeWithAaps/TimezoneTraveling-DaylightSavingTime.md) ve spor gibi sık karşılaşılan konuları da ele alır. Sık sorulan sorular ve yanıtları sorun giderme bölümündedir.

**6) [AAPS'in uzaktan özellikleri](./RemoteFeatures/RemoteControl.md)** bölümü, **AAPS**'in gerçek bir güçlü yönünü öne çıkarır. **AAPS**'e uzaktan komut göndermek veya sadece verilerini takip etmek için çok sayıda seçenek vardır. Bu, **AAPS**'i çocuklar için kullanmak isteyen bakıcılar için de, şekerlerini (ve diğer değerleri) sadece telefonda değil daha rahat bir şekilde (saatte, arabada _vb._) izlemek isteyen veya yakınlarının da verileri izlemesini isteyen diyabetli yetişkinler için de aynı derecede yararlıdır. Bu bölüm ayrıca glikoz değerlerini arabada görebilmeniz için Android Auto kullanımını da anlatır.

**7) [Wear OS akıllı saatler](./WearOS/BuildingAapsWearOS.md)** bölümü, bir Android **Wear OS** akıllı saati özel **AAPS** saat arayüzleri veya özel saat arayüzleri ile, telefonunuz için uzaktan kumanda olarak veya sadece bir gösterge olarak kullanmak için bilgi ve yöntemler verir.


**8) [AAPS'in bakımı](./Maintenance/ExportImportSettings.md)** bölümü, ayarlarınızı nasıl dışa aktaracağınızı ve yedekleyeceğinizi (telefonunuzu kaybederseniz veya bozarsanız çok önemlidir) anlatır, en son sürüm notlarını verir, **AAPS**'i nasıl güncelleyeceğinizi ayrıntılı olarak anlatır ve bir sürümün kullanım ömrü sona erdiğinde ne olduğunu açıklar. Her yıl bir yeni sürüm ve 2-3 zorunlu güncelleme bekleyebilirsiniz. Tüm yazılımlarda olduğu gibi bu güncellemeleri yapmanız gerekir, çünkü küçük hatalar giderilir ve **AAPS** iyileştirilir. Sık sorulan konuları içeren, "güncelleme" için ayrı bir sorun giderme bölümü vardır.

**9) [Yardım ve sorun giderme](GettingHelp/WhereCanIGetHelp.md)** bölümü, **AAPS** ile ilgili genel yardım bulabileceğiniz en iyi yerlere sizi yönlendirir. Bir şey çalışmadığında başvuracağınız tek yer burasıdır: [Sorun giderme](GettingHelp/GeneralTroubleshooting.md) merkezi en sık görülen sorunların çözümlerini konulara göre toplar ve [SSS](UsefulLinks/FAQ.md) sık sorulan soruları yanıtlar. Bu çok önemlidir, çünkü böylece başkalarıyla olabildiğince hızlı iletişim kurabilir, sorularınızı netleştirebilir ve sık görülen sorunları çözebilirsiniz. Pek çok kişi **AAPS**'i zaten başarıyla kullanıyor, ancak herkesin bir noktada kendi başına çözemediği bir sorusu olur. Kullanıcı sayısı çok fazla olduğu için sorulara genellikle çok hızlı, çoğu zaman sadece birkaç saat içinde yanıt verilir. Yardım istemekten çekinmeyin, aptalca soru diye bir şey yoktur! Herhangi bir deneyim düzeyindeki tüm kullanıcıları, güvenli bir şekilde çalışmaya başlamalarına yardımcı olmak için gerekli olduğunu düşündükleri kadar çok soru sormaya teşvik ediyoruz. Bu bölüm, **AAPS** ve **AAPSClient** (yardımcı takip uygulaması) için genel sorun giderme bilgilerini içerir. Ayrıca **AAPS** ile ilgili teknik bir sorunun incelenmesi gerektiğini düşünüyorsanız, **AAPS** verilerinizi (günlük dosyalarını) inceleme için geliştiricilere nasıl göndereceğinizi açıklar.

**10)** bölümü **[AAPS'in gelişmiş seçenekleri](./AdvancedOptions/FullClosedLoop.md)** konusunu ele alır: örneğin **AAPS**'i hibrit kapalı döngü (öğünler için bolus _vb._) olarak kullanmaktan tam kapalı döngüye (bolus yok) nasıl geçileceği, [profilinize nasıl ince ayar yapılacağı](./GettingHelp/ProfileTuning.md) ve OtoAyar'ın nasıl kullanılacağı. Ayrıca geliştirme ve mühendislik modlarını ayrıntılı olarak anlatır. Çoğu kullanıcı bu seçeneklere bakmadan ana sürüm, yani "Master" **AAPS** sürümü ile çok iyi idare eder. Bu bölüm, kontrolü zaten iyi olan ve kurulumunu daha da iyileştirmek isteyen kullanıcılar içindir.

**11) [AAPS'i nasıl destekleyebilirsiniz](SupportingAaps/HowCanIHelp.md)** bölümünde bu projeyi destekleyebilmeniz için bilgi veriyoruz. Para, ekipman veya uzmanlık bağışlayabilirsiniz. Dokümantasyonda kendiniz değişiklik önerebilir veya yapabilir, [dokümantasyonun çevirisine](SupportingAaps/Translations.md) yardım edebilir ve Open Humans projesi aracılığıyla verilerinizi paylaşabilirsiniz.

**12) Kaynaklar** bölümü, arşivlenmiş veya ek dokümantasyon içerir. Buna **AAPS** gibi açık kaynaklı yapay pankreas teknolojisine ilgi gösteren [klinisyenler](UsefulLinks/ClinicianGuideToAaps.md) veya bu bilgileri klinisyenleriyle paylaşmak isteyen hastalar için bir alt bölüm de dahildir. Bu konu girişte de ele alınmıştır. Bu bölümde diyabet ve döngü ile ilgili daha fazla kaynak ve bilgi de bulunur. Bu bölümde, **AAPS** genelinde kullanılan kısaltmaların (veya kısa adların) listesi olan [Sözlük](./UsefulLinks/Glossary.md) de bulunur. Örneğin İDF veya GH gibi terimlerin ne anlama geldiğini burada bulabilirsiniz.


 ### **AAPS** ile başlamak mı istiyorsunuz? **AAPS** hakkında daha fazla bilgiyi [APS ve AAPS'e giriş](Getting-Started/Introduction.md) sayfasında okuyun.

```{admonition} SAFETY NOTICE
:class: danger
**AAPS**'in güvenliği, donanımınızın (telefon, pompa, CGM) güvenlik özelliklerine dayanır. Yalnızca tam olarak çalışan, FDA/CE onaylı bir insülin pompası ve CGM kullanın. Bozuk, değiştirilmiş veya kendi yaptığınız insülin pompalarını ya da CGM alıcılarını kullanmayın. Yalnızca üreticinin pompanız ve CGM'niz ile kullanım için onayladığı orijinal sarf malzemelerini (yerleştiriciler, kanüller ve insülin rezervuarları) kullanın. Test edilmemiş veya değiştirilmiş sarf malzemeleri kullanmak ölçüm hatalarına ve insülin dozlama hatalarına yol açabilir. Bu, kullanıcı için ciddi bir risktir. 

SGLT-2 inhibitörleri (gliflozinler) kullanıyorsanız **AAPS**'i kullanmayın, çünkü bu ilaçlar kan şekeri düzeylerini düşürür. Azalan insülin verilmesi nedeniyle diyabetik ketoasidoz (DKA) riskini ve düşen kan şekeri düzeyleri nedeniyle hipoglisemi riskini artırırsınız. 
```

```{admonition} Disclaimer
:class: note

- Burada anlatılan tüm bilgiler ve kodlar yalnızca bilgi ve eğitim amaçlıdır. [Nightscout](https://nightscout.github.io/) ve **AAPS**'i kullanma riski size aittir. Bilgileri veya kodu tıbbi kararlar vermek için kullanmayın. Nightscout şu anda HIPAA gizlilik uyumluluğu için herhangi bir girişimde bulunmamaktadır. 
- github.com'dan alınan kodun kullanımı herhangi bir garanti veya resmi destek içermez. Ayrıntılar için lütfen bu deponun LICENSE dosyasını okuyun.
- Tüm ürün ve şirket adları, ticari markalar, hizmet markaları, tescilli ticari markalar ve tescilli hizmet markaları ilgili sahiplerinin mülkiyetindedir. Bu adlar yalnızca bilgi vermek için kullanılır. Bu, onlarla herhangi bir bağlantımız olduğu veya onların bizi desteklediği anlamına gelmez.

**AAPS**'in şu şirketlerle hiçbir bağlantısı yoktur ve bu şirketler tarafından desteklenmez: [SOOIL](http://www.sooil.com/eng/), [Dexcom](https://www.dexcom.com/), [Accu-Chek, Roche Diabetes Care](https://www.accu-chek.com/), [Insulet](https://www.insulet.com/), [Medtronic](https://www.medtronic.com/), [Diaconn](https://www.diaconn.com/en/index.html), [EOFlow](http://www.eoflow.com/), [MicroTech Medical (Equil)](https://www.microtechmd.com/), [Medtrum](https://www.medtrum.com/), [Senseonics (Eversense)](https://www.senseonics.com/), [i-SENS (CareSens)](https://i-sens.com/), [POCTech](https://poctechcorp.com/en/), [Ottai](https://ottai.com/) veya [Syai](https://www.syai.com/).

```

(index-aaps-documentation-index)=

## AAPS dokümantasyon dizini

### Bu dokümantasyonu kullanma

```{toctree}
:titlesonly:

./NavigateDoc/ChangeLanguageVersion.md
./NavigateDoc/SearchDoc.md
./Maintenance/DocumentationUpdate.md
```

### 1) Başlarken

```{toctree}
./Getting-Started/Introduction.md
./Getting-Started/PreparingForAaps.md
./Getting-Started/ComponentOverview.md
- <./Getting-Started/CompatiblePumps.md>
- <./Getting-Started/CompatiblesCgms.md>
- <./Getting-Started/Phones.md>
- <./Getting-Started/Watches.md>
```

### 2) Uygulamayı oluşturma

```{toctree}
./UsefulLinks/DedicatedGoogleAccountForAaps.md
./SettingUpAaps/BuildingAaps.md
- <./SettingUpAaps/BrowserBuild.md>
- <./SettingUpAaps/ComputerBuild.md>
- <./SettingUpAaps/CLIBuild.md>
./SettingUpAaps/TransferringAndInstallingAaps.md
```

### 3) Raporlama sunucusunu kurma

```{toctree}
./SettingUpAaps/SettingUpTheReportingServer.md
- <./SettingUpAaps/Nightscout.md>
- <./SettingUpAaps/Tidepool.md>
```

### 4) AAPS'i yapılandırma

```{toctree}
./SettingUpAaps/SetupWizard.md
./SettingUpAaps/YourAapsProfile.md
./SettingUpAaps/ChangeAapsConfiguration.md
- <./SettingUpAaps/ConfigBuilder.md>
- <./SettingUpAaps/Preferences.md>
./SettingUpAaps/CompletingTheObjectives.md
```

### 5) AAPS ile günlük yaşam

```{toctree}
./DailyLifeWithAaps/AapsScreens.md
./DailyLifeWithAaps/KeyAapsFeatures.md
./DailyLifeWithAaps/CobCalculation.md
./DailyLifeWithAaps/SensitivityDetectionAndCob.md
./DailyLifeWithAaps/DynamicISF.md
./DailyLifeWithAaps/ProfileSwitch-ProfilePercentage.md
./DailyLifeWithAaps/TempTargets.md
./DailyLifeWithAaps/ExtendedCarbs.md
./DailyLifeWithAaps/QuickWizards.md
./DailyLifeWithAaps/Scenes.md
./DailyLifeWithAaps/Automations.md
./DailyLifeWithAaps/QuickLaunch.md
./DailyLifeWithAaps/Widgets.md
./DailyLifeWithAaps/Food.md
./DailyLifeWithAaps/GlobalSearch.md
./Maintenance/Reviewing.md
./DailyLifeWithAaps/AapsForChildren.md
./DailyLifeWithAaps/PumpsAndCannulas.md
./DailyLifeWithAaps/TimezoneTraveling-DaylightSavingTime.md
```

### 6) AAPS'in uzaktan özellikleri

```{toctree}
./RemoteFeatures/RemoteMonitoring.md
./RemoteFeatures/FollowingOnly.md
./RemoteFeatures/AndroidAuto.md
./RemoteFeatures/RemoteControl.md
./RemoteFeatures/AapsClient.md
./RemoteFeatures/ClientMasterControl.md
./RemoteFeatures/SMSCommands.md
```

### 7) Wear OS akıllı saatler

```{toctree}
./WearOS/BuildingAapsWearOS.md
./WearOS/WearOsSmartwatch.md
./RemoteFeatures/RemoteControlWearOS.md
./ExchangeSiteCustomWatchfaces/CustomWatchfaceReference.md
./ExchangeSiteCustomWatchfaces/index.md
```

### 8) AAPS'in bakımı

```{toctree}
./Maintenance/ExportImportSettings.md
./Maintenance/ReleaseNotes.md
./Maintenance/V4Changes.md
./Maintenance/UpdateToNewVersion.md
- <./Maintenance/UpdateBrowserBuild.md>
- <./Maintenance/UpdateComputerBuild.md>
./Maintenance/EndOfLife.md
```

### 9) Yardım & sorun giderme

```{toctree}
./GettingHelp/WhereCanIGetHelp.md
./GettingHelp/GeneralTroubleshooting.md
- <./GettingHelp/BluetoothTroubleshooting.md>
- <./GettingHelp/TroubleshootingNsClient.md>
- <./GettingHelp/TroubleshootingAndroidStudio.md>
- <./GettingHelp/BrowserBuildTroubleshooting.md>
- <./GettingHelp/ReinstallAaps.md>
- <./GettingHelp/AccessingLogFiles.md>
./UsefulLinks/FAQ.md
```

### 10) Gelişmiş AAPS seçenekleri

```{toctree}
./AdvancedOptions/FullClosedLoop.md
./GettingHelp/ProfileTuning.md
./AdvancedOptions/Autotune.md
./AdvancedOptions/InsulinConcentration.md
./AdvancedOptions/DevBranch.md
./AdvancedOptions/BrowserBuildCherryPick.md
```

### 11) AAPS'e nasıl destek olunur

```{toctree}
./SupportingAaps/HowCanIHelp.md
./SupportingAaps/HowToEditTheDocs.md
./SupportingAaps/Translations.md
./SupportingAaps/StateOfTranslations.md
./SupportingAaps/OpenHumans.md
```

### 12) Kaynaklar

```{toctree}
./UsefulLinks/Glossary.md
./UsefulLinks/BackgroundReading.md
./UsefulLinks/ClinicianGuideToAaps.md
```
