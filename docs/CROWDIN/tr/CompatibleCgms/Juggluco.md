# Juggluco ayarları

Juggluco; BYODA, xDrip vb. uygulamalara alternatif bir uygulamadır. Sensörünüzdeki **KŞ** verilerini Bluetooth ile okur ve bu veriler **AAPS**'e gönderilir.

Juggluco aşağıdaki sensörlerle kullanılabilir:

- FreeStyle Libre: 2, 2+, 3 ve 3+
- Dexcom: G7 ve ONE+
- Accu-Chek: SmartGuide
- CareSens: Air
- Sibionics: GS1Sb, GS2 ve GS3
- Linx / Lumiflex / Aidex X

Dexcom G6, ilk Dexcom ONE ve Medtronic sensörleri Juggluco'nun uyumlu sensörler listesinde yoktur.

Henüz kurmadıysanız [Juggluco](https://www.juggluco.nl/Juggluco/download.html)'yu indirin.

Sensörünüzü Juggluco'ya bağlamak için [talimatları](https://www.juggluco.nl/Jugglucohelp/introhelp.html) izleyin.

Juggluco'yu **AAPS**'e bağlamanın 2 yolu vardır

1. Juggluco > **AAPS** - Juggluco'da xDrip broadcast seçeneğini açın. Bu özelliğin adına rağmen, bu ayar **KŞ** verilerinin xDrip+ uygulamasına değil **AAPS**'e aktarılmasını sağlar
2. Juggluco > xDrip > **AAPS** - ‘patched libre’ seçeneğini açın (G7 gibi başka sensörler için de kullanılabilir). Bu özelliğin avantajı şudur: Libre sensörlerinde bir dakikalık ölçümlerin ortalaması alınır ve bunlar yumuşatılarak beş dakikalık ölçümlere dönüştürülür.

## Tüm CGM sistemleri için temel ayarlar

### Nightscout yükleyiciyi kapatın

Başka bir uygulamanın **KŞ** verilerini (kan şekeri ve tedaviler) Nightscout'a yüklemesinden KAÇININ.

Verilerin iki kez yüklenmesini önlemek için Juggluco'da Nightscout'a etkin olan tüm yükleyicileri kapatın.

![Nightscout yüklemesini kapatma](../images/juggluco/DisableNightscoutUpload.png)

(juggluco-to-aaps)=

## Juggluco'dan AAPS'e

Juggluco **KŞ** verilerini doğrudan **AAPS**'e gönderebilir. [Güvenilir bir sensör](#GettingStarted-TrustedBGSource) kullanıyorsanız ve kapalı döngü kullanmak istiyorsanız bu, **AAPS**'te **SMB'lere** her zaman izin verir.

Libre 2/2+/3/3+ sensörü kullanırken dakikalık ölçümler **AAPS**'e gönderilir, ancak **AAPS**'te dakikalık hesaplamaları tetiklemez.

Juggluco'da xDrip broadcast seçeneğini açın (Patched Libre seçeneğini açmayın), **AAPS** paket bilgisini onaylayın ve kaydedin. **AAPS**'te ‘Konfigürasyon’ altında xDrip **KŞ** veri kaynağını seçin.

**AAPS**'te, **AAPS'in** ‘Konfigürasyon’ bölümünde yeterli [yumuşatma](./SmoothingBloodGlucoseData.md) uygulayın.

![Juggluco'dan AAPS'e](../images/juggluco/Juggluco-AAPS.png)

(juggluco-to-xdrip)=

## Juggluco'dan xDrip'e

Juggluco **KŞ** verilerini **xDrip**'e gönderebilir, xDrip de bu verileri **AAPS**'e gönderir.

Juggluco'da Patched Libre seçeneğini açın (xDrip broadcast seçeneğini açmayın), dexdrip paket bilgisini onaylayın ve kaydedin. **AAPS**'te xDrip KŞ veri kaynağını seçin.

Gerekirse **AAPS**'te yeterli [yumuşatma](./SmoothingBloodGlucoseData.md) uygulayın. Libre 2/2+/3/3+ sensörü kullanırken xDrip dakikalık ölçümlerin ortalamasını alır ve değerleri 5 dakikalık ölçümler olarak yumuşatır, [buraya bakın](#libre2-value-smoothing-raw-values).

![Juggluco'dan xDrip'e](../images/juggluco/Juggluco-xDrip+.png)
