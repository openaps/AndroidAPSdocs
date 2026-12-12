(Troubleshooting-NSClient-troubleshooting-nsclient)=

# NSClient'te Sorun Giderme

NSClient, Nightscout ile istikrarlı iletişime güvenir. Kararsız bir bağlantı, senkronizasyon hatalarına ve yüksek veri kullanımına yol açar.

Nightscout'ta kimse sizi takip etmiyorsa, pil ömründen tasarruf etmek için NSClient'i duraklatmayı seçebilir veya NSClient'i yalnızca Wi-Fi ve/veya şarj sırasında bağlanacak şekilde kurmayı seçebilirsiniz.

* Kararsız bir bağlantı nasıl tespit edilir?

NSClient ekranını açın (**Konfigürasyon** > **İletişim** > **NSClientV3** > **Eklentiyi aç**) ve **Durum** alanını ve günlüğü izleyin. While a websocket is used (always on **AAPSClient**; on the main phone while **Allow client control** is on or Nightscout is the BG source), the status should stay "connected", with almost no reconnection messages in the log. Without a websocket the main phone checks Nightscout every 5 minutes. Çok sayıda yeniden bağlantı bildirimi görüyorsanız, bir sorun var demektir.

* Yeniden başlat

İlk adım olarak, sorunun kalıcı olup olmadığını görmek için önce Nightscout'u, sonra telefonunuzu yeniden başlatın.

Nightscout'unuz Heroku'da barındırılıyorsa, Nightscout'u şu şekilde yeniden başlatabilirsiniz: Heroku'da oturum açın, nightscout uygulamanızın adına tıklayın, 'More' menüsüne ve ardından 'Restart all dynos'a tıklayın.

Diğer host'lar için lütfen host kılavuzlarına bakın.

* Telefon sorunları

Android, telefonunuzu uyku moduna geçirebilir. Her zaman arka planda çalışmasına izin vermek için telefonunuzun güç seçeneklerinde AAPS için bir istisna olup olmadığını kontrol edin.

Güçlü ağ sinyali konumundayken NSClient'i tekrar kontrol edin.

Başka bir telefon deneyin.

* Nightscout

Siteniz Azure'da barındırılıyorsa, birçok kişi Heroku'ya taşındıktan sonra bağlantı sorunlarının düzeldiğini fark etti.

Azure'daki bağlantı sorunlarına geçici bir çözüm: Uygulama ayarlarında (Application settings) HTTP protokolünü 2.0, Websockets'i de ON olarak ayarlayın

    {admonition} Uzaktan kontrol için websockets gerekir
    :class: important
    **AAPSClient** ile uzaktan kontrol için websockets her iki telefonda da **zorunludur**. The main phone uses one only while **Allow client control** is on. Websocket bağlantısı sürekli koparsa uzaktan kontrol çalışmaz. Veri senkronizasyonu yine çalışır, ancak daha yavaş. Nightscout sunucunuz websockets desteklemelidir.

* Nightscout'tan KŞ okunamıyor

If **AAPS** connects to Nightscout correctly but BG displays as N/A: check that **NSClient BG** is selected in **Configuration** → **BG Source**. **AAPS** takes BG from Nightscout only then.

(troubleshooting-nsclient-full-sync-nothing)=

* Full sync loads nothing, or only food

**Full sync** takes only the data that an **AAPS** master wrote to Nightscout (see [What the master takes from Nightscout](#client-master-control-hardened-mode)). If it finds no such data, the NSClient log says "*No records of an AAPS master found, only food is taken*". This happens when your data was written by other apps, or through the old Nightscout API v1. To take everything that is in Nightscout, put an empty file named `full_sync_all` (no file extension) in the `extra` subfolder of your AAPS directory (usually `AAPS/extra`) and start **Full sync** again. **AAPS** uses the file for this one Full sync and then deletes it.

* Hâlâ hata alıyorsanız...

Veritabanınızın boyutunu MongoDB'de (veya nightscout'taki veritabanı boyutu eklentisi ile) kontrol edin. MongoDB'de ücretsiz katmanı kullanıyorsanız, 496MB veritabanının dolu olduğu ve temizlenmesi gerektiği anlamına gelir. [Veritabanınızın boyutunu kontrol etmek ve verileri temizlemek için bu Nightscout talimatlarını izleyin](https://nightscout.github.io/troubleshoot/troubleshoot/#database-full).

Veritabanınızdaki verileri temizlemeden önce, henüz kurmadıysanız, AAPS verilerinizi Open Humans projesine (araştırma için) bağışlamayı düşünebilirsiniz. Talimatlar [OpenHumans yapılandırma sayfasındadır](../SupportingAaps/OpenHumans.md).