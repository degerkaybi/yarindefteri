# Yarın Defteri

**Sade, katmanlı, telaşsız.** · *Simple, layered, unhurried.*

[**Uygulamayı açın · Open the app**](https://degerkaybi.github.io/yarindefteri/)

<img src="icon-512.png" alt="Yarın Defteri" width="96">

---

## Türkçe

Yarın Defteri, kâğıt defterde sürekli karşılaşılan iki yorucu durumdan doğdu: ertelenen bir görevi her seferinde yeniden yazmak ve tekrar eden işleri de her seferinde baştan yazmak. Burada bir görevi bir kez yazarsınız; ertelemek için sürükler ya da tek dokunuşla yarına, haftaya ya da aya taşırsınız, yeniden yazmanız gerekmez. Tekrar eden işler için rutinler vardır. Gün, hafta, ay, yıl ve 10 yıllık sayfalar aynı işe farklı ölçeklerden bakar.

**Neler var**
- Katmanlı sayfalar: gün, hafta, ay, yıl, 10 yıl ve zamansız notlar (∞)
- Projeler, alt adımlar ve adım grupları
- Günlük, kategorili notlar, link arşivi (gruplar, platform süzgeci, “izlendi” işareti)
- Rutinler, tekrar ve hatırlatıcılar
- İsteğe bağlı Mektuplar: iki kişi arasında, kendi Drive’larınız üzerinden şifreli mektuplaşma
- Simgeler üst barda, bir panelde ya da başparmak hizasında altta; ayarlardan siz yerleştirirsiniz
- Google Drive ile isteğe bağlı eşitleme, internet yokken beklemeye alınır
- Türkçe ve İngilizce arayüz, açık ve koyu tema
- Telefona uygulama gibi kurulur (PWA), çevrimdışı çalışır

**Gizlilik:** Verileriniz yalnızca cihazınızda durur; hesap ve sunucu yoktur. İsteğe bağlı Google Drive eşitlemesi yalnızca uygulamaya ait gizli bir klasörü kullanır ve parolayla şifrelenebilir. İsteğe bağlı Mektuplar da yalnızca sizin seçtiğiniz iki dosyaya erişir ve mektuplar tarayıcıda şifrelenir. Ayrıntılar: [Gizlilik Politikası](https://degerkaybi.github.io/yarindefteri/gizlilik.html) · [Kullanım Şartları](https://degerkaybi.github.io/yarindefteri/sartlar.html)

## English

Yarın Defteri ("Tomorrow's Notebook") grew out of two tiring things about paper notebooks: rewriting a postponed task every single time, and rewriting recurring tasks from scratch again and again. Here you write a task once; to postpone it you drag it, or tap once to move it to tomorrow, next week or next month, with no rewriting. Routines handle the things that repeat. The day, week, month, year and 10-year pages look at the same work from different scales.

**Features**
- Layered pages: day, week, month, year, 10 years, plus timeless notes (∞)
- Projects with sub-steps and step groups
- Journal, notes in categories, link archive (groups, platform filter, “watched” mark)
- Routines, repeats and reminders
- Optional Letters: encrypted correspondence between two people through your own Drives
- Icons in the top bar, in a panel, or at thumb height at the bottom; you place them in settings
- Optional Google Drive sync, held back while you are offline
- Turkish and English interface, light and dark themes
- Installs on your phone like an app (PWA) and works offline

**Privacy:** your data stays on your device; there is no account and no server. Optional Google Drive sync uses only a hidden app-specific folder and can be password-encrypted. Optional Letters reach only the two files you pick, and letters are encrypted in the browser. Details: [Privacy Policy](https://degerkaybi.github.io/yarindefteri/gizlilik.html#en) · [Terms](https://degerkaybi.github.io/yarindefteri/sartlar.html#en)

## Teknik notlar · Technical notes

- Derleme adımı yok: uygulama tek bir `index.html` dosyası (vanilla HTML/CSS/JS). · No build step: the app is a single `index.html` (vanilla HTML/CSS/JS).
- Veri: `localStorage` + `IndexedDB` (görseller). · Data: `localStorage` + `IndexedDB` (images).
- Eşitleme: Google Identity Services + Drive `appDataFolder`, isteğe bağlı AES-GCM şifreleme. Mektuplar: Drive `drive.file` kapsamı + Google Picker; kurulum için bkz. `MEKTUPLAR-KURULUM.md`. · Sync: Google Identity Services + Drive `appDataFolder`, optional AES-GCM encryption. Letters: Drive `drive.file` scope + Google Picker; see `MEKTUPLAR-KURULUM.md` for setup.
- `sw.js` çevrimdışı önbellek sağlar. · `sw.js` provides the offline cache.
- Yerelde çalıştırmak için klasörü herhangi bir statik sunucuyla açın (ör. `python3 -m http.server`). · To run locally, serve the folder with any static server (e.g. `python3 -m http.server`).

## Lisans · License

**TR:** Kaynak kod [PolyForm Noncommercial 1.0.0](https://polyformproject.org/licenses/noncommercial/1.0.0) lisansıyla açıktır: kişisel kullanım, eğitim, araştırma, hobi ve kâr amacı gütmeyen kurumlar gibi **ticari olmayan** her amaç için serbesttir. Satmak, ücretli ürün/hizmete katmak veya gelir elde etmek için kullanmak ya da dağıtmak (değiştirilmiş olsa bile) izne bağlıdır. "Yarın Defteri" adı, simge ve tanıtım filmi lisansın dışındadır, © 2026 Kaybid. Başka kullanımlarda atıfta bulunmanız çok sevindirir.

**EN:** The source is available under the [PolyForm Noncommercial 1.0.0](https://polyformproject.org/licenses/noncommercial/1.0.0) license: free for any **noncommercial** purpose, including personal use, education, research, hobby projects and non-profits. Selling it, bundling it into a paid product or service, or using or distributing it (even modified) to earn income needs permission. The name "Yarın Defteri", the icon and the intro film are not covered, © 2026 Kaybid. In any other use, a credit is much appreciated.

İzin için / For permission: [kaybid.live](https://kaybid.live) · [@kaybid](https://instagram.com/kaybid) · Bkz. / See [LICENSE](LICENSE)

Tasarım ve geliştirme · Design & development: [Kaybid](https://kaybid.live) · [@kaybid](https://instagram.com/kaybid)
