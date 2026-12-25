# Mahalle Kahvesi — proje notları (devir dosyası)

Son güncelleme: 20 Aralık 2026. Yeni bir sohbette ya da sohbet sıkıştırıldıktan sonra işe başlamadan önce bu dosya baştan sona okunur.

## 1. Çalışma kuralları (kullanıcının istekleri)

- Onay olmadan hiçbir işe başlanmaz. Kullanıcı bir şey söylediğinde önce yapılacaklar listesine eklenir, plan anlatılır, "yap" denince başlanır. Bu konuda defalarca uyardı.
- Kredi harcayan her işte (ElevenLabs görsel/ses vb.) önce kaç kredi gideceği ve kalan söylenir; onay yoksa harcanmaz, bitince harcanan ve kalan bildirilir.
- Her değişiklikten sonra etkilenen ekranlar telefon boyutunda, dikey ve yatay gezilir: kesilen yazı, örtülen ya da kaybolan buton, anlaşılmayan ekran aranır, düzeltilir, yeniden test edilir, kullanıcıya bildirilir.
- Sunucu (Supabase edge function / SQL) değişikliği için açık izin alınır.
- Güzelleme yok, gerçekçi ve doğru olan söylenir; yapılamayacak şeye "yapamam" denir.
- Çalışan oyunlar bozulmaz, kayıtlar silinmez, test edilmeyen şeye "test edildi" denmez.
- Şimdilik özel müzik/şarkı üretilmez.
- Kullanıcı sadece iPhone'dan çalışıyor, bilgisayarı yok. Cevaplar kısa, mobil uyumlu, Türkçe.

## 2. Genel kararlar

- Uygulama adı: Mahalle Kahvesi. Oyunlar: Okey (Normal, 101, Katlamalı), Pişti, Tavla, Batak, Papaz Kimde.
- Tema: loş, mum ışıklı, gerçekçi Türk kahvehanesi. Düğme/istatistik yığını değil, görsel olarak zengin arayüz.
- Oyunlar yatay; uygulama (Play Store) sürümünde Pişti dikey olacak.
- Oyun uzunlukları sabit: Tavla tek oyun, Batak ve Papaz Kimde tek el, Pişti 151'de biter. Papaz Kimde'de kart soldakinden çekilir, çiftler "Çiftleri at" butonuyla atılır.
- 4 kişilik oyunlarda sıra saat yönünün tersine.
- Açılışta her seferinde Online / İnternetsiz seçimi; Online kartında hesabın mini profili; arka plan hareketli.
- Logolar: büyük amblem giriş ekranında, yatay tabela offline menüde ve online ana ekranın tepesinde.

## 3. Online / offline

- Tamamen ayrı: çip, XP/seviye, istatistik birbirine yansımaz.
- Offline sadece internet yokken oynamak için. VIP, mağaza, avatar/çerçeve satın alma, Arka Masa yalnızca online.
- Giriş şimdilik misafir; Google ve Facebook girişi sonra.
- Hata/öneri bildirimleri: Yigit.sd.59@gmail.com.

## 4. Çip ekonomisi

- Başlangıç çipi 50.000. Çipler gerçek paraya çevrilemez. Masa havuzundan %5 kesinti.
- Ligler: Çaylak bahis 5.000 (5k–75k çip), Esnaf 10.000 (75k–200k), Ağa 20.000 (200k–450k), Paşa 50.000 (450k–1M), Sultan 100.000 (1M üstü). Sınırlarda küçük tolerans. Lig kuralı özel masada da geçerli.
- Günlük ödül 7 gün artan: 10.000 / 11.000 / 12.000 / 13.500 / 15.000 / 17.500 / 25.000.
- Şans Çarkı: ödül büyüdükçe olasılık düşer.
- Menüye dönüşte her 3 seferde bir reklam; "Devam et"te reklam yok.
- Arkadaşa çip gönderme: seçenekler 5.000 ve 10.000, günde toplam en fazla 15.000. Günlük bedava 1.000'lik hediye de var.
- Kullanıcı kararı (23 Ara): Hızlı masa ve Yılbaşı etkinliği istenmedi, kaldırıldı; 2-3 kişilik okey yapılmayacak.
- Online bahis kuralı (23 Ara): masada birbirine kaybedebilecek en az 2 gerçek oyuncu yoksa (sadece botlarla) el bahissiz oynanır, çip ortaya konmaz, XP verilir. Havuz = gerçek oyuncuların koyduğu çip; kazanan gerçek oyuncular %95'ini paylaşır, bot kazanırsa herkese iade. Elden kaçan oyuncu mağlup sayılır. Sunucuda `BOT_STAKE=false` ile açılıp kapanır.
- Haftalık sıralama (pazartesi yenilenir): ilk 3'e 250.000 / 150.000 / 100.000, 4–10. sıraya 40.000 çip. Arkadaşlar sekmesi de var.
- Günlük turnuva: giriş 10.000 çip (23:00'e kadar), havuz 100.000 + girişler; gece ilk 5 paylaşır (%40/25/15/12/8). 3 kişiden az katılırsa iade. Sadece gerçek oyunculara karşı eller puan getirir.
- Çanak Okey: her elde çanağa küçük pay (bahsin %10'u) eklenir; okey atarak biten çanağı alır.

## 5. Mağaza (online, satış açılana kadar "Yakında")

- İlk alım teklifi: 75.000 çip — 9,99 TL (tek sefer).
- Küçük 50.000 — 19,99 TL · Orta 150.000 — 49,99 TL (+%20) · Büyük 400.000 — 119,99 TL (+%33) · Mega 1.000.000 — 249,99 TL (+%60, En popüler) · Ultra 3.000.000 — 649,99 TL (+%85) · Efsane 10.000.000 — 1.749,99 TL (+%130).
- Pişti'de Klasik deste ücretsiz; Sultan, Safir, Lapis, Zümrüt desteleri ve tavla takımları paralı, çarktan çıkmaz.
- Avatar ve çerçeveler online çiple alınır (sunucu: `cos_buy`, `cos_items`, `profiles.cos`); online seviye kilitleri açar.

## 6. VIP

- Yalnızca online, 50 seviye. 1 TL = 1 VP; ekranlarda "TL" yazmaz. Eşikler `vip_cfg` tablosunda, kolayca değişir.
- Her seviyenin günlük çip ödülü (1000 × (seviye+1)); VIP'lere dumanlı özel çerçeve.
- VIP salonu ve reklamsız oyun yok.

## 7. Online masalar

- Hızlı oyun ve özel masa (kodla katılma, istenen yere oturma).
- Arkadaşlarla özel mesaj (sadece arkadaşlar, küfür filtresi, engelleme, şikâyet).
- Uygulama kapalıyken bildirim (web push): Ayarlar > "Telefon bildirimi" açılınca abonelik online hesaba kaydedilir; arkadaş mesajı, masa daveti ve hediye gelince bildirim gider (aynı kişiden aynı türde 45 sn'de bir, kişi oyundaysa gitmez). iPhone'da yalnızca "Ana Ekrana Ekle" ile açılan uygulamada çalışır. VAPID özel anahtarı Supabase function secret `VAPID_JWK` (yerel kopya `/root/.vapid/`, repoya konmaz); genel anahtar index.html'de.
- Online'a ilk girişte Kullanım Koşulları onayı; profilde "Hesabımı sil" (online her şey silinir). Sayfalar: kosullar.html, gizlilik.html, hesap-sil.html.
- Özel masada "+ Bot ekle"; masa sahibi kırmızı ✕ ile bot/oyuncu çıkarır. "Masayı kapat" yok, sadece "Ayrıl".
- Sahip ayrılınca masa rastgele bir gerçek oyuncuya geçer; kimse kalmazsa kapanır. Kodla gelen arkadaş botun yerine oturur.

## 8. Arka Masa (yalnızca online)

- Online ana ekranda Hızlı Oyun'un solunda belirgin bordo buton, "Yeni" rozetli.
- Zar Atmaca (7 tahmin, açık ödemeler, kasa ~%8) ve Mayın Tarlası (1–24 bomba, çarpan = adil oran × 0,94, tek oyunda en fazla 10M kazanç).
- El başına en fazla 100.000 çip; günlük kayıp sınırı YOK (kullanıcı kararı).
- Sonuçlar sunucuda (`zar_play`, `may_start`, `may_open`, `may_cash`; kayıt `side_log`, `mayin`).
- Karar verilmemiş öneri: gerçek parayla satış açılınca Arka Masa'ya "oranlar açık" bilgilendirmesi eklemek.

## 9. Kullanıcının hesabı

- ADMİN, ID KH-952D35: seviye 100, VIP 50, bütün online başarımlar açık, ~50 milyon online çip. Adı ADMİN kalacak.
- Diğer bütün hesaplar test hesabı; sıralamada gizli (`hidden=true`).

## 10. Bekleyen işler

25 Aralık 2026'da biten büyük tur (yeni özellik değil, mevcutların iyileştirmesi; kullanıcı onayıyla):

- [x] Okey taşları, ıstaka, masa: fildişi oyma rakamlı taş, ahşap ıstaka, bordo masa. Sıra oyuncudayken rakipler küçülüp masada kalır.
- [x] Gerçek 3D zar (WebGL, `ZAR3`): Zar Atmaca ve Tavla. Sonuç yine sunucudan gelir, fizik önce hesaplanır, yüzler sonuca göre yerleşir.
- [x] Gerçek kayıt sesler: tek dosya `img/ses/ses.mp3` (tablo `SND.SPR`), kodla üretilen sesler yedek.
- [x] Botlar: Batak'ta kart sayan `BAI`, Tavla'da küçük sinir ağı `TVAI`. İnternetsizde Kolay/Orta/Zor gerçekten farklı. Online'da seviye yok, tek "normal insan" seviyesi ve değişken düşünme süresi (sunucu v27). Zorluk ayarı yalnızca internetsizde görünür.
- [x] Tek sohbet düğmesi + ince şerit (5 tepki, 3 ikram, 4 söz, kendi mesajı); "Masadakiler" duraklat menüsünde. Bot balonları tek tek, boş yerde, seyrek.
- [x] Kazanma tacı isimleri kapatmıyor; Papaz yazısı; kart dağıtma (`dagit`); 9 puntodan küçük yazı kalmadı (bütün masalar ve pencereler ölçüldü).
- [x] Online ana ekran: Görevler (Başarımlar sekmesi), Sıralama (Turnuva sekmesi), Arkadaşlar, Posta (Hediyeler/Bildirimler), Ayarlar (yardım, hata bildir, girişe dön); Özel masa tek pencere (kur / kodla katıl).
- [x] İnternetsiz pencereler online'daki ahşap çerçevede; internetsiz markette çip paketi yok, vitrin var.
- [x] Bot yüz ifadeleri (`yuz`, `yzU`; Hüseyin e2, Fadime k2, Kemal e8): masada ve sonuç penceresinde güler/kızar; bu avatarı seçen oyuncuda da çalışır.
- [x] Şans Çarkı: GPT çerçevesi (`cark_cerceve.webp`) + dönen yüz (`cark_yuz.webp`), internetsiz ve online aynı.
- [x] Salon masaları: masanın ortasında duran süs kaldırıldı; Okey'de altın çizgi masanın kenarını izler.
- Yapılmayacak: Pişti anına reklamdaki gibi patlama (reklam bilerek abartılı, kullanıcı oyunda istemedi).

1. GPT görselleri: 53 görsellik prompt listesi Claude Docs'ta ("Mahalle Kahvesi görsel prompt listesi"). Kullanıcı ChatGPT'de üretip numarasıyla gönderecek; gelenler oyuna yerleştirilip bütün ekranlar tek tarza getirilecek.
2. Play Store hazırlığı: PWA/uygulama paketi (PWABuilder), mağaza metinleri, ekran görüntüleri, yaş derecelendirme cevapları. Kapak (1024x500) ve ikon (512) hazır. Manifest, ikonlar ve internetsiz açılış (service worker, `sw.js`) hazır; gizlilik/koşullar/hesap silme sayfaları hazır.
3. Kullanıcı tarafı: Google Play geliştirici hesabı; 12+ Android'li testçiyle 14 günlük kapalı test (15–20 kişiyle başlamak önerildi).
4. Sonraya: Google Play ödeme sistemi, gerçek reklamlar, Google/Facebook girişi.

## 11. Teknik bilgiler

- Oyun tek dosya: `index.html` (çalışma kopyası `/home/claude/oyun/index.html`, görseller `img/`). Global API `K`; sahne 960×540, dikeyde döner.
- Yayın: GitHub Pages — https://panzer7159.github.io/mahalle-kahvesi/ (repo `PanzEr7159/mahalle-kahvesi`). Online yalnızca burada çalışır; claude.ai artifact'ında (slug `0e3decb2-41e2-4fe4-b72b-1e6fdd0ad53b`) CSP yüzünden online açılmaz.
- Commit'ler PanzEr7159 adına; sonuna Co-Authored-By ve Claude-Session satırları.
- Sunucu: Supabase projesi `pogvjvlgitrgszzkenym`. Edge function `okey` (dosyalar `/home/claude/srv`: index.js, engine.js, batak.js, pisti.js, tavla.js, papaz.js), en son v27 (25 Ara: insan gibi botlar). Yayınlama: `/home/claude/srv/deploy.sh`, yalnızca kullanıcı onayıyla. SQL dosyaları da `/home/claude/srv` altında (schema4/5, me5, cos6, side7, eco10/11, feat12–16, tzfix…). Tarih kullanan bütün SQL fonksiyonlarında `SET timezone 'Europe/Istanbul'` olmalı (CREATE OR REPLACE bunu siler, her seferinde yazılmalı).
- `sw.js` ve `manifest.webmanifest` `/tmp/qa/mksw.py <site_dizini>` ile üretilir; index.html her değişince yeniden üretilmeli.
- Erişim anahtarları repoda tutulmaz; service_role anahtarı hiçbir yolla alınmaz, veritabanı şifresi paylaşılmaz.
- Testler: Playwright, `/tmp/qa` (yedeği `/home/claude/yedek/araclar`): `pen.py` bütün pencereler (kesik düğme, taşma, küçük yazı), `y_yazi.py` masalar, `end2.py` sonuçlar, `oto.py`/`oto3.py` internetsiz oyunları kendi oynatır.
- Online testler canlı sisteme dokunmadan yapılır: `/home/claude/yedek/yerel/yerel.mjs` canlı şemanın kopyasını (PGlite) ve gerçek sunucu kodunu bilgisayarda çalıştırır; `onl.py oyun:mod insan=2` iki oyunculu uçtan uca oynatır, `onl_pen*.py` online pencereleri dener. Canlıda test hesabı açılmaz.
