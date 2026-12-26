# Nightscout

(Nightscout-security-considerations)=

## Güvenlik Hususları

Nightscout, **AAPS**'in raporlama ve izleme sunucusudur: **AAPS** verilerinizi buraya yükler, siz veya bakım verenleriniz de bu verilere Nightscout web sitesinden veya takipçi uygulamalarından bakarsınız. Nightscout tıbbi verilerinizi, profillerinizi ve tedavilerinizi içerir. Bu yüzden Nightscout web sitenizi güvenli hale getirmeyi düşünmeniz önemlidir.

**AAPS** 4'te uzaktan kontrol Nightscout web sitesi üzerinden yapılmaz. Doğrudan Nightscout'a girilen tedaviler veya hedefler **AAPS** tarafından **uygulanmaz** (bkz. [Ana birimin Nightscout'tan aldıkları](#client-master-control-hardened-mode)). Uzaktan komutlar bunun yerine eşleştirilmiş bir **AAPSClient**'tan gelir — bkz. [Ana birim ↔ İstemci kontrolü](#client-master-control).

Nightscout'u AAPS KŞ veri kaynağınız olarak kullanıyorsanız son derece dikkatli olun.

### Nightscout ayarları

[Kimlik doğrulama rollerini](https://nightscout.github.io/nightscout/security) kullanarak Nightscout sitenize genel erişimi engelleyebilirsiniz: URL'nizi yalnızca `readable` belirteciyle paylaşın, asla `admin` belirteciyle paylaşmayın.

Nightscout `API_SECRET`, sitenizin ana parolasıdır: bunu herkesle paylaşmayın.

(Nightscout-aaps-settings)=

### AAPS Ayarları

**AAPS** 4.0.2'den itibaren, **AAPS**'in Nightscout'a ne gönderdiği veya ondan ne aldığı için bir ayar yoktur:

* **AAPS**, KŞ dahil tüm verilerini Nightscout'a yükler. KŞ kaynağınız Nightscout ise KŞ yeniden yüklenmez.
* **AAPS** Nightscout'tan yalnızca KŞ'yi (KŞ kaynağınız Nightscout olduğunda), yiyecek listesini ve bir **Tam senkronizasyon**'un verilerini (yalnızca bir **AAPS** ana biriminin yazdıklarını) alır. Nightscout'ta girilen profil değişiklikleri, tedaviler ve geçici hedefler kullanılmaz.

Ayrıntılar için [Ana birimin Nightscout'tan aldıkları](#client-master-control-hardened-mode) bölümüne bakın.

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