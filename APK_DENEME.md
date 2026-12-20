# Android uygulamasını APK olarak deneme (5 dakika)

1. github.com'da **New repository** → ad: `isg-ofis-app`, **Private** → oluşturun.
2. Depoda **uploading an existing file** bağlantısına tıklayın; `isg-ofis-mobil-proje.zip` içindeki **tüm klasör ve dosyaları** (`.github` klasörü dahil) sürükleyin → **Commit changes**.
   (Zip'i önce bilgisayarınızda açın; zip'in kendisini değil içindekileri yükleyin. `.github` gizli klasör olabilir; Mac'te Cmd+Shift+. ile görünür.)
3. **Actions** sekmesi → soldan **Android derleme** → **Run workflow** → yeşil düğme. İlk derleme 6-10 dk sürer.
4. Bittiğinde işe tıklayın → en altta **Artifacts** → **isg-ofis-deneme-apk** → indirin (zip), açın: `app-debug.apk`.
5. APK'yı telefona gönderin (Drive/WhatsApp/kablo). Telefonda dosyaya dokunun; "Bilinmeyen kaynaklardan yükleme"ye izin verin → **Yükle**.

Notlar:
- Deneme APK'sı Google Play'e yüklenemez; yalnızca test içindir. Play için `anahtar-olustur` + secrets adımları README'de.
- Deneme sürümünde reklamlar Google test reklamıdır.
- Deneme APK'sında Google ile giriş çalışmayabilir (imza parmak izi farklı); e-posta ile giriş çalışır.
