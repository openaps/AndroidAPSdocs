(Troubleshooting-NSClient-troubleshooting-nsclient)=

# NSClient'te Sorun Giderme

NSClient, Nightscout ile istikrarlı iletişime güvenir. Kararsız bir bağlantı, senkronizasyon hatalarına ve yüksek veri kullanımına yol açar.

Nightscout'ta kimse sizi takip etmiyorsa, pil ömründen tasarruf etmek için NSClient'i duraklatmayı seçebilir veya NSClient'i yalnızca Wi-Fi ve/veya şarj sırasında bağlanacak şekilde kurmayı seçebilirsiniz.

* Kararsız bir bağlantı nasıl tespit edilir?

NSClient ekranını açın (**Konfigürasyon** > **İletişim** > **NSClientV3** > **Eklentiyi aç**) ve **Durum** alanını ve günlüğü izleyin. Bir websocket kullanılırken (**AAPSClient**'ta her zaman; ana telefonda ise **İstemci kontrolüne izin ver** açıkken veya KŞ kaynağı Nightscout iken) durum "Bağlandı" olarak kalmalı ve günlükte neredeyse hiç yeniden bağlanma mesajı olmamalıdır. Websocket olmadan ana telefon Nightscout'u 5 dakikada bir kontrol eder. Çok sayıda yeniden bağlantı bildirimi görüyorsanız, bir sorun var demektir.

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
    **AAPSClient** ile uzaktan kontrol için websockets her iki telefonda da **zorunludur**. Ana telefon yalnızca **İstemci kontrolüne izin ver** açıkken websocket kullanır. Websocket bağlantısı sürekli koparsa uzaktan kontrol çalışmaz. Veri senkronizasyonu yine çalışır, ancak daha yavaş. Nightscout sunucunuz websockets desteklemelidir.

* Nightscout'tan KŞ okunamıyor

**AAPS** Nightscout'a doğru bağlanıyor ancak KŞ N/A olarak görünüyorsa: **Konfigürasyon** → **KŞ kaynağı** içinde **NSClient KŞ**'nin seçili olduğunu kontrol edin. **AAPS**, KŞ'yi Nightscout'tan yalnızca o zaman alır.

(troubleshooting-nsclient-full-sync-nothing)=

* Tam senkronizasyon hiçbir şey yüklemiyor veya yalnızca yiyecekleri yüklüyor

**Tam senkronizasyon** yalnızca bir **AAPS** ana biriminin Nightscout'a yazdığı verileri alır (bkz. [Ana birimin Nightscout'tan aldıkları](#client-master-control-hardened-mode)). Böyle bir veri bulamazsa NSClient günlüğünde "*No records of an AAPS master found, only food is taken*" (AAPS ana birimine ait kayıt bulunamadı, yalnızca yiyecekler alındı) yazar. Bu, verileriniz başka uygulamalar tarafından veya eski Nightscout API v1 üzerinden yazıldığında olur. Nightscout'taki her şeyi almak için AAPS dizininizin `extra` alt klasörüne (genellikle `AAPS/extra`) `full_sync_all` adlı boş bir dosya (dosya uzantısı olmadan) koyun ve **Tam senkronizasyon**'u yeniden başlatın. **AAPS** dosyayı bu tek Tam senkronizasyon için kullanır ve ardından siler.

* Hâlâ hata alıyorsanız...

Veritabanınızın boyutunu MongoDB'de (veya nightscout'taki veritabanı boyutu eklentisi ile) kontrol edin. MongoDB'de ücretsiz katmanı kullanıyorsanız, 496MB veritabanının dolu olduğu ve temizlenmesi gerektiği anlamına gelir. [Veritabanınızın boyutunu kontrol etmek ve verileri temizlemek için bu Nightscout talimatlarını izleyin](https://nightscout.github.io/troubleshoot/troubleshoot/#database-full).

Veritabanınızdaki verileri temizlemeden önce, henüz kurmadıysanız, AAPS verilerinizi Open Humans projesine (araştırma için) bağışlamayı düşünebilirsiniz. Talimatlar [OpenHumans yapılandırma sayfasındadır](../SupportingAaps/OpenHumans.md).