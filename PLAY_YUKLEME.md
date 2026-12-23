# Google Play'e yükleme – adım adım

Play'e yüklenecek dosya: **app-release.aab** (GitHub Actions üretir, imzalı). APK değil, AAB yüklenir.

## A) Tek seferlik: yükleme anahtarı (imza)
1. GitHub → repo `isg-ofis-app` → **Actions** → soldan **"Yükleme anahtarı oluştur (tek seferlik)"** → **Run workflow**.
2. Bitince run sayfasının altındaki **Artifacts → yukleme-anahtari** dosyasını indirip zip'ten çıkarın. İçinde 3 dosya var:
   `upload.jks`, `upload.jks.base64.txt`, `sifreler.txt`.
3. Repo → **Settings → Secrets and variables → Actions → New repository secret** ile 4 secret girin:
   - `KEYSTORE_BASE64` = `upload.jks.base64.txt` dosyasının içindeki tek satırlık metnin tamamı
   - `KEYSTORE_PASSWORD` = sifreler.txt'deki KEYSTORE_PASSWORD değeri
   - `KEY_PASSWORD` = sifreler.txt'deki KEY_PASSWORD değeri
   - `KEY_ALIAS` = `upload`
4. `upload.jks` ve `sifreler.txt` dosyalarını **güvenli bir yere yedekleyin** (Drive/şifre yöneticisi). Kaybederseniz Play'e anahtar sıfırlama başvurusu gerekir. Bu dosyaları kimseyle paylaşmayın, sohbete yapıştırmayın.
5. Artifact 1 gün sonra silinir; anahtarı bir daha üretmeyin (yeni anahtar = farklı imza).

## B) AdMob uygulama kimliği
1. AdMob → Uygulamalar → **Uygulama ekle → Android** → paket adı `com.isgofis.app`.
2. Uygulama kimliği `ca-app-pub-XXXXXXXXXXXXXXXX~YYYYYYYYYY` biçimindedir.
3. GitHub → Settings → Secrets and variables → Actions → **Variables** sekmesi → **New repository variable**:
   `ADMOB_APP_ID` = bu kimlik (yoksa test kimliği kullanılır ve gerçek reklam gelmez).
4. AdMob'da bir **Banner** reklam birimi açın. WordPress → İSG Portalı → Ayarlar & Duyuru → reklam bölümünde **AdMob Android uygulama kimliği** ve **banner birim kimliği** alanlarını doldurun. Yayına çıkmadan önce **AdMob test modu** kutusunu kapatın (açıkken test reklamları görünür, gelir olmaz).
5. AdMob'da app-ads.txt: portal `https://isgofis.com.tr/app-ads.txt` adresini hazır sunar; AdMob → Uygulama → app-ads.txt doğrulamasını bu alan adıyla yapın.

## C) AAB'yi üret
1. Actions → **Android derleme** → **Run workflow** (main).
2. Yeşil olunca run sayfasında **Artifacts → isg-ofis-play-aab** → indirin, zip'ten `app-release.aab` çıkar.
   (Her çalıştırma sürüm kodunu otomatik artırır; Play her yüklemede daha büyük sürüm kodu ister.)

## D) Play Console
1. **Uygulama oluştur**: ad "İSG Ofis", dil Türkçe, Uygulama, Ücretsiz.
2. **Play Uygulama İmzalama**: açık bırakın (varsayılan). Yüklediğiniz AAB'yi Google yeniden imzalar.
3. Sol menü **Uygulamanızı ayarlayın** başlıkları (hepsi zorunlu):
   - Gizlilik politikası URL: `https://isgofis.com.tr/gizlilik-politikasi/` (metinde AdMob reklamları ve Google/Apple girişi geçmeli)
   - Reklamlar: **Evet, reklam içeriyor**
   - Uygulama erişimi: giriş gerekiyor → inceleme için bir **test kullanıcı e-postası ve şifresi** verin (Play'e girilen, sizin oluşturduğunuz deneme hesabı)
   - İçerik derecelendirmesi anketi, hedef kitle (18+ önerilir), haber uygulaması: Hayır
   - Veri güvenliği: ad, e-posta, kullanıcı içeriği (belgeler), reklam kimliği toplanır; aktarım şifreli; hesap silme URL'si/yolu belirtin
4. **Test → Dahili test → Yeni sürüm oluştur** → AAB'yi yükleyin → kaydedin → yayınlayın. Önce kendinizi test kullanıcısı ekleyip Play'den yükleyip deneyin.
5. Yeni kişisel geliştirici hesabıysa **Kapalı test**: en az 12 test kullanıcısıyla 14 gün gerekir, sonra "Üretime erişim iste" açılır. Kurumsal (şirket) hesapsa bu şart yok.
6. Mağaza girişi: kısa/uzun açıklama, 512×512 simge (`android/app/src/main/res` altındaki icon-512 kullanılabilir), en az 2 telefon ekran görüntüsü, 1024×500 öne çıkan görsel.

## E) Google ile giriş (uygulamada)
Google Cloud Console → Kimlik bilgileri → **Android** türünde OAuth istemcisi: paket `com.isgofis.app` + SHA-1.
SHA-1'ler: Play Console → Uygulama bütünlüğü → **Uygulama imzalama anahtarı sertifikası** SHA-1 (zorunlu), ayrıca **Yükleme anahtarı** SHA-1.
Web Client ID'yi WordPress ayarlarına girmeyi unutmayın.
