(aaps-ci-troubleshooting)=

# Tarayıcı ile oluşturma: sorun giderme

```{note}
Bu sayfa, [Tarayıcı ile oluşturma](../SettingUpAaps/BrowserBuild.md) için sorun giderme ipuçlarını toplar.
```

(aaps-builder-troubleshooting)=

## AAPS Builder

### Adım 1: depo

(aaps-builder-ts-repo-exists)=

#### "my-aaps already exists in this account" (my-aaps bu hesapta zaten var)

![Depo zaten var](../images/Building-the-App/CI/AapsBuilder70_RepoExists.png)

Bu depo zaten sizde var, örneğin daha önceki bir denemeden. GitHub sekmesini kapatın, kurulum sayfasının 1. adımında bu adı koruyun ve devam edin. Bu depo için 2. ve 3. adımları zaten yaptıysanız, anahtarınız hâlâ içindedir: [4. adımla](#aaps-builder-step4) devam edin. Depo kurulum sayfasının daha eski bir sürümüyle oluşturulduysa, iş akışını [AAPS'i güncelleme](#aaps-builder-updates) bölümünde anlatıldığı gibi bir kez güncelleyin. Temiz bir başlangıç mı istiyorsunuz? Başka bir ad yazın, örneğin `my-aaps-2`, ve 2. adımda aynı anahtar deposunu kullanın.

(aaps-builder-ts-user-not-found)=

#### "No GitHub user with this name" (bu adla bir GitHub kullanıcısı yok)

![GitHub kullanıcısı yok](../images/Building-the-App/CI/AapsBuilder80_UserNotFound.png)

- 1. adımda **"No GitHub user with this name"** (bu adla bir GitHub kullanıcısı yok): e-posta adresinizi değil, GitHub profilinizde gösterildiği şekliyle GitHub kullanıcı adınızı yazın.
- **"Build AAPS" veya "Run workflow" düğmesi yok ya da depo boş**: depo şablondan oluşturulmamıştır. Onu silin (**Settings** → sayfanın en altı → **Delete this repository**) ve **Create my private repository** (özel depomu oluştur) düğmesiyle [1. adımı](#aaps-builder-step1) yeniden yapın.

### Adım 3: secret

(aaps-builder-ts-404)=

#### "Page not found" (404) (sayfa bulunamadı)

![GitHub 404](../images/Building-the-App/CI/AapsBuilder79_404.png)

- **Kurulum sayfası GitHub'ı açtığında "Page not found" (404)**: aynı tarayıcıda github.com'a giriş yapın (giriş yapmadığınızda GitHub özel depolar için 404 gösterir). Giriş yaptıysanız, kurulum sayfasının 1. adımındaki kullanıcı adı veya depo adı deponuzla eşleşmiyordur. Adları tam olarak yazın.

### Adım 4: oluşturma

(aaps-builder-ts-workflow-not-found)=

#### "This workflow does not exist" (bu iş akışı yok)

!["This workflow does not exist" mesajı](../images/Building-the-App/CI/AapsBuilder71_WorkflowNotFound.png)

Depo oluşturulduktan hemen sonra GitHub iş akışı dosyasını henüz okumamış olabilir: **Actions** sekmesinde **Build AAPS** yoktur ve **Run workflow** düğmesi görünmez. Dosyadaki küçük bir değişiklik, GitHub'ın dosyayı okumasını sağlar:

1. Deponuzda **Code** sekmesini, ardından `.github` klasörünü, ardından `workflows` klasörünü, ardından `build.yml` dosyasını açın.
2. Dosyanın sağ üstündeki **⋯** menüsüne, ardından **Edit file… In place** seçeneğine dokunun (bilgisayarda kaleme tıklayın).

   ![Dosya menüsü](../images/Building-the-App/CI/AapsBuilder72_FileMenu.png)

3. Metnin en sonuna dokunun ve boş bir satır ekleyin (Enter). Üstteki **Commit changes…** düğmesine dokunun.

   ![Düzenleyici](../images/Building-the-App/CI/AapsBuilder73_Editor.png)

4. **Commit changes** düğmesine yeniden dokunun.

   ![Commit changes](../images/Building-the-App/CI/AapsBuilder74_CommitDialog.png)

5. **Actions** sekmesini yeniden açın: **Build AAPS** artık iş akışları listesindedir (telefonda liste, **All workflows** yazısının solundaki simgeyle açılır). Ona, ardından **Run workflow** düğmesine dokunun.

   ![İş akışları listesi](../images/Building-the-App/CI/AapsBuilder75_WorkflowsSidebar.png)

(aaps-builder-ts-build-failed)=

#### Oluşturma başarısız oldu (kırmızı çarpı)

1. Kurulum sayfasında **Open my builds** (oluşturmalarımı aç) düğmesine dokunun ve kırmızı çarpılı oluşturmaya dokunun.

   ![Başarısız oluşturma](../images/Building-the-App/CI/AapsBuilder76_RunsList.png)

2. Oluşturmanın sayfası **Failure** (başarısız) durumunu ve hangi bölümün başarısız olduğunu gösterir: **AAPS / Check** (depo, secret, sürüm veya varyant: hiçbir şey oluşturulmadı) ya da **AAPS / Build AAPS**.

   ![Oluşturma sayfası: Failure](../images/Building-the-App/CI/AapsBuilder77_RunFailed.png)

3. Parmağınız diyagramda değil metnin üzerindeyken **Annotations** (açıklamalar) bölümüne kaydırın. Kırmızı satırlar sorunu açıklar: mesajın tamamını okumak için **Show more** (daha fazla göster) seçeneğine dokunun, sonra mesajı aşağıda bulun.

   ![Annotations](../images/Building-the-App/CI/AapsBuilder78_Annotations.png)

- **"Secret KEYSTORE_SET is missing"** (KEYSTORE_SET secret'ı eksik): kurulum sayfasının 3. adımını yapın.
- **Oluşturma "This repository is PUBLIC" (bu depo herkese açık) mesajıyla duruyor**: deponuzda **Settings** → **General** → **Danger Zone** → **Change visibility** → **Private** yolunu açın (görünürlüğü özel yapın), ardından yeniden oluşturun.
- **"Version … does not exist"** (sürüm … yok): yalnızca **AAPS**'in yayımlanmış sürümleri oluşturulabilir; bunlar nightscout/AndroidAPS'in [etiketler sayfasındaki](https://github.com/nightscout/AndroidAPS/tags) sürümlerdir, örneğin `3.3.2.0`. `dev` gibi bir dal adı çalışmaz. `latest` kullanın veya bir etiketi tam olarak listelendiği gibi yazın.
- **"Variant … is not supported"** (varyant … desteklenmiyor): iş akışı dosyanız daha eski bir sürümdür. Onu [AAPS'i güncelleme](#aaps-builder-updates) bölümünde açıklandığı gibi değiştirin.
- **"The secret is too short"** (secret çok kısa), **"The secret is not a valid code"** (secret geçerli bir kod değil) veya **"The secret does not contain a keystore"** (secret bir anahtar deposu içermiyor): secret'a yanlış metin yapıştırılmıştır; çoğu zaman `KEYSTORE_SET` kelimesinin kendisi veya kodun yalnızca bir kısmı. Deponuzda **Settings** → **Secrets and variables** → **Actions** yolunu açın, `KEYSTORE_SET` öğesini düzenleyin ve **Copy secret** (secret'ı kopyala) ile aldığınız uzun kodu yeniden yapıştırın (kurulum sayfasını kapattıysanız önce 2. adımı yeniden yapın).
- **"Keystore, password or alias is wrong"** (anahtar deposu, parola veya takma ad yanlış): anahtar deponuzun parolasını ve takma adını kontrol edin, ardından kurulum sayfasının 2. ve 3. adımlarını yeniden yapın.
- **"Google Drive access has expired or was revoked"** (Google Drive erişiminin süresi doldu veya erişim geri alındı): [6. adımı](#aaps-builder-google-drive) yeniden yapın ve `GDRIVE_OAUTH2` secret'ını güncelleyin.
- **"Process completed with exit code 1" (işlem 1 çıkış koduyla tamamlandı) ve yalnızca `services.gradle.org` bağlantısını içeren kırmızı bir satır**, bir dakikadan kısa sürede: oluşturma, uygulamayı oluşturmak için gereken bir araç olan Gradle'ı indiremedi. Gradle web sitesi yanıt vermiyordu. Deponuz ve ayarlarınız sorunsuzdur. Yarım saat bekleyin, ardından [oluşturmayı yeniden çalıştırın](#aaps-ci-rerun).
- **Başka bir hata**: [oluşturma günlüğünü okuyun](#aaps-ci-read-the-logs), ardından [oluşturmayı yeniden çalıştırın](#aaps-ci-rerun). Yine aynı şekilde başarısız olursa, başarısız adımın adı ve hata satırlarıyla birlikte yardım isteyin. Secret'larınızın içeriğini asla paylaşmayın.

### Adım 5: uygulama

- **Download bağlantısı yok veya GitHub uygulaması açıldı**: GitHub uygulaması oluşturmaları indiremez. Oluşturmayı [5. adımda](#aaps-builder-step5) açıklandığı gibi Chrome'da açın. GitHub bağlantılarının uygulamada açılmasını durdurmak için: Android **Settings** (Ayarlar) → **Apps** (Uygulamalar) → **GitHub** → **Open by default** (Varsayılan olarak aç) → **Open supported links** (Desteklenen bağlantıları aç) seçeneğini kapatın.

## AAPS-CI sorun giderme

(aaps-ci-read-the-logs)=
### Önce: neyin yanlış gittiğini bulun

Bir oluşturma başarısız olduğunda GitHub her adımın günlüğünü tutar. Günlük, hangi adımın neden başarısız olduğunu söyler. Başka bir şey denemeden önce günlüğü okuyun: bu sayfada aradığınız şey ve yardım edenlerin sizden isteyeceği şey hata mesajıdır.

1. AndroidAPS'in GitHub kopyanızda **Actions** sekmesini açın. Başarısız bir oluşturmanın yanında kırmızı bir çarpı vardır. Adına dokunun.

   ![Actions listesinde başarısız çalıştırma](../images/Building-the-App/CI/aaps_ci_logs_1_runs.png)

2. Çalıştırma özeti **Failure** (başarısız) durumunu ve altında başarısız olan işi gösterir (**Build AAPS**, kırmızı çarpıyla).

   ![Çalıştırma özeti](../images/Building-the-App/CI/aaps_ci_logs_2_summary.png)

3. **Annotations** (açıklamalar) bölümüne kaydırın ve kırmızı **Build AAPS** satırına dokunun.

   ![Annotations](../images/Building-the-App/CI/aaps_ci_logs_3_annotations.png)

4. İş açılır. Gri onay işaretli adımlar başarılı oldu. Kırmızı çarpılı adım başarısız olan adımdır: GitHub onu sizin için açar. Ondan sonraki adımlar atlandı (gri daire).

   ![İşin adımları](../images/Building-the-App/CI/aaps_ci_logs_4_job.png)

5. `Error: Process completed with exit code 1.` satırının hemen üstündeki satırları okuyun: bu satırlar sorunu açıklar. Bu örnekte **Retrieving Google Drive access token** adımı `invalid_grant` ve `Token has been expired or revoked.` ile başarısız oldu, [Google yenileme belirtecinin süresi doldu](#aaps-ci-google-token-expired) bölümüne bakın.

   ![Günlükteki hata](../images/Building-the-App/CI/aaps_ci_logs_5_error.png)

```{tip}
Yardım mı istiyorsunuz? Başarısız adımın adını ve hata satırlarını paylaşın (yukarıdaki gibi bir ekran görüntüsü yeterlidir). Secret'larınızın içeriğini asla paylaşmayın.
```

(aaps-ci-update-secret)=
#### Bir secret'ı güncelleme

Birçok düzeltme, bir secret'ın değerini değiştirmek anlamına gelir. AndroidAPS'in GitHub kopyanızda **Settings** → **Secrets and variables** → **Actions** yolunu izleyin ve secret'ın yanındaki kaleme dokunun.

![Secret listesi](../images/Building-the-App/CI/aaps_ci_secret_update_1.png)

Yeni değeri girin veya yapıştırın ve **Update secret** düğmesine dokunun. GitHub eski değeri asla göstermez: alan her zaman boştur.

![Update secret](../images/Building-the-App/CI/aaps_ci_secret_update_2.png)

(aaps-ci-rerun)=
#### Bir düzeltmeden sonra oluşturmayı yeniden çalıştırma

Nedeni düzelttikten sonra baştan başlamanız gerekmez: başarısız çalıştırmayı açın, **...** (sağ üst) öğesine, ardından **Re-run failed jobs** seçeneğine dokunun.

![Re-run menüsü](../images/Building-the-App/CI/aaps_ci_rerun_1.png)

**Re-run jobs** düğmesine dokunun. Her zamanki gibi **Run workflow** ile yeni bir oluşturma da başlatabilirsiniz.

![Re-run penceresi](../images/Building-the-App/CI/aaps_ci_rerun_2.png)

(aaps-ci-preparation-web)=
### aaps-ci-preparation web sayfası
  - Hazırlık sayfası geçici bir yerel sunucu tarafından gösterilir (örneğin bir bilgisayarda Simple Web Server). Bu sunucu Google yenileme belirtecini de alır.
  - Aşağıdaki ekranı görüyorsanız yerel sunucu durmuştur veya ona ulaşılamıyordur.
  - Hazırlık sayfasını kapatın, yerel sunucunun çalıştığını kontrol edin, sonra aaps-ci-preparation.html dosyasını 2. Adımdaki gibi yeniden açın ve kalan adımları tamamlayın. Bu, özellikle kurulum sırasında ilk Google bağlantısını oluştururken gereklidir.

  ![aaps_ci_html_not_found](../images/Building-the-App/CI/aaps_ci_html_not_found.png)

(aaps-ci-google-token-expired)=
### Google yenileme belirtecinin süresi doldu
  - Google OAuth2 yenileme belirteçlerinin süresi, 6 ay kullanılmazsa dolar. Belirteçler başka durumlarda da geçersiz olabilir (ör. Google hesabınızın parolasını değiştirdiyseniz veya erişimi elle iptal ettiyseniz). Daha fazla bilgi için [Google OAuth2 dokümantasyonuna](https://developers.google.com/identity/protocols/oauth2) bakın.
  - [Oluşturma günlüğünde](#aaps-ci-read-the-logs) **Retrieving Google Drive access token** adımı `invalid_grant` ve `Token has been expired or revoked.` ile başarısız olur:

  ![aaps_ci_token_expired](../images/Building-the-App/CI/aaps_ci_token_expired.png)

  - Oluşturmanız süresi dolmuş veya iptal edilmiş bir Google yenileme belirteci yüzünden başarısız olursa, yeni bir `GDRIVE_OAUTH2` belirteci almak için [Google Drive yetkilendirmesi](#aaps-ci-google-drive-auth) adımlarını yeniden yapmanız, GitHub deponuzda [secret'ı güncellemeniz](#aaps-ci-update-secret), sonra [oluşturmayı yeniden çalıştırmanız](#aaps-ci-rerun) gerekir.
  - Yetkilendirme yine başarısız olursa veya Google artık onayınızı istemiyorsa, önce Google hesabınızdan mevcut AAPS erişimini kaldırın, [aşağıya](#aaps-ci-google-remove-access) bakın.

(aaps-ci-google-remove-access)=
### AAPS erişimini Google hesabınızdan kaldırın ve yetkilendirmeyi yeniden başlatın
  - Google Drive yetkilendirmesi sürekli başarısız oluyorsa veya temiz bir durumdan yeniden başlamak istiyorsanız, önce AAPS'e daha önce verdiğiniz erişimi kaldırın, sonra yetkilendirmeyi yeniden yapın.
  - Telefonunuzda [https://myaccount.google.com](https://myaccount.google.com) adresini açın, **Security** (Güvenlik) seçeneğine dokunun, **Your connections to third-party apps & services** (Üçüncü taraf uygulama ve hizmetlerle bağlantılarınız) bölümüne kaydırın ve bağlı uygulamalar listesini açın. Doğrudan [https://myaccount.google.com/connections](https://myaccount.google.com/connections) adresine de gidebilirsiniz.
  - Listede **AAPS** öğesine dokunun.

  ![aaps_ci_google_access_1](../images/Building-the-App/CI/aaps_ci_google_access_1.png)

  - Sayfa, AAPS'e verdiğiniz erişimi gösterir (uygulamayla kullanılan Google Drive dosyaları). Bağlantıyı kaldırmak için **Delete all** (Tümünü sil) seçeneğine veya önce incelemek için **See details** (Ayrıntıları göster) seçeneğine dokunun.

  ![aaps_ci_google_access_2](../images/Building-the-App/CI/aaps_ci_google_access_2.png)

  - Ayrıntılar sayfasında **Remove all access** (Tüm erişimi kaldır) seçeneğine dokunun.

  ![aaps_ci_google_access_3](../images/Building-the-App/CI/aaps_ci_google_access_3.png)

  - **Confirm** (Onayla) düğmesine dokunun.

  ![aaps_ci_google_access_4](../images/Building-the-App/CI/aaps_ci_google_access_4_confirm.png)

  - Google, AAPS'in artık erişimi olmadığını onaylar. AAPS artık bağlı uygulamalar listesinde görünmez.

  ![aaps_ci_google_access_5](../images/Building-the-App/CI/aaps_ci_google_access_5_removed.png)

  - Şimdi yetkilendirmeyi temiz bir şekilde yeniden başlatın: hazırlık sayfasını ve dosya yöneticisi uygulamasını **ikisini birden** kapatın, aaps-ci-preparation.html dosyasını dosya yöneticisinden yeniden açın ve [Google Drive yetkilendirmesi](#aaps-ci-google-drive-auth) adımlarını yeniden yapın. Google sizden yeniden erişim izni isteyecek ve sayfa yeni bir `GDRIVE_OAUTH2` belirteci verecektir.
  - GitHub deponuzda [`GDRIVE_OAUTH2` secret'ını yeni belirteç ile güncelleyin](#aaps-ci-update-secret), sonra [oluşturmayı yeniden çalıştırın](#aaps-ci-rerun).

(aaps-ci-disable-software)=
### OAuth doğrulamasını engelleyebilecek yazılımları devre dışı bırakın
  - OAuth anahtarını almaya çalışmadan önce telefondaki tüm VPN veya güvenlik uygulamalarını (güvenlik duvarı, kötü amaçlı yazılım koruması vb.) devre dışı bırakın.

(aaps-ci-actions-permission)=
### GitHub Actions izin ayarlarını kontrol edin
  - GitHub Actions ilkelerinin “Allow all actions and reusable workflows” olarak ayarlandığından emin olun (Settings → Actions → General). Değiştirirseniz seçeneklerin altındaki **Save** düğmesine basın.

  ![aaps_ci_actions_permission](../images/Building-the-App/CI/aaps-ci-actions-permission.png)

`actions/checkout@v4` and `actions/setup-java@v4` are not allowed to be used in `xxxxx/AndroidAPS`. Actions in this workflow must be: within a repository owned by `xxxxx`

(aaps-ci-workflow-permissions)=
### GitHub iş akışı (workflow) izin ayarlarını kontrol edin
  - Oluşturma, aşağıdakine benzer bir "Invalid workflow file" hatasıyla hemen başarısız olursa, deponuzun varsayılan iş akışı izinleri çok kısıtlayıcıdır:

```
Invalid workflow file
The workflow is not valid. .github/workflows/aaps-ci.yml (Line: 361, Col: 3):
Error calling workflow 'xxxxx/AndroidAPS/.github/workflows/cleanup-workflow-runs.yml@...'.
The nested job 'cleanup' is requesting 'actions: write', but is only allowed 'actions: none'.
```

  - Workflow permissions ayarının “Read and write permissions” olduğundan emin olun (Settings → Actions → General → Workflow permissions). Sonra kaydedin ve oluşturma iş akışını yeniden çalıştırın.

  ![aaps_ci_workflow_permissions](../images/Building-the-App/CI/aaps-ci-workflow-permissions.jpg)

(aaps-ci-password-special-characters)=
### Oluşturma, anahtar deposu parolası kontrol edilirken başarısız oluyor
  - [Oluşturma günlüğünde](#aaps-ci-read-the-logs) **Validating keystore, alias and password** adımı `Either KEYSTORE_BASE64, KEYSTORE_PASSWORD, KEY_PASSWORD, or KEY_ALIAS is incorrect` ve ardından `Keystore was tampered with, or password was incorrect` ile başarısız olur. Oluşturma burada durur: anahtar deposu ve parolalar AAPS oluşturulmadan önce kontrol edilir.

  ![Oluşturma günlüğünde yanlış anahtar deposu parolası](../images/Building-the-App/CI/aaps_ci_password_wrong.png)

  - Oluşturma iş akışı, parolalarınızdaki her karakteri olduğu gibi korur. `KEYSTORE_PASSWORD` ve `KEY_PASSWORD` değerlerini tam olarak oldukları gibi girin; ters eğik çizgi veya başka bir kaçış karakteri eklemeyin. Ters eğik çizgi eklediyseniz, [secret'ları parolanın tam haliyle güncelleyin](#aaps-ci-update-secret). Aşağıdaki örnek yanlıştır: parola `Example2026`, ters eğik çizgi sonradan eklenmiş.

  ![Ters eğik çizgi eklenerek girilmiş parola](../images/Building-the-App/CI/aaps_ci_password_escaped.png)

  - Parolanız doğru olduğu halde oluşturma APK imzalanırken hâlâ başarısız oluyorsa ve parola `$`, ters tırnak (backtick), `"` veya `\` içeriyorsa, fork'unuzdaki iş akışı dosyası Eylül 2026'dan eskidir ve bu karakterleri hâlâ yorumluyordur. [Fork'unuzu](#Update-to-new-version-update-your-repo) en son dev ile senkronize edin, sonra oluşturma iş akışını yeniden çalıştırın.
  - Dikey çizgi `|` özel bir durumdur. [Seçenek 1](#aaps-ci-option1)'in hazırlık sayfası; anahtar deposunu, parolaları ve takma adı `|` ile ayrılmış tek bir `KEYSTORE_SET` secret'ında birleştirir. İş akışı bunu bu karakterden böler. Hazırlık sayfasının oluşturduğu parola yalnızca harf ve rakam içerir, bu yüzden Seçenek 1 ile bu durum oluşamaz. Bu durum yalnızca `|` içeren bir paroladan kendiniz bir `KEYSTORE_SET` secret'ı oluşturduysanız olabilir. Bu durumda `KEYSTORE_SET` secret'ını silin ve bunun yerine [Seçenek 2](#aaps-ci-option2)'nin ayrı secret'larını girin.
