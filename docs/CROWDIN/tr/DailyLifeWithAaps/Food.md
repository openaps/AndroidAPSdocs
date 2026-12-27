(food)=

(food-your-food-database)=
# Yiyecek veritabanı

**Yiyecek** veritabanı, kaydettiğiniz yiyeceklerin kişisel listesidir. Her girdi bir yiyeceğin **karbonhidratını** (ve isterseniz yağını, proteinini, enerjisini ve bir kategorisini) saklar. Böylece sık yediğiniz şeyleri tek bir yerde tutabilir ve karbonhidratı önceden doldurulmuş kayıtlı bir yiyecekten bolus başlatabilirsiniz.

```{contents} Table of contents
:depth: 2
:local: true
```

---

## Yiyecek veritabanını açma

**Yönet** ekranını (alt gezinme çubuğu) açın ve **Yiyecek** (*“Yiyecek veritabanı kayıtlarını yönetin”*) seçeneğini seçin. **AAPS** v4'te Yiyecek **artık bir eklenti değildir**. Etkinleştirilecek bir şey yoktur; [Yönet paneli](#v4changes-manage) üzerinden açılan ayrı bir ekrandır.

---

## Yiyecek listesi

Yiyecekleriniz kaydırılabilir bir liste olarak gösterilir. Her satır yiyeceğin **adını**, **porsiyonunu / birimini / kategorisini** ve **karbonhidratını** gösterir:

![Arama ve ekleme düğmesi ile yiyecek veritabanı listesi](../images/v4/Food/food_list.png)

- **🔍 Ara** (üstte) — listeyi **ada** göre filtreler (büyük/küçük harf fark etmez).
- **Kategori filtresi** — çipler ile listeyi bir **kategoriye** daraltabilirsiniz. Bir kategori seçildiğinde, o kategori için **alt kategori** çipleri görünür. (Seçimi kaldırmak için seçili bir çipe tekrar dokunun.)
- **➕** (sağ altta) — yeni bir yiyecek ekler (aşağıya bakın).
- Bir yiyeceği **düzenlemek** için satırına dokunun.

Liste (veya geçerli filtre) boşsa ekranda **Veri yok** yazar.

---

## Yiyecek ekleme ve düzenleme

Eklemek için **➕** düğmesine, düzenlemek için mevcut bir satıra dokunun. Bir düzenleyici panel olarak açılır (**Yiyecek ekle** / **Yiyecek Düzenle**):

![Yiyecek düzenleyicisi — ad, kategori, porsiyon, karbonhidrat ve besin değerleri](../images/v4/Food/food_editor.png)

Alanlar şunlardır:

- **İsim** — zorunludur (bu alan olmadan kaydedemezsiniz).
- **Kategori** ve **Alt kategori** — isteğe bağlıdır, yiyecekleri gruplamak/filtrelemek için kullanılır.
- **Porsiyon** ve **Birim** — tipik porsiyon büyüklüğü. **Birim** için varsayılan değer **g**'dır.
- **Karb (g)** — yiyeceğin karbonhidrat miktarı.
- **Yağ (g)**, **Protein (g)**, **Enerji (kJ)** — isteğe bağlı besin değerleri.

Kaydetmek için **Kaydet**'e, değişiklikleri atmak için **Vazgeç**'e dokunun. Mevcut bir yiyeceği düzenlerken düzenleyicide bir **Sil** düğmesi de vardır.

{bdg-info}`AAPS 4.0.2+` **AAPS**, bir yiyeceği silmeden önce onayınızı ister. Silme işlemi geri alınamaz. (**AAPS** 4.0.1 ve daha eski sürümler yiyeceği hemen siler ve **Geri al** eylemini gösterir.)

---

## Bir yiyeceği bolus için kullanma

Her yiyecek satırında bir **hesaplayıcı** düğmesi vardır. Bu düğmeye dokunduğunuzda, yiyeceğin **karbonhidratı** önceden doldurulmuş ve yiyeceğin **adı** tedavi notu olarak eklenmiş şekilde **bolus sihirbazı** açılır. Böylece karbonhidratı yeniden yazmadan onaylayıp bolus verebilirsiniz.

```{admonition} The carbs value is used as-is
:class: note
Yiyeceğin kayıtlı **karbonhidrat** değeri doğrudan sihirbaza aktarılır. **AAPS** bu değeri porsiyonla veya ne kadar yediğinizle çarpmaz. Farklı bir miktar yediyseniz, onaylamadan önce sihirbazdaki karbonhidratı düzeltin. (Bolus sihirbazının veya karbonhidrat iletişim kutusunun *içinde* yiyecek seçici yoktur; buradaki yiyecek satırından başlarsınız.)
```

---

## Yiyecekler nereden gelir (Nightscout senkronizasyonu)

{bdg-info}`AAPS 4.0.2+`

Yiyecek listesi **Nightscout** üzerinden **iki yönde** paylaşılır:

- **Nightscout'tan:** Nightscout'ta eklenen veya değiştirilen bir yiyecek **AAPS**'e kendiliğinden gelir. **Tam senkronizasyon** gerekmez.
- **Nightscout'a:** ana telefon, **AAPS**'te eklediğiniz, değiştirdiğiniz veya sildiğiniz yiyecekleri yükler. Nightscout'a yiyecek yazan tek telefon odur.
- **Eşleştirilmiş bir AAPSClient'ta:** **Bakıcı** veya daha yüksek bir role sahip istemci, yiyecekleri ana telefon üzerinden değiştirir. İstemci eşleştirilmemişse, ana telefona ulaşamıyorsa veya daha düşük bir role sahipse yiyecek listesi salt okunurdur ve ekranda nedeni gösterilir. Yine de listede arama yapabilir ve hesaplayıcı düğmesini kullanabilirsiniz.

```{admonition} Delete foods in AAPS, not in Nightscout
:class: important
Nightscout'ta sildiğiniz bir yiyecek ana telefonda kalabilir. Yiyeceği **AAPS**'te silin; böylece Nightscout'tan da kaldırılır.
```

Bunun için Nightscout **15.0.9** veya daha yenisi gerekir, bkz. [Yiyecekler Nightscout üzerinden paylaşılır](#v4changes-food-sync).

```{admonition} AAPS 4.0.1 and older
:class: note
Yiyecek listesi Nightscout'tan yalnızca **Tam senkronizasyon** ile gelir. **AAPS**'te eklediğiniz veya değiştirdiğiniz yiyecekler o telefonda kalır. Telefonlarınız arasında tek bir liste paylaşmak için listeyi Nightscout yiyecek düzenleyicisinde düzenleyin.
```

---

## Saatte yok

Yiyecek veritabanı bir **telefon** özelliğidir — bir **Wear OS saatte** yiyecek tarayıcısı, panel veya menü yoktur.

---


<!-- =====================================================================
     Screenshots captured from a real master device:
       - food_list.png    (Manage → Food: list row, search, add button)
       - food_editor.png  ("Add Food" editor: name/category/subcategory/portion/unit/carbs/fat/protein/energy)
     No food was created or deleted (the editor was cancelled).
     Sync facts checked in the code of AAPS 4.0.2: LoadFoodsRunner (download), DataSyncSelectorV3 (upload),
     FoodManagementViewModel (when a client can change food, delete with confirmation).
     Maintainers: relocate page + images and fix cross-links as needed.
     ===================================================================== -->
