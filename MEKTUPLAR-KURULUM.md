# Mektuplar: Google tarafında yapılacak kurulum (bir kez)

Mektuplar çalışmak için Google Cloud'da (Defter'in mevcut OAuth projesi, proje numarası 73590225069) şu ayarları ister:

1. OAuth onay ekranı (Google Auth Platform > Data Access / Veri erişimi): `https://www.googleapis.com/auth/drive.file` kapsamını ekle ve Save de. Bu kapsam "hassas olmayan" gruptadır; ek doğrulama gerekmez. Uygulama "Testing" durumundaysa (Audience), mektuplaşacak herkesi "Test users" listesine ekle (kendini de).
2. APIs & Services > Library: **Google Picker API**'yi etkinleştir.
3. APIs & Services > Credentials > Create credentials > API key: Application restrictions = Websites, `https://degerkaybi.github.io/*`; API restrictions = Google Picker API. Anahtar index.html'de `var MKEY='...';` satırına yazılıdır (herkese açık bir tarayıcı anahtarıdır; site kısıtı ile korunur).

Ayrıca Drive API'nin projede açık olması gerekir (yedek eşitleme için zaten açık).

## Nasıl kullanılır
- Davet eden: Ayarlar > Mektuplar'ı aç > Davet et > karşındakinin Google e-postası + kendi adın > "Daveti hazırla" > "Linki paylaş" ile linki gönder.
- Davet edilen: linke dokunur, adını yazar, Katıl der. Google izni ve açılan dosya seçicide iki dosyayı da seçer. Bağlantı kurulur; davet eden tarafta hiçbir şey yapılmaz, kendiliğinden bağlanır (uygulama açıkken en geç bir dakika içinde).
- Brave kullanıyorsanız, dosya seçici açılırken bu site için Shields'ı kapatmanız gerekebilir (üçüncü taraf çerezleri).
- Mektuplar yazılırken taslak olarak otomatik saklanır (yalnızca o cihazda) ve Mektuplar listesinde "Taslaklar" altında görünür.
- Mektup silme yalnızca sizden siler: mektup sizin listenizden kalkar (senkron açıksa diğer cihazlarınızdan da), karşı taraf görmeye devam eder. Drive’daki dosyalara dokunulmaz.
- Başka cihazda (ör. telefon) açmak için: iki cihazda da Yedek/Senkron (Google Drive) açık olsun. Mektuplar bağlantısı senkronla kendiliğinden gelir; yeni cihazda yalnızca Google izni istenir. Şifre kilidi varsa yeni cihaz şifrenizi sorar. Bağlantıyı bir cihazdan kaldırırsanız senkron açıksa diğerlerinden de kalkar.
- Mektuplara en fazla 4 görsel eklenebilir; görseller gönderilmeden önce küçültülür (en uzun kenar 1100 px, yaklaşık 400 KB'a kadar) ve mektupla birlikte şifreli dosyada saklanır. Çok görselli mektuplar Drive'daki dosyayı büyütür. Her mektupta Kopyala, Alıntıla ve Sil düğmeleri vardır; Sil yalnızca sizden siler.
- Adını Ayarlar > Mektuplar > "Adımı değiştir" ile değiştirebilirsin; karşıdaki kişide mektup listesinde bu ad görünür.
