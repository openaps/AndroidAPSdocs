# AP550 İnsülin Pompası

_uAP 550S insülin pompası_

_Bu talimatlar, uAP 550S kullanıyorsanız AAPS'i ve pompanızı yapılandırmak içindir. Sürücü, pompa ile Bluetooth LE üzerinden iletişim kurar._

Pompa standart **AAA pillerle** çalışır.

(AP550-Insulin-Pump-pairing-pump)=
## Pompa eşleştirme

* AAPS ana ekranında sol üst köşedeki hamburger menüye basın ve **Config Builder**'a gidin.
* Pompa bölümünde **AP550**'yi seçin. ![AAPS AP550 Config Builder](../images/AP550/configureBuilder.jpg)
* AP550 genel bakış ekranı açılır. Şunu gösteren bağlantı kartına dokunun: **"İnsülin pompası bağlı değil"**. Alttaki **"Eşleştir"** düğmesine de basabilirsiniz.

  ![AAPS AP550 genel bakış, eşleştirilmemiş](../images/AP550/unbound.jpg)

* Eşleştirme sihirbazı başlar. Pompayı iki şekilde bulabilirsiniz:

  1. **Tara** — sihirbaz 15 saniye boyunca yakındaki pompaları tarar ve onları ad ve seri numarasıyla listeler (pompanın seri numarası arka etikettedir). Listede pompanıza dokunun.
  2. **QR kod** — "QR kod tarama"ya dokunun ve kamerayı **pompanın arkasındaki** QR koda tutun. QR kod, modeli ve seri numarasını içerir. AAPS daha sonra bu seri numarasına sahip pompayı bulana kadar tarar.

  ![AP550 eşleştirme sihirbazı, tarama](../images/AP550/pair.jpg)

* AAPS pompaya bağlanır ("Bluetooth bağlanıyor...").
* **Pompada gösterilen 6 haneli eşleştirme kodunu girin.** Kodu pompada da onaylamanız gerekir. Bu, normal bir Bluetooth eşleştirmesi gibi çalışır, örneğin telefon ile araç ses sistemi arasında. ![AP550 eşleştirme kodunu girme](../images/AP550/Enter_pairing_code.jpg)
* Kod yanlışsa bir kez daha deneyebilirsiniz. İkinci yanlış koddan sonra bağlantı kopar ve tarama adımından yeniden başlarsınız.
* Eşleştirme başarılı olduğunda "Pompa eşleştirmesi başarılı" mesajını görürsünüz. Genel bakış ekranına dönmek için Tamam'a basın.

## Pompayı kullanma

Pompadaki menüye girmek için varsayılan şifre **211**'dir.


### Pompanın kilidini açma

1. Ekranı uyandırmak için **ekrandaki daireye iki kez dokunun**.
2. **Kilit açma düğmesine** dokunun.
3. Kilidi açmak için **yukarı kaydırın**. ![AP550 pompanın kilidini açma](../images/AP550/unlock_the_pump.jpg)

### Pompa düğmeleri

Aşağıdaki tablo, AP550 pompasındaki yaygın düğmeleri ve her birinin ne yaptığını listeler. Tek bir ekran görüntüsü aynı anda birkaç düğme gösterebilir; bu durumda görüntü birden fazla satıra yayılır ve her düğmenin kendi açıklama satırı olur.

<table>
  <tr>
    <th>Düğme</th>
    <th>Description</th>
  </tr>

  <!-- Group 1: one screenshot containing 4 buttons -->
  <tr>
    <td rowspan="4"><img src="../images/AP550/page-1.jpg" alt="düğmeler"></td>
    <td>1: Stop pump Injection (pompa enjeksiyonunu durdur)</td>
  </tr>
  <tr><td>2: bolus</td></tr>
  <tr><td>3: basal (bazal)</td></tr>
  <tr><td>4: Change the infusion set (infüzyon setini değiştir)</td></tr>

  <!-- Group 2: one screenshot containing 2 buttons -->
  <tr>
    <td rowspan="3"><img src="../images/AP550/page-2.jpg" alt="düğmeler"></td>
    <td>1: Settings (ayarlar)</td>
  </tr>
  <tr><td>2: History (geçmiş)</td></tr>
  <tr><td>3: Device Info (cihaz bilgisi)</td></tr>

  <tr>
    <td rowspan="2"><img src="../images/AP550/page-1-3.jpg" alt="bazal menüsü"></td>
    <td>1: Normal Basal Rate (normal bazal oranı)</td>
  </tr>
  <tr><td>2: Temporary Basal Rate (geçici bazal oranı)</td></tr>

  <tr>
    <td rowspan="2"><img src="../images/AP550/page-1-3-2.jpg" alt="düğmeler"></td>
    <td>1: Geçici bazal oranını yüzde olarak ayarlayın.</td>
  </tr>
  <tr><td>2: Geçici bazal oranını oran (Ü/sa) olarak ayarlayın.</td></tr>

  <tr>
    <td rowspan="2"><img src="../images/AP550/page-1-2.jpg" alt="düğmeler"></td>
    <td>1: Manual Bolus (manuel bolus)</td>
  </tr>
  <tr><td>2: Preset Bolus (önceden ayarlı bolus)</td></tr>

  <tr>
    <td rowspan="4"><img src="../images/AP550/page-2-1.jpg" alt="düğmeler"></td>
    <td>1: Alarm</td>
  </tr>
  <tr><td>2: Time (saat)</td></tr>
  <tr><td>3: Infusion (infüzyon)</td></tr>
  <tr><td>4: Wireless (kablosuz)</td></tr>

  <tr>
    <td rowspan="4"><img src="../images/AP550/page-2-1-3.jpg" alt="düğmeler"></td>
    <td>1: Bolus Settings (bolus ayarları)</td>
  </tr>
  <tr><td>2: Low Reservoir Threshold (düşük rezervuar eşiği)</td></tr>
  <tr><td>3: Max basal (maksimum bazal)</td></tr>
  <tr><td>4: Max bolus (maksimum bolus)</td></tr>

</table>

### Rezervuarı ve infüzyon setini değiştirme

Ana menüdeki **Change the infusion set** (infüzyon setini değiştir) düğmesi, iletim hattının açılması gereken her durumda kullanılır. İki durum vardır:

* rezervuardaki insülin bitmiştir ve rezervuar yenisiyle değiştirilmelidir:

  ![AP550 rezervuar değiştirme, adım 1 - 3](../images/AP550/rewind_change_reservoir_1.jpg)

  ![AP550 rezervuar değiştirme, adım 4 - 6](../images/AP550/rewind_change_reservoir_2.jpg)

  ![AP550 rezervuar değiştirme, adım 7 - 9](../images/AP550/rewind_change_reservoir_3.jpg)

  ![AP550 rezervuar değiştirme, adım 10 - 12](../images/AP550/rewind_change_reservoir_4.jpg)

  ![AP550 rezervuar değiştirme, adım 13 ve 14](../images/AP550/rewind_change_reservoir_5.jpg)

* infüzyon seti (hortum ve kanül) değiştirilmelidir:

  ![AP550 yalnızca doldurma, adım 1 - 3](../images/AP550/prime_only_1.jpg)

  ![AP550 yalnızca doldurma, adım 4 - 6](../images/AP550/prime_only_2.jpg)

  ![AP550 yalnızca doldurma, adım 7 - 9](../images/AP550/prime_only_3.jpg)

  ![AP550 yalnızca doldurma, adım 10 - 12](../images/AP550/prime_only_4.jpg)


### Pompa alarmları

Dikkatinizi gerektiren bir durum olduğunda pompa bir alarm ekranı gösterir. Aşağıdaki resim, alarmları pompada göründükleri şekilde, basabileceğiniz düğmelerle birlikte gösterir. Her alarm tabloda açıklanmıştır.


<table>
  <tr>
    <th>Alarm</th>
    <th>Anlamı / ne yapmalı</th>
  </tr>
  <tr>
    <td rowspan="9"><img src="../images/AP550/alarm.jpg" alt="pompa alarmları"></td>
    <td><strong>H1 Pump battery empty</strong> (pompa pili boş) — AAA piller bitmiştir. Pilleri hemen değiştirin.</td>
  </tr>
  <tr><td><strong>H2 Abnormal pump motor</strong> (pompa motoru arızalı) — pompa bir motor arızası algıladı. Pompayı kullanmayı bırakın ve tedarikçinize başvurun.</td></tr>
  <tr><td><strong>H3 Insulin depleted</strong> (insülin bitti) — insülin bitti. İletim tamamlanamıyor.</td></tr>
  <tr><td><strong>H4 Occlusion</strong> (tıkanma) — hortum veya kanül tıkalı. İnfüzyon setini kontrol edin ve gerekirse değiştirin.</td></tr>
  <tr><td><strong>L1 Reservoir empty</strong> (rezervuar boş) — rezervuar algılanmadı.</td></tr>
  <tr><td><strong>L2 Pipeline detachment</strong> (hortum ayrıldı) — hortum yerinden çıktı. İnfüzyon setini yeniden takın veya değiştirin.</td></tr>
  <tr><td><strong>L3 Low battery</strong> (pil zayıf) — piller neredeyse bitti. Pilleri yakında değiştirin.</td></tr>
  <tr><td><strong>L4 Insufficient insulin</strong> (yetersiz insülin) — kalan insülin alarm eşiğinin altında.</td></tr>
</table>

### Pompa uyarı mesajları

Pompa alarmların yanı sıra **uyarı mesajları** da gösterir: bunlar bir işlemi onaylamanızı isteyen veya pompanın durumu hakkında bilgi veren kısa ekranlardır. Aşağıdaki tablo her uyarı ekranını gösterir ve ne anlama geldiğini açıklar.


<table>
  <tr>
    <th>Uyarı mesajı</th><th>Anlamı</th>
    <th>Uyarı mesajı</th><th>Anlamı</th>
    <th>Uyarı mesajı</th><th>Anlamı</th>
  </tr>

  <!-- Row 1: prompts 1–3 -->
  <tr>
    <td><img src="../images/AP550/prompt-01.jpg" width="140" alt="uyarı mesajı 1"></td>
    <td>Cihaz çok uzun süre kapalı kaldı. Lütfen saati yeniden ayarlayın.</td>
    <td><img src="../images/AP550/prompt-02.jpg" width="140" alt="uyarı mesajı 2"></td>
    <td>Değer maksimumu aşıyor. Lütfen yeniden girin.</td>
    <td><img src="../images/AP550/prompt-03.jpg" width="140" alt="uyarı mesajı 3"></td>
    <td>** dakika önce ** Ü verildi.</td>
  </tr>

  <!-- Row 2: prompts 4–6 -->
  <tr>
    <td><img src="../images/AP550/prompt-04.jpg" width="140" alt="uyarı mesajı 4"></td>
    <td>Bu bolus için en fazla ** Ü verilebilir.</td>
    <td><img src="../images/AP550/prompt-05.jpg" width="140" alt="uyarı mesajı 5"></td>
    <td>4 saatlik bolus sınırına ulaşıldı: ** Ü.</td>
    <td><img src="../images/AP550/prompt-06.jpg" width="140" alt="uyarı mesajı 6"></td>
    <td>Günlük bolus sınırına ulaşıldı: ** Ü.</td>
  </tr>

  <!-- Row 3: prompts 7–9 -->
  <tr>
    <td><img src="../images/AP550/prompt-07.jpg" width="140" alt="uyarı mesajı 7"></td>
    <td>Bolus iptal edildi. Lütfen kaydı kontrol edin.</td>
    <td><img src="../images/AP550/prompt-08.jpg" width="140" alt="uyarı mesajı 8"></td>
    <td>Mevcut alarm durumunda infüzyona devam edilemez.</td>
    <td><img src="../images/AP550/prompt-09.jpg" width="140" alt="uyarı mesajı 9"></td>
    <td>Bolus devam ediyor. İnfüzyon setini değiştirmeye izin verilmiyor.</td>
  </tr>

  <!-- Row 4: prompts 10–12 -->
  <tr>
    <td><img src="../images/AP550/prompt-10.jpg" width="140" alt="uyarı mesajı 10"></td>
    <td>Geçici bazal oranı devam ediyor. İnfüzyon setini değiştirmeye izin verilmiyor.</td>
    <td><img src="../images/AP550/prompt-11.jpg" width="140" alt="uyarı mesajı 11"></td>
    <td>Bolus devam ediyor. Düzenlemeye izin verilmiyor.</td>
    <td><img src="../images/AP550/prompt-12.jpg" width="140" alt="uyarı mesajı 12"></td>
    <td>Geçici bazal oranı devam ediyor. Düzenlemeye izin verilmiyor.</td>
  </tr>

  <!-- Row 5: prompts 13–15 -->
  <tr>
    <td><img src="../images/AP550/prompt-13.jpg" width="140" alt="uyarı mesajı 13"></td>
    <td>Doz 0. Ayarlanamıyor.</td>
    <td><img src="../images/AP550/prompt-14.jpg" width="140" alt="uyarı mesajı 14"></td>
    <td>İnfüzyon duraklatıldı. İnfüzyona devam etmek için lütfen ana ekrana gidin.</td>
    <td><img src="../images/AP550/prompt-15.jpg" width="140" alt="uyarı mesajı 15"></td>
    <td>Tüm infüzyonlar duraklatıldı. Düzenlemeye izin verilmiyor.</td>
  </tr>

  <!-- Row 6: prompts 16–18 -->
  <tr>
    <td><img src="../images/AP550/prompt-16.jpg" width="140" alt="uyarı mesajı 16"></td>
    <td>Yeni bir pil değil.</td>
    <td><img src="../images/AP550/prompt-17.jpg" width="140" alt="uyarı mesajı 17"></td>
    <td>Lütfen pili değiştirin.</td>
    <td><img src="../images/AP550/prompt-18.jpg" width="140" alt="uyarı mesajı 18"></td>
    <td>Lütfen saati yeniden ayarlayın.</td>
  </tr>

  <!-- Row 7: prompts 19–21 -->
  <tr>
    <td><img src="../images/AP550/prompt-19.jpg" width="140" alt="uyarı mesajı 19"></td>
    <td>Lütfen insülin pompası parametrelerini yeniden ayarlayın.</td>
    <td><img src="../images/AP550/prompt-20.jpg" width="140" alt="uyarı mesajı 20"></td>
    <td>Tamamlanmamış bir işlem var.</td>
  </tr>
</table>

## Genel bakış ekranı

AP550 genel bakış ekranı pompanın durumunu gösterir:

* Üstte bağlantı kartı: **bağlanmak** veya **bağlantıyı kesmek** için ona dokunun.
* Bilgi satırları: seri numarası, pil, son bağlantı, günlük ünite, rezervuar, temel bazal oranı, bazal adımı, bolus adımı, aygıt yazılımı, maksimum bolus, maksimum bazal.
* **Pompa geçmişi** — boluslar, geçici bazallar, alarmlar, dolumlar ve daha fazlası. Bu geçmiş doğrudan pompadan gelir ve telefonda kalır.
* **Pompa enjeksiyonunu durdur / Pompa enjeksiyonuna devam et** — pompayı askıya alır veya pompaya devam ettirir. AAPS önce onaylamanızı ister.
* **Bağlantı durumu** — geçmiş bağlanma ve bağlantı kesme olaylarının listesi.
* **Pompa sesini aç/kapat** — pompanın sesini kapatır veya açar. AAPS önce onaylamanızı ister.

## Ayarlar

Pompa ayarlarını Config Builder üzerinden açın (AP550'nin yanındaki dişli simgesi):

* **Bazalı yüzde olarak göster** — pompa yüzde olarak geçici bazal kullanır (%10 – %300). Bu açık olduğunda AAPS, geçici bazalları Ü/sa yerine yüzde olarak gönderir ve gösterir.
* **Hipoglisemi riski uyarısı** — yakın gelecekte düşük kan şekeri olasıysa pompa uyarır. AAPS riski günde bir kez ve her bolustan sonra kontrol eder.
* **Eşleşmeyi Kaldır** — pompayı unutur.

## Bolus sınırları

Pompa ve sürücü, verilebilecek insülin miktarını sınırlar:

* Maksimum tek bolus — pompada ayarlanır.
* **4 saatlik toplam bolus sınırı** — pompa maksimum bolusunun 2 katı.
* **Günlük toplam bolus sınırı** — pompa maksimum bolusunun 4 katı.

AAPS, bu sınırlardan birini aşacak bir bolusu engeller.

## Hatalar ve alarmlar

### İnsülin iletimi sırasındaki hatalar

Bir bolus devam ederken bağlantı koparsa (örneğin telefondan uzaklaşırsanız), AAPS pompa ile iletişimin kesildiğini bildiren bir mesaj gösterir ve **gerçekte ne kadar bolus verildiğini pompada kontrol etmenizi** ister. Gerçek miktar bir sonraki bağlantıda pompadan okunur.

### İletim hata kodları

Bir iletim başarısız olduğunda pompa bir kod bildirir. En önemlileri:

| Kod | Anlamı                                                            |
| --- | ----------------------------------------------------------------- |
| 01  | Enjeksiyon elle duraklatıldı                                      |
| 03  | Pompa motoru arızalı                                              |
| 04  | Pompa pili boş                                                    |
| 05  | Günlük doz sınırına ulaşıldı                                      |
| 06  | Tıkanma (pompa hortumu tıkalı)                                    |
| 07  | Rezervuar boş                                                     |
| 08  | Hortum ayrıldı                                                    |
| 09  | Bolus pompa maksimumunun üzerinde                                 |
| 10  | Pil zayıf — veya pompada zaten bir bolus / geçici bazal çalışıyor |
| 12  | İletişim hatası, lütfen pompayı yeniden bağlayın                  |

### Bağlantı problemleri

AAPS pompaya ulaşmaya çalışırken birkaç dakikada bir size hatırlatır:

1. Lütfen pompanın bulunabilir mesafede olduğunu onaylayın.
2. Lütfen pompanın ve telefonun Bluetooth'unun açık olduğunu onaylayın.

AAPS 10 dakikadan uzun süre kan şekeri verisi almazsa bir bildirim gösterir ("AAPS kan şekeri verisi kayboldu"), böylece bağlantıyı kontrol edebilirsiniz.

### Bazal profil uyuşmazlığı

Pompadaki bazal profil AAPS'teki profille eşleşmiyorsa, pompa kendi oranını bildirir (örneğin "pompa bazal oranı: 0,80 Ü/sa, lütfen profili yeniden ayarlayın"). Profilinizi AAPS'ten yeniden gönderin.

## Eşleşmeyi kaldırma ve telefon değiştirme

* **Eşleşmeyi Kaldır** — pompa ayarlarında "Eşleşmeyi Kaldır"a basın ve onaylayın. Sürücü, pompanın adresini ve seri numarasını unutur. Pompa, Android Bluetooth ayarlarında eşleşmiş olarak kalır; isterseniz onu orada da kaldırabilirsiniz.
* **Farklı bir pompa eşleştirme** — eşleştirme sihirbazını yeniden başlatmanız yeterlidir. Yeni bir pompayı eşleştirmek eski kaydın yerini alır ve eski pompanın geçmişi birleştirilmez.
* **Telefon değiştirme** — eski telefonda eşleşmeyi kaldırın (veya yalnızca yeniden eşleştirin), ardından eski telefonda [ayarları dışa aktarın](../Maintenance/ExportImportSettings.md), yeni telefona AAPS'i kurun ve [ayarları içe aktarın](../Maintenance/ExportImportSettings.md). Bağlantı geri gelmezse, pompayı [yukarıda](#AP550-Insulin-Pump-pairing-pump) anlatıldığı gibi yeniden eşleştirin.

## AP550 ile saat dilimleri arasında seyahat

AP550, 24 saati aşan saat değişikliklerini desteklemez. Saat dilimleri arasında seyahat ederseniz, telefon saati değiştikten sonraki ilk bağlantıda AAPS pompanın saatini günceller. Fark 24 saatten fazlaysa, AAPS sizden önce telefondaki ve pompadaki saati kontrol etmenizi ister.

Pompadaki saat kaymalarının pompa geçmişinde yanlış bazal kayıtlarına yol açabileceğini unutmayın. Ayrıca bkz. [Pompalarla saat dilimleri arasında seyahat](#timezone-traveling-with-pumps).