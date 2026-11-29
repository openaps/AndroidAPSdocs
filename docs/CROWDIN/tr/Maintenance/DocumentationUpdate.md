- - -
tocdepth: 1
- - -

# Doküman güncellemeleri & değişiklikleri

## Ekim 2026

- [AAPS Builder ile tarayıcıda oluşturma](#aaps-builder): oluşturma iş akışı sürüm 8, artık AAPS geliştiricileri tarafından [nightscout/aaps-builder](https://github.com/nightscout/aaps-builder) deposunda sürdürülüyor. Kurulum bir adım daha kısa: [kurulum sayfasının](#aaps-builder-setup) [1. adımı](#aaps-builder-step1), özel deponuzu o deponun bir kopyası olarak, oluşturma iş akışı içinde hazır şekilde oluşturur. Bu nedenle artık eklenecek bir iş akışı yoktur. Bundan sonra oluşturma adımları sizin için güncellenir: deponuz her oluşturmada AAPS geliştiricilerinin yayınladığı sürümü çalıştırır, sizin tarafınızda hiçbir değişiklik gerekmez (ve hâlâ otomatik oluşturma yoktur). Oluşturmanın kendisi değişmez ve mevcut deponuz çalışmaya devam eder. Bu otomatik güncellemeleri almak için `.github/workflows/build.yml` dosyanızı [AAPS'i güncelleme](#aaps-builder-updates) bölümünde anlatıldığı gibi bir kez değiştirin. `KEYSTORE_SET` secret'ınız olduğu gibi kalır. İsteğe bağlı [Google Drive adımı](#aaps-builder-google-drive) artık kurulum sayfasının kendisinde, telefonda veya bilgisayarda çalışıyor: hazırlık dosyası gerekmez @psonnera
- [Akıllı saatler ve AAPS](#watches-external-companion-apps): **Samsung Tizen** bölümü **Harici yardımcı uygulamalar** oldu ve **AAPS** yayınını okuyan uygulamaları listeliyor (WatchDrip+, GlucoDataHandler, G-Watch). [WatchDrip+](#watches-xiaomi-amazfit) 0.5 ve sonrası, xDrip+ olmadan doğrudan **AAPS**'e bağlanır: kurulum adımları eklendi, ayrıca [Konfigürasyon](#external-companion-apps), [Wear OS](../WearOS/WearOsSmartwatch.md) ve [Uzaktan İzleme](../RemoteFeatures/RemoteMonitoring.md) sayfalarında özetlendi. Bluejay saatleri: GTS artık üretilmiyor, güncel model güncellendi @psonnera
- [AAPS Builder ile tarayıcıda oluşturma](#aaps-builder): oluşturma iş akışı sürüm 6. Oluşturma adımları artık GitHub araçlarının ve oluşturma makinesinin tam, incelenmiş sürümlerini kullanır. `KEYSTORE_SET` secret'ına yanlış metin yapıştırıldığında oluşturma bunu açıkça bildirir. [Kurulum sayfası](#aaps-builder-setup) artık dokümantasyonun bir parçası ve çevriliyor. GitHub kullanıcı adınızı kontrol ediyor ve secret, "Page not found" (404) ve GitHub uygulaması için daha açık yardım içeriyor. `.github/workflows/build.yml` dosyanızda sürüm 5 veya daha eskisi yazıyorsa, dosyayı [AAPS'i güncelleme](#aaps-builder-updates) bölümünde anlatıldığı gibi değiştirin @psonnera
- [AAPS web yükleyicisi](#web-installer): artık diğerleri gibi çevrilen bir doküman sayfası. Eski adres hâlâ çalışıyor @psonnera
- [AAPS Builder ile tarayıcıda oluşturma](#aaps-builder): oluşturma iş akışı sürüm 3, `aapsclient3Release` varyantını ekler (**AAPSClient3**, AAPS 4.0 ve sonrası). Bunu oluşturmak için `.github/workflows/build.yml` dosyanızı [AAPS'i güncelleme](#aaps-builder-updates) bölümünde anlatıldığı gibi değiştirin @psonnera
- [Dexcom G7](../CompatibleCgms/DexcomG7.md): yeni kurulumlarda artık çalışmayan yamalı Dexcom G7 uygulaması (DiaKEM) kaldırıldı @psonnera
- [AAPS Builder ile tarayıcıda oluşturma](#aaps-builder): oluşturma iş akışı sürüm 2. Otomatik haftalık oluşturmalar kaldırıldı (zamanlama yok, `AUTO_BUILD` / `AUTO_VARIANT` değişkenleri yok, `built/…` etiketleri yok): her oluşturmayı seçtiğiniz sürüm ve varyantla siz başlatırsınız ve iş akışının deponuzda yalnızca okuma erişimi vardır. `.github/workflows/build.yml` dosyanızda sürüm 1 yazıyorsa, dosyayı [AAPS'i güncelleme](#aaps-builder-updates) bölümünde anlatıldığı gibi değiştirin. Her adım için ekran görüntüleri eklendi @psonnera
- [AAPS Builder ile tarayıcıda oluşturma](#aaps-builder): oluşturma iş akışı artık bu dokümantasyonun bir parçası. Şablon depo yok: boş bir özel depo oluşturursunuz ve iş akışını kurulum sayfasından eklersiniz (yeni 2. adım). İş akışı artık güncellemeler için dışarıdaki bir depoyu kontrol etmiyor. Deponuzu önceki şablondan oluşturduysanız, `.github/workflows/build.yml` dosyasını [AAPS'i güncelleme](#aaps-builder-updates) bölümünde anlatıldığı gibi kurulum sayfasındaki iş akışıyla değiştirin @psonnera
- Yeni sayfa [AAPS Builder ile tarayıcıda oluşturma](#aaps-builder): AAPS'i bir Android telefondan, bu sitede barındırılan bir kurulum sayfasıyla oluşturun. Otomatik haftalık oluşturma vardır ve hazırlık dosyası gerekmez. Tarayıcı ile oluşturmanın Android talimatlarının yerini alır (File Manager Plus sayfaları kaldırıldı). AAPS Builder'ı @dio99 oluşturdu, dokümanlar @psonnera

## Ağustos 2026

- [AAPS'i aktarma ve yükleme](../SettingUpAaps/TransferringAndInstallingAaps.md): *Android geliştirici doğrulaması* sayfası kurulum kılavuzuyla birleştirildi, [web yükleyicisi](#android-developer-verification-web) (APK'yı doğrudan tarayıcıdan yükleme, doğrulamadan muaf) ve kablosuz ADB eklendi @psonnera

## Temmuz 2026

- [Giriş](../Getting-Started/Introduction.md): APS bölümünün doğruluk incelemesi. Frontiers kaynağının başlığı ve bağlantısı düzeltildi; güncel bir pazar rehberi olarak değil, arka plan bilgisi olarak sunuldu. Çift hormonlu sistem ve tam kapalı döngü ifadeleri güncellendi, kontrol biriminin her zaman bir telefon uygulaması olmadığı açıklandı, ticari marka adları ve kaynaksız kullanıcı sayıları kaldırıldı ve OS-AID, *Open-Source Automated Insulin Delivery* olarak düzeltildi @psonnera
- [Sözlük](../UsefulLinks/Glossary.md): **AID**, **FCL**, **HCL** ve **OS-AID** girdileri eklendi, **APS** ve **Closed Loop** girdilerinden bağlantı verildi @psonnera
- Yeni sayfa [Android geliştirici doğrulaması](#android-developer-verification): Google'ın yaklaşan doğrulama zorunluluğunun kendi oluşturduğunuz uygulamaları yüklemeye etkisi ve ücretsiz yükleme yöntemleri (ADB, gelişmiş akış, sınırlı dağıtım hesabı) @psonnera

## Haziran 2026

- [Tarayıcı ile oluşturma](#browser-build): önce karar verilen, çok sayfalı bir akışa dönüştürüldü (Fork → anahtar deposu Seçenek 1/Seçenek 2, her cihaz için ayrı sayfa → Google Drive → Oluşturma → Sorun giderme); iç içe sekmeler kaldırıldı ve File Manager Plus kurulumu belirgin bir adım yapıldı @psonnera
- [Giriş](../Getting-Started/Introduction.md): terim *DIY* yerine *OS-AID* (Open-Source Automated Insulin Delivery) olarak değiştirildi, Trio ve Stelo eklendi, pompa/CGM uyumluluk tablosu güncellendi @tmhastings

## March 2026

- [Komut satırı ile oluşturma seçeneği eklendi](../SettingUpAaps/CLIBuild.md) @je-l
- *Bilgisayarda oluşturma (Computer Build)* adı *Android Studio ile oluşturma (Android Studio Build)* olarak değiştirildi. URL'ler için dosya adları korundu.

## January 2025

- [3.4](#version3400) sürümü ve toplu doküman güncellemesi (Sihirbaz, Android Studio ile oluşturma sürümleri, Konfigürasyon)
- CGM listesi güncellendi. Dexcom G5, Tomato, Glimp kaldırıldı.
- [Bölge rotasyonu arayüzü](#Aapsscreens-site-rotation)
- [Running mode](#AapsScreens-running-mode)
- [OtoAyar](../AdvancedOptions/Autotune.md)

## December 2025

- @robrub tarafından [profil ayarlama](../GettingHelp/ProfileTuning.md)

## October 2025

- DiaKEM: sunucu güncellemesinden sonra yeni kurulumlar çalışmıyor @psonnera
- Yamalı Libre 2 uygulaması kaldırıldı (artık kullanılmıyor): yeni sensörlerle çalışmaz @psonnera
- Omnipod DASH sayfası yeniden düzenlendi @XiTatiON

## August 2025

- Sürümler ve Android Studio ön gereksinimleri güncellendi
- [3.3.2.1](#version3321) sürümü eklendi, Android 16 ile ilgili notlar kaldırıldı (düzeltildi)
- [Tarayıcı ile oluşturma](#browser-build) eklendi @Angus

## May 2025

- [3.2.0.4 güncelleme sayfası](#update-aaps-3204) eklendi @psonnera

## January 2025

- Hızlı Asistan [uzun basma özelliği](#Preferences-quick-wizard) @emilise
- [Dinamik İDF](../DailyLifeWithAaps/DynamicISF.md) sayfası yeniden yazıldı @emilise

## December 2024

- [3.3 sürümünün](#version3300) dokümantasyonu @emilise

## November 2024

- [AAPS profiliniz](../SettingUpAaps/YourAapsProfile.md) güncellendi @emilise
- [Wear OS akıllı saatler](../WearOS/BuildingAapsWearOS.md) içeriği yeniden düzenlendi @psonnera

## October 2024

- Birkaç sayfa güncellendi:
  - [Ne kadar sürer](#preparing-how-long-will-it-take), [Bileşenlere Genel Bakış](../Getting-Started/ComponentOverview.md), [Görevleri tamamlama](../SettingUpAaps/CompletingTheObjectives.md), [AAPS profiliniz](../SettingUpAaps/YourAapsProfile.md), [Konfigürasyon](../SettingUpAaps/ConfigBuilder.md) & [Tercihler](../SettingUpAaps/Preferences.md), [AAPS ekranları](../DailyLifeWithAaps/AapsScreens.md) @emilise
  - [AKRB hesaplaması](../DailyLifeWithAaps/CobCalculation.md), [Dinamik İDF](../DailyLifeWithAaps/DynamicISF.md) @UnderCliffe10
- [Android Studio Ladybug için oluşturma talimatları](../SettingUpAaps/BuildingAaps.md) @tanja
- Teknik çalışma (dokümantasyonun yayınlama süreci, dosya düzeni...) @psonnera & @emilise

***

Mart 2022 ile Eylül 2024 arasındaki geçmiş eksik

3.2 sürümündeki yeniden düzenleme ile bazı eski bilgiler kaldırıldı. Bu bilgileri önceki doküman sürümünde bulabilirsiniz:

AAPS 3.1 dokümantasyonu [burada](https://androidaps.readthedocs.io/en/3.1/index.html) bulunabilir.

***

```{dropdown} Older updates (2019 to 2022)
**Şubat 2022**

- [KŞ kalitesi uyarı işareti](#aaps-screens-bg-warning-sign) @tanja
- [Medtronic pompa güncellemesi](../CompatiblePumps/MedtronicPump.md) @dottedfingertips
- [AAPS 3.0'a güncellemeden sonra gerekli kontroller](Update3_0.md) @tanja
- [Omnipod DASH](../CompatiblePumps/OmnipodDASH.md) @Freloner @robertrub @vanelsberg
- AAPS 3.0 için dokümanlar güncellendi (kısmen) @xJoe
- [AAPS 3.0 için Wear OS](../WearOS/WearOsSmartwatch.md) @peterleimbach

**Ocak 2022**

- [Android Studio'da Sorun Giderme](../GettingHelp/TroubleshootingAndroidStudio.md) - güncelleme @tanja

**Aralık 2021**

- [APK'yı oluşturma](../SettingUpAaps/BuildingAaps.md) - Android Studio Arctic Fox | 2020.3.1 güncellemesi @tanja
- [Dana-i](../CompatiblePumps/DanaRS-Insulin-Pump.md) bilgileri eklendi @MilosKozak

**Kasım 2021**

- Libre 2 sensörünü kalibre etmek için en iyi yöntemler
- [İDF](../UsefulLinks/FAQ.md) etkisinin yeniden açıklanması
- [Android Studio'da sorun giderme](../GettingHelp/TroubleshootingAndroidStudio.md) güncellendi
- Yamalı [Dexcom](../CompatibleCgms/DexcomG6.md) uygulaması artık kullanılmadığı için kaldırıldı

**Ekim 2021**

- [Sürüm notları](ReleaseNotes.md) AAPS 3.0 beta

**Eylül 2021**

- [AAPS uygulamasını oluşturmak](#Building-APK-recommended-specification-of-computer-for-building-apk-file) için önerilen bilgisayar özellikleri

**Haziran 2021**

- [Saat arayüzünü elle yükleme (sideload)](../WearOS/WearOsSmartwatch.md)

**Nisan 2021**

- Omnipod ve Medtronic pompaları için [iletişim cihazlarının](#CompatiblePumps-additional-communication-device) listesi
- [Nightscout](#Nightscout-manual-nightscout-setup)'ta AAPS tahminleri

**Mart 2021**

- Geliştirici iletişimi gitter'den [discord](https://discord.gg/4fQUWHZ4Mw)'a taşındı

**Şubat 2021**

- Yeni gezinme çubuğu ve [dil değiştirme](../NavigateDoc/ChangeLanguageVersion.md)

**Ocak 2021**

- [Eylemler sekmesi](#screens-action-tab) - 'AAPS ekranları' sayfasında daha fazla ayrıntı
- [Build Your Own Dexcom App](#DexcomG6-if-using-g6-with-build-your-own-dexcom-app) ile Dexcom G6
- Libre akıllı okuyucu [pil seviyesi](#screens-sensor-level-battery)
- [Görevler](#objectives-objective3) - yeni sorular
- Diğer [yeni AAPS 2.8.0 işlevleri](#Releasenotes-version-2-8-0)

**Aralık 2020**

- [Libre 2](../CompatibleCgms/Libre2.md) - yamalı uygulama ABD sensörleriyle çalışmaz
- [OpenAPS'te kodla sabitlenmiş sınırlar](#Open-APS-features-overview-of-hard-coded-limits)
- Sony Smartwatch 3 için Google Play Hizmetleri'nin elle yüklenmesi

**Ekim 2020**

- Accu-Chek Combo - [yaz saati uygulaması için saat ayarı](#time-adjustment-daylight-savings-time-dst) güncellemesi
- Accu-Chek Insight - [mutlak değerleri yükleme](#Accu-Chek-Insight-Pump-settings-in-aaps) seçeneği
- Günlükler - [klasör konumu](../GettingHelp/AccessingLogFiles.md) hakkında daha fazla ayrıntı
- Omnipod Eros - durum güncellemesi
- [SMS komutları - saat senkronizasyonu](../RemoteFeatures/SMSCommands.md)

**Eylül 2020**

- Yeni AAPS sürüm 2.7 için büyük güncelleme
- Ayrıntılar için [sürüm notlarına](#Releasenotes-version-2-7-0) bakın

**Haziran 2020**

- Libre 2 - yamalı Libre Link uygulaması ve Bluetooth vericilerinin kullanımı hakkında daha fazla ayrıntı
- Libre 2 ile [saat dilimi değiştirerek seyahat](../DailyLifeWithAaps/TimezoneTraveling-DaylightSavingTime.md)

**Mayıs 2020**

- [Yayma bolus yalnızca Dana + Insight pompaları için](#Extended-Carbs-extended-bolus-and-switch-to-open-loop-dana-and-insight-pump-only)
- [Insight titreşimi devre dışı bırakma](#Accu-Chek-Insight-Pump-vibration) (yalnızca üretici yazılımı 3.x)
- Açık döngü modunda bildirim sayısını azaltmak için [minimum istek oranı](#Preferences-minimal-request-change)
- Yamalı Libre Link uygulaması - doğru yamalanıp yamalanmadığını kontrol etme
- [Tahmin çizgileri](#aaps-screens-prediction-lines) - daha fazla ayrıntı

**Nisan 2020**

- İnsülini geriye tarihleme (örneğin şırınga ile verilen)
- Android 6 desteği bir sonraki ana sürümde sonlandırılacak

**Mart 2020**

- [Android Studio 3.6.1 ile APK oluşturma](../SettingUpAaps/BuildingAaps.md)
- [Üretici yazılımı v3 olan DanaRS](../CompatiblePumps/DanaRS-Insulin-Pump.md) **şu anda AAPS ile kullanılamaz!**
- [Yayma bolus ve açık döngüye geçiş](#Extended-Carbs-extended-bolus-and-switch-to-open-loop-dana-and-insight-pump-only)
- [Android Studio 3.6.1 ile APK güncelleme](../Maintenance/UpdateToNewVersion.md)

**Şubat 2020**

- Otomasyon uyarıları
- [Otoduyarlılık](#Open-APS-features-autosens) - kısa açıklama
- Bakım portalı alternatifleri
- [Yayma bolus](#Extended-Carbs-extended-bolus-and-switch-to-open-loop-dana-and-insight-pump-only) özelliği - kapalı döngü devre dışı bırakılır
- Yeni [Yerel Profil eklentisi](../SettingUpAaps/ConfigBuilder.md)
- Örnek Kurulum - Dexcom G6 güncellemesi
- [Sürüm 2.6.0](#Releasenotes-version-2-6-0) - önemli yeni özellikler
- [Wear komplikasyonları](../WearOS/WearOsSmartwatch.md)

**Ocak 2020**

- Hatalı karbonhidrat girişleri için [elle karbonhidrat düzeltmesi](#screens-bolus-carbs)
- Dokümanları düzenlerken [resim boyutu](../SupportingAaps/HowToEditTheDocs.md)

**Aralık 2019**

- [Android Auto](../RemoteFeatures/AndroidAuto.md) - ekran görüntüleriyle kurulum
- [Accu-Chek Insight & OtoAyar](#Accu-Chek-Insight-Pump-settings-in-aaps) - kullanım için geçici çözüm
- [Glimp](#Config-Builder-bg-source) - 4.15.57 ve daha yeni sürümler desteklenir
- [Saat arayüzleri](../WearOS/WearOsSmartwatch.md) - büyük güncelleme, çok daha fazla ayrıntı
- [Saat arayüzü komplikasyonları](#Watchfaces-complications) - en sevdiğiniz saat arayüzünü AAPS verileriyle kullanın

**Kasım 2019**

- [Otomasyon - döngü devre dışı bırakıldığında devre dışı kalır](../DailyLifeWithAaps/Automations.md)
- [Dexcom G6 verici değiştirme güncellemesi](#xdrip-replace-transmitter)
- [Yayma bolus - döngüde neden çalışmaz](#Extended-Carbs-extended-bolus-and-switch-to-open-loop-dana-and-insight-pump-only)
- [SSS - spor](#FAQ-sports)
- [Ana ekran - grafikteki çizgiler](#aaps-screens-main-graph)
- [Insight - NS Client'ta mutlak değerleri devre dışı bırakma](#Accu-Chek-Insight-Pump-settings-in-aaps)
- [Medtronic pompa - olası çift girişler](../CompatiblePumps/MedtronicPump.md)
- [Yeni Freestyle Libre 2 eğitimi](../CompatibleCgms/Libre2.md)
- [Yüzde ile profil değişimi - örnek](../DailyLifeWithAaps/ProfileSwitch-ProfilePercentage.md)
- [SMS komutları güncellemesi](../RemoteFeatures/SMSCommands.md)
- [Android Studio'da Sorun Giderme](../GettingHelp/TroubleshootingAndroidStudio.md)
- [Sorun giderme - bağlantı koleksiyonu](../GettingHelp/GeneralTroubleshooting.md)
- Güncelleme - deneyimli kullanıcılar için hızlı gözden geçirme
- Dokümanlar - [düzenleme](#edit-the-docs-code-syntax) ve [çeviri](#translations-translation-of-the-documentation) güncellemesi.

**Ekim 2019**

- [AAPS sürüm 2.5](#Releasenotes-version-2-5-0) güncellemeleri (özellikle [güncelleme sayfasında](../Maintenance/UpdateToNewVersion.md))
- [Accu-Chek Insight - günlük seçenekleri](#Accu-Chek-Insight-Pump-settings-in-aaps)
- [AKRB hesaplaması ayrı sayfada](../DailyLifeWithAaps/CobCalculation.md)
- [AKRB - yanlış AKRB değerinin algılanması](#CobCalculation-detection-of-wrong-cob-values)
- [Dexcom G6'ya özel sorun giderme](#DexcomG6-troubleshooting-g6)
- [Görevler güncellemesi sürüm 2.5](../SettingUpAaps/CompletingTheObjectives.md)
- [Tercihler güncellemesi](../SettingUpAaps/Preferences.md)
- [SGLT-2 inhibitörleri - döngü kullanırken kullanmayın](#PreparingForAaps-no-sglt-2-inhibitors)
- [SMS Komutlarında Sorun Giderme](#SMSCommands-troubleshooting)
- [xDrip - G6 verici değiştirme güncellemesi](#xdrip-replace-transmitter)

**Eylül 2019**

- [Otomasyon](../DailyLifeWithAaps/Automations.md)
- [Bolus hesaplayıcısı](#AapsScreens-wrong-cob-detection) - yavaş karbonhidrat emilimi
- [Nightscout güvenliği](#Nightscout-security-considerations)
- [Profil zaman kaydırma](#ProfileSwitch-ProfilePercentage-time-shift-of-the-circadian-percentage-profile) (daha fazla ayrıntı)
- [Uzaktan İzleme](../RemoteFeatures/RemoteMonitoring.md)
- [Kapalı döngü sistemi nedir?](#Introduction-what-does-hybrid-closed-loop-mean)

**Ağustos 2019**

- Dexcom G6 yamalı uygulama bölgesi
- [Dexcom G6 yeni verici](#xdrip-connect-g6-transmitter-for-the-first-time) ("firefly" / 8G...)
- İhtiyacım olanlar neler? - yeni yapı & ek bilgiler
- Yeni yapı
```
