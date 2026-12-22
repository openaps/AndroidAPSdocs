# Uyumlu CGM'ler

Bu bölüm, **AAPS** ile uyumlu tüm **CGM/FGM**'lere kısa bir genel bakış sunar.

*İpucu*: Glikoz verilerinizi xDrip uygulamasında görebiliyorsanız, **AAPS**'te **KŞ** kaynağı olarak xDrip'i seçebilirsiniz.

<!-- List of hidden pages to avoid overcrowding the table of contents -->

```{toctree}
:hidden:

../CompatibleCgms/GeneralCGMRecommendation.md
../CompatibleCgms/SmoothingBloodGlucoseData.md
../CompatibleCgms/xDrip.md
../CompatibleCgms/CgmNightscoutUpload.md
../CompatibleCgms/DexcomG6.md
../CompatibleCgms/DexcomG7.md
../CompatibleCgms/Juggluco.md
../CompatibleCgms/Libre1.md
../CompatibleCgms/Libre2.md
../CompatibleCgms/Libre2MinimalL00per.md
../CompatibleCgms/Libre3.md
../CompatibleCgms/Eversense.md
../CompatibleCgms/MM640g.md
../CompatibleCgms/PocTech.md
../CompatibleCgms/OttaiM8.md
../CompatibleCgms/SyaiTagX1.md
../CompatibleCgms/Instara.md
../CompatibleCgms/Caresens.md
```

* [Genel öneriler](../CompatibleCgms/GeneralCGMRecommendation.md)
* [Data Smoothing](../CompatibleCgms/SmoothingBloodGlucoseData.md)
* [xDrip ayarları](../CompatibleCgms/xDrip.md)
* [KŞ kaynağı olarak Nightscout](../CompatibleCgms/CgmNightscoutUpload.md): Nightscout'u kapalı döngü insülin iletimi için KŞ kaynağı olarak kullanmak mümkündür. Ancak bu yöntem sabit bir mobil veri veya Wi-Fi bağlantısına bağlı olduğu için **önerilmez**. Bu, **CGM** verilerinizin **AAPS**'e yalnızca Nightscout sitenize çevrimiçi bağlantınız olduğunda ulaşacağı anlamına gelir. Daha güvenilir bir kurulum için, alıcıdan **AAPS**'e yerel yayın yapan bir CGM kullanmak (aşağıda listelenenler gibi) çok daha iyi bir seçenektir.

| CGM                                                                                                | Kullanılabilen [KŞ kaynakları](#Config-Builder-bg-source)                                                                                    |
| -------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------- |
| [Dexcom G7](../CompatibleCgms/DexcomG7.md)                                                         | BYODA, [xDrip](../CompatibleCgms/xDrip.md), [Juggluco](../CompatibleCgms/Juggluco.md) veya [Bildirim okuyucu](#DexcomG7-notification-reader) |
| [Dexcom ONE+](../CompatibleCgms/DexcomG7.md)                                                       | [xDrip](../CompatibleCgms/xDrip.md), [Juggluco](../CompatibleCgms/Juggluco.md) veya [Bildirim okuyucu](#DexcomG7-notification-reader)        |
| [Dexcom Stelo](../CompatibleCgms/DexcomG7.md)                                                      | [xDrip](../CompatibleCgms/xDrip.md) veya [Bildirim okuyucu](#DexcomG7-notification-reader)                                                   |
| [Dexcom G6](../CompatibleCgms/DexcomG6.md)                                                         | BYODA, [xDrip](../CompatibleCgms/xDrip.md) veya [Bildirim okuyucu](#DexcomG6-notification-reader)                                            |
| [Dexcom ONE](../CompatibleCgms/DexcomG6.md)                                                        | [xDrip](../CompatibleCgms/xDrip.md) veya [Bildirim okuyucu](#DexcomG6-notification-reader)                                                   |
| [Libre 3/3+](../CompatibleCgms/Libre3.md)                                                          | [Juggluco](../CompatibleCgms/Juggluco.md) (xDrip ile veya xDrip olmadan)                                                                     |
| [Libre 2/2+](../CompatibleCgms/Libre2.md)                                                          | [xDrip](../CompatibleCgms/xDrip.md) (yalnızca AB) veya [Juggluco](../CompatibleCgms/Juggluco.md) (xDrip ile veya xDrip olmadan)              |
| [Libre 1](../CompatibleCgms/Libre1.md)                                                             | [xDrip](../CompatibleCgms/xDrip.md) (Diabox değerlerini xDrip kaynağı üzerinden gönderir), Glimp veya Tomato (MiaoMiao). Verici gerekli mi   |
| [Eversense](../CompatibleCgms/Eversense.md)                                                        | [xDrip](../CompatibleCgms/xDrip.md), ESEL/Eversense yamalı uygulaması veya Bildirim okuyucu                                                  |
| [Enlite (MM640G/MM630G)](../CompatibleCgms/MM640g.md)                                              | [xDrip](../CompatibleCgms/xDrip.md) veya MM640g + 600SeriesAndroidUploader uygulaması                                                        |
| [PocTech](../CompatibleCgms/PocTech.md)                                                            | PocTech uygulaması                                                                                                                           |
| Glunovo                                                                                            | Glunovo uygulaması                                                                                                                           |
| Intelligo                                                                                          | Intelligo uygulaması                                                                                                                         |
| [Ottai](../CompatibleCgms/OttaiM8.md), [Syai](../CompatibleCgms/SyaiTagX1.md)                      | Syai/Ottai (Ottai veya Syai Tag uygulamasıyla)                                                                                               |
| Sibionics CGM                                                                                      | [Juggluco](../CompatibleCgms/Juggluco.md) veya SI App (yamalı SI App veya Sibionics uygulamasıyla)                                           |
| Sinocare                                                                                           | Sino App (yamalı Sino App ile)                                                                                                               |
| MicroTech (Aidex, LinX, LinX Vista, Equil G. Smart 2, Diaexpert 2)                                 | MicroTech CGM uygulaması                                                                                                                     |
| [Instara](../CompatibleCgms/Instara.md)                                                            | Instara (Instara uygulamasıyla)                                                                                                              |
| [Caresens](../CompatibleCgms/Caresens.md), Simplera, iCan, LinX, SmartGuide                        | xDrip Companion App veya [Juggluco](../CompatibleCgms/Juggluco.md)                                                                           |
| Resmi uygulaması glikoz değerini bir bildirimde gösteren her CGM (Dexcom, Medtronic, Eversense, …) | Bildirim okuyucu                                                                                                                             |

(GettingStarted-TrustedBGSource)=

## Güvenilir KŞ veri kaynakları

Ticari hibrit kapalı döngü sistemleri için resmi onay almış **CGM**'ler güvenilir **KŞ** veri kaynakları olarak kabul edilir.

**AAPS**'in bunları doğru tanıyabilmesi için **KŞ** değerlerini gönderen uygulamanın sensör bilgisini de iletebilmesi gerekir.

Güvenilir veri kaynakları her zaman **SMB** verilmesine izin verir.

**AAPS**, hangi **KŞ** kaynağından gelmiş olursa olsun, aldığı en son **KŞ** ölçümünde adı geçen sensörü kontrol eder. **KŞ** kaynağınızı değiştirdikten sonra **SMB** "her zaman" ayarları ancak yeni kaynaktan ilk ölçüm geldiğinde görünür.

| Sensor          |                                                                                CGM uygulaması                                                                                |
| --------------- |:----------------------------------------------------------------------------------------------------------------------------------------------------------------------------:|
| Dexcom G6       |                             BYODA, xDrip (**Direct, Native**), <br/>Dexcom uygulaması ([Bildirim okuyucu](#DexcomG6-notification-reader))                              |
| Dexcom G7       | BYODA, xDrip (**Direct, Native**), <br/>Juggluco (xDrip olmadan **xDrip broadcast**), <br/>Dexcom uygulaması ([Bildirim okuyucu](#DexcomG7-notification-reader)) |
| Dexcom ONE+     |    xDrip (**Direct, Native**), <br/>Juggluco (xDrip olmadan **xDrip broadcast**), <br/>Dexcom uygulaması ([Bildirim okuyucu](#DexcomG7-notification-reader))     |
| Dexcom ONE      |                                 xDrip (**Direct, Native**), <br/>Dexcom uygulaması ([Bildirim okuyucu](#DexcomG6-notification-reader))                                 |
| Dexcom Stelo    |                                 xDrip (**Direct, Native**), <br/>Dexcom uygulaması ([Bildirim okuyucu](#DexcomG7-notification-reader))                                 |
| Libre 2/2+ (AB) |                                    xDrip (OOP2), <br/>Juggluco (xDrip olmadan **xDrip broadcast** veya xDrip ile **Patched Libre**)                                    |
| Libre 2/2+/3/3+ |                                                Juggluco (xDrip olmadan **xDrip broadcast** veya xDrip ile **Patched Libre**)                                                 |
| Syai, Ottai     |                    Syai veya Ottai uygulaması (**Syai/Ottai** kaynağı veya **Bildirim okuyucu**), <br/>Juggluco (xDrip olmadan **xDrip broadcast**)                    |

**Not: xDrip Companion uygulamaları, Medtronic, Eversense ve diğer tüm sensörler güvenilir veri kaynağı değildir.**

```{admonition} Online BG sources are not recommended for closed looping
:class: warning
İnternet bağlantısı gerektiren bazı kaynaklar da güvenilir olabilir:
- xDrip **Dexcom Share follower** (herhangi bir Dexcom sensörü)
- yükleyici yukarıdaki sensörlerden birini bildirdiğinde **Nightscout** KŞ kaynağı (**AAPSClient** veya Nightscout sitenizi takip eden **AAPS**)

Bu kaynaklar kapalı döngü için **önerilmez**. Telefonunuzun veya CGM yükleyicisinin bağlantısı kesildiğinde **AAPS** hiç **KŞ** ölçümü almaz ve döngü çalışamaz. Ölçümler ayrıca bulut hizmetinin gecikmesi nedeniyle geç gelir. Mümkün olduğunda ölçümlerini telefonda doğrudan **AAPS**'e gönderen bir CGM uygulaması kullanın (yukarıdaki tabloda listelendiği gibi).

Diğer takipçi modları (xDrip Nightscout veya Web follower, CareLink follower, Juggluco Nightscout) hiçbir zaman güvenilir değildir.
```
