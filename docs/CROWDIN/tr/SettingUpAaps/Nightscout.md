# Nightscout

(Nightscout-security-considerations)=

## Güvenlik Hususları

Nightscout, **AAPS**'in raporlama ve izleme sunucusudur: **AAPS** verilerinizi buraya yükler, siz veya bakım verenleriniz de bu verilere Nightscout web sitesinden veya takipçi uygulamalarından bakarsınız. Nightscout tıbbi verilerinizi, profillerinizi ve tedavilerinizi içerir. Bu yüzden Nightscout web sitenizi güvenli hale getirmeyi düşünmeniz önemlidir.

**AAPS** 4'te uzaktan kontrol Nightscout web sitesi üzerinden yapılmaz. Treatments or targets typed directly into Nightscout are **not applied** by **AAPS** (see [What the master takes from Nightscout](#client-master-control-hardened-mode)). Uzaktan komutlar bunun yerine eşleştirilmiş bir **AAPSClient**'tan gelir — bkz. [Ana birim ↔ İstemci kontrolü](#client-master-control).

Nightscout'u AAPS KŞ veri kaynağınız olarak kullanıyorsanız son derece dikkatli olun.

### Nightscout ayarları

[Kimlik doğrulama rollerini](https://nightscout.github.io/nightscout/security) kullanarak Nightscout sitenize genel erişimi engelleyebilirsiniz: URL'nizi yalnızca `readable` belirteciyle paylaşın, asla `admin` belirteciyle paylaşmayın.

Nightscout `API_SECRET`, sitenizin ana parolasıdır: bunu herkesle paylaşmayın.

(Nightscout-aaps-settings)=

### AAPS settings

From **AAPS** 4.0.2 there are no settings for what **AAPS** sends to Nightscout or takes from it:

* **AAPS** uploads all its data to Nightscout, BG included. If Nightscout is your BG source, the BG is not uploaded again.
* **AAPS** takes from Nightscout only BG (when Nightscout is your BG source), the food list, and the data of a **Full sync** (only what an **AAPS** master wrote). Profile changes, treatments and temp targets entered in Nightscout are not used.

See [What the master takes from Nightscout](#client-master-control-hardened-mode) for the details.

### Diğer güvenlik ayarları

Telefonunuzu [önce güvenlik](#preparing-safety-first) bölümünde anlatıldığı gibi güncel tutun.

(Nightscout-manual-nightscout-setup)=

## Manuel Nightscout kurulumu

Zaten bir Nightscout siteniz olduğu varsayılır. Yoksa, kurulumla ilgili tüm talimatlar için [Nightscout](http://nightscout.github.io/nightscout/new_user/) sayfasını ziyaret edin. Aşağıdaki talimatlar, Nightscout sitenize ayrıca eklemeniz gereken ayarlardır. Nightscout sitenizin sürümü en az 15.0.9 olmalıdır (**AAPS** 4.0.2 ve daha yenisi için). Bu yüzden lütfen [en son sürümü](https://nightscout.github.io/update/update/#updating-your-site-to-the-latest-version) kullandığınızı kontrol edin, aksi takdirde AAPS uygulamanızda bir hata mesajı alırsınız.

* [Değişkenlerinizi düzenleyin](https://nightscout.github.io/nightscout/setup_variables/#nightscout-configuration)

* Değişkenleri aşağıdaki gibi ekleyin veya düzenleyin:
  
  * `ENABLE` = `careportal boluscalc food bwp cage sage iage iob cob basal dbsize pushover pump openaps`
  * `DEVICESTATUS_ADVANCED` = `true`
  * `SHOW_FORECAST` = `openaps`
  * `PUMP_FIELDS` = `reservoir battery clock`
  * [Pompayı izlemek](https://github.com/nightscout/cgm-remote-monitor#pump-pump-monitoring) için çeşitli alarmlar ayarlanabilir, özellikle pil yüzdesi önerilir: 
    * `PUMP_WARN_BATT_P` = `51`
    * `PUMP_URGENT_BATT_P` = `26` 

* Değişiklikleri kaydedin. Nightscout siteniz artık bilgi kutucuklarını (pills) gösterebilmelidir. Bunları `SHOW_PLUGINS` içine ekleyerek varsayılan olarak gösterilmelerini sağlayabilirsiniz.
  
  * `SHOW_PLUGINS` = `careportal boluscalc food bwp cage sage iage iob cob basal dbsize pushover pump openaps`
  
  ![Nightscout bilgi kutucukları (pills)](../images/nightscout1.png)

## Ücretli SaaS (Hizmet Olarak Yazılım) olarak Nightscout

Değişkenleri ayarlamak için hizmet sağlayıcının web arayüzünü kullanın. Gerekirse hizmet sağlayıcının destek servisiyle iletişime geçin.