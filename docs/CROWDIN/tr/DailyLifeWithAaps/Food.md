(food)= (food-your-food-database)=
# Food database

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

{bdg-info}`AAPS 4.0.2+` **AAPS** asks you to confirm before it deletes a food. You cannot undo it. (**AAPS** 4.0.1 and older delete the food at once and show an **Undo** action.)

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

The food list is shared through **Nightscout**, in **both directions**:

- **From Nightscout:** a food that is added or changed in Nightscout comes to **AAPS** by itself. You do not need a **Full sync**.
- **To Nightscout:** the main phone uploads the foods that you add, change or delete in **AAPS**. It is the only phone that writes food to Nightscout.
- **On a paired AAPSClient:** a client with the role **Caregiver** or higher changes food through the main phone. If the client is not paired, cannot reach the main phone or has a lower role, its food list is read-only and the screen shows the reason. You can still search the list and use the calculator button.

```{admonition} Delete foods in AAPS, not in Nightscout
:class: important
A food that you delete in Nightscout can stay on the main phone. Delete it in **AAPS**, then it is also removed from Nightscout.
```

This needs Nightscout **15.0.9** or newer, see [Food is shared through Nightscout](#v4changes-food-sync).

```{admonition} AAPS 4.0.1 and older
:class: note
The food list comes from Nightscout only with a **Full sync**. Foods that you add or change in **AAPS** stay on that phone. To share one list between your phones, edit it in the Nightscout food editor.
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
