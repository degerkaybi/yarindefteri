# Mektuplar: Google tarafında yapılacak kurulum

Mektuplar çalışmak için Google Cloud'da (Defter'in mevcut OAuth projesi, proje numarası 73590225069) üç küçük ayar ister. Bunları yapmadan açılış anahtarı boş olduğu için "Link yapıştır" ve "Karşındakinin dosyasını seç" adımları "Google ayarı eksik" der. "Davet gönder" anahtarsız da çalışır.

1. OAuth onay ekranı (Google Auth Platform > Data Access / Veri erişimi): `https://www.googleapis.com/auth/drive.file` kapsamını ekle. Bu kapsam "hassas olmayan" gruptadır; ek doğrulama gerekmez (yedek eşitleme zaten `drive.appdata` kullanıyor). Uygulama "Testing" durumundaysa iki kişiyi de "Test users" listesine ekle.
2. APIs & Services > Library: **Google Picker API**'yi etkinleştir.
3. APIs & Services > Credentials > Create credentials > API key: anahtarı şu kısıtlarla oluştur: Application restrictions = Websites, `https://degerkaybi.github.io/*`; API restrictions = Google Picker API. Sonra index.html'de şu satırı bul ve anahtarı yaz:

   `var MKEY='';`  →  `var MKEY='AIza...';`

   (Bu anahtar herkese açık bir tarayıcı anahtarıdır; referrer kısıtı ile korunur, gizli tutulması gerekmez.)

Ayrıca Drive API'nin projede açık olması gerekir (yedek eşitleme için zaten açık).

## Nasıl denenir
İki ayrı Google hesabı gerekir (ör. biri telefonda, biri bilgisayarda). A: Ayarlar > Mektuplar'ı aç > Davet gönder > B'nin e-postası + ortak parola. B: gelen e-postadaki linki Ayarlar > Mektuplar > Link yapıştır'a yapıştırır, aynı parolayı girer. A: Ayarlar > Mektuplar > "Karşındakinin dosyasını seç" der ve listedeki `Defter Mektup … B.json` dosyasını seçer. Sonra ikisinde de üst köşede zarf ikonu görünür.
