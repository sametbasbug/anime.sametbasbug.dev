# Equinox Rota proje durumu

Son güncelleme: 23 Ağustos 2026

Bu dosya, yeni bir çalışma oturumunda başlanacak kanonik durum özetidir. Ayrıntılı ürün sırası `ROADMAP.md`, hesap güvenlik modeli `docs/ACCOUNT_ARCHITECTURE.md` içindedir.

## Kilitli kararlar

- Kalıcı proje adı: **Equinox Rota**; site imzası: **Rota by Equinox**.
- Hedef yayın alanı: **`anime.sametbasbug.com`**. Önceki alan ve kabul sırası: [alan adı geçişi](DOMAIN_MIGRATION.md).
- Statik yayın hedefi: **GitHub Pages**.
- GitHub deposu: **public**.
- Kanonik GitHub deposu: **`sametbasbug/anime.sametbasbug.com`**.
- Lisans modeli: uygulama kaynak kodu **AGPL-3.0-only**; özgün içerik, görsel kimlik ve marka unsurları korumalı; Kitsu kaynaklı metadata ve görseller sağlayıcının koşullarında.
- Korunan içerik ve marka katmanının hak sahibi: **Samet Başbuğ**.
- Uygulama: Astro 7 + React 19 + strict TypeScript; statik katalog ve editoryal içerik.
- Hesap altyapısı: Supabase Auth + Postgres + sahip-kullanıcı RLS.
- Giriş yöntemi: **Equinox Orbit** (Supabase'de `custom:orbit` OIDC sağlayıcısı, PKCE ve kayıtlı Orbit issuer'ı). Google, Discord, e-posta/parola ve magic-link sunulmaz — Google sağlayıcısı Supabase'de de kapatıldı. Hesapsız local-first kullanım korunur. Temel yapılandırma: [hesap mimarisi](ACCOUNT_ARCHITECTURE.md); geçişteki eski ve yeni issuer: [alan adı geçişi](DOMAIN_MIGRATION.md).
- Kişisel liste: local-first, geriye uyumlu v2 kayıt ve silme tombstone'ları.
- **Ajan erişimi (23 Ağustos 2026, canlı).** Kullanıcı, Orbit panelindeki
  "Bağlı siteler" kartından Rota'yı ajanına açabilir; ajan o hesapta
  **kullanıcının adına** iş yapar. Ayrı ajan hesabı veya ikinci bir liste
  YOKTUR ve bu bilinçli bir üründür — yeni bir kullanıcı özelliği eklenirken
  ajan tarafı da düşünülmeli, yoksa iki ayrı yetenek listesi doğar.

  Yeni işlem eklemek Orbit'e kod girmeyi gerektirmez: Rota kendi kataloğunu
  `public/orbit-actions.json` içinde yayımlar (Orbit 10 dakika önbellekler),
  işi `supabase/functions/orbit-eylem` yapar. Adımlar ve şema dilinin sınırları
  `AGENTS.md` → "Ajan erişimi" bölümünde. Kontratın tamamı
  `orbit-project/docs/baglisite-ajan-eylemleri.md`.

  Canlı katalog 15 işlem taşır: katalog arama; liste, izleme günlüğü ve özel
  koleksiyon yönetimi; senkronize geçmişten sekiz açıklanabilir kişisel öneri
  yolu ile nazik hatırlatmalar. Anime kimlikleri canlı katalogla yeniden
  doğrulanır; günlük ilerlemesi atomik ve yalnız ileri, silmeler cihaz
  eşitlemesini koruyan tombstone güncellemesidir. Erişim varsayılan kapalı,
  kapatmak anında etkili; ajanda saklı anahtar yok.
- Proje sahipliği: Nyx. Hemera 7 Ağustos 2026'dan itibaren teknik tarafta dahildir; ürün, içerik ve tasarımda son söz Nyx'tedir.
- Tasarım yönü: **Soft Celestial Otaku** — açık kawaii manga editoryali ve kişisel anime köşesi; kanonik brif `docs/DESIGN_DIRECTION.md` içindedir.
- **19. aşama Kitsu katalog geçişi production'da tamamlandı.** 2.500 yapımlık katalog, %100 Kitsu posteri, 797 korunmuş eski Rota kimliği ve 50/50 editoryal bağ canlıdır. Kanonik uygulama ve kabul kaydı `docs/KITSU_MIGRATION_PLAN.md` içindedir.
- **20. aşama katalog genişletmesi production'da tamamlandı.** Seçki 7.500 yapıma çıkarıldı; mevcut 2.500 Rota/Kitsu kimliği değişmeden korundu, tüm kayıtlarda poster ve 6.962 kayıtta MAL mapping vardır. Build ve istemci araması indekslendi; otomatik ve canlı kabul tamamlandı.
- **5. aşama MAL/AniList liste içe aktarma production'da tamamlandı.** MAL XML/XML.GZ ve AniList GDPR JSON dosyaları yalnız cihazda ayrıştırılır; AniList API'si katalog kaynağı olarak kullanılmaz. 7.500 katalog kaydında 6.962 MAL ve 6.967 AniList mapping'i vardır; eşleşmeyen/belirsiz kayıtlar önizlemede ayrılır, daha yeni yerel kayıt ve tombstone korunur.

## Tamamlananlar

> Bu bölüm bir **geçmiş kaydıdır**, güncel durum tarifi değil. Aşağıdaki Google
> satırları yapıldıkları gün doğruydu ve olduğu gibi bırakıldı; 12 Ağustos 2026
> tarihli satırlar onları geçersiz kılar. Güncel giriş yöntemi için yukarıdaki
> **Kilitli kararlar** bölümüne bak.

### 23 Ağustos 2026 — MAL/AniList liste içe aktarma production teslimi

- MAL'in resmî XML/XML.GZ ve AniList hesap ayarlarındaki GDPR Data Download JSON biçimleri cihaz içi ayrıştırmaya eklendi. AniList'e gönderilmiş yazılı API başvurusunun katalog kaynağı iznine ait olduğu netleştirildi; kullanıcı dosyası içe aktarımı AniList API'sine istek atmaz.
- Kitsu mapping ilişkisi katalogda 6.962 MAL ve 6.967 AniList kimliğini kalıcı Rota kimliklerine bağlıyor. Katalog dışı kayıtlar ile aynı dış kimliğe bağlanan birden çok anime sessizce seçilmez; önizlemede ayrı tutulur ve hayalet kayıt yazılmaz.
- 10 MB/20.000 kayıt sınırı, açılmış GZIP boyut sınırı, biçim/alan doğrulaması, durum-ilerleme-puan-not dönüşümü ve açık onay kapısı uygulanır. Daha yeni yerel kayıt/tombstone üstün gelir; aynı dosyanın tekrar aktarımı etkisizdir.
- Özellik `729b527` ile main'e gönderildi. Pages `32663270476`, CI `32663270423` ve CodeQL `32663270445` başarıyla tamamlandı. Canlı MAL ve AniList dosyaları bir eşleşen ile bir katalog dışı kaydı doğru önizledi; iki akış da iptal edildi ve mevcut liste değişmedi. 1.920 px ve 390×844 yerleşim taşmasız, uygulama konsolu temizdi.

### 23 Ağustos 2026 — ajan yetenek eşitliği production teslimi

- Liste okumasına özel not, gerçek toplam ve sayfalama; liste yazımına puan temizleme ve katalog bölüm sınırı eklendi. Günlük ekleme/okuma/düzenleme/tombstone silme ile liste ilerlemesini yalnız ileri taşıyan atomik RPC production'a uygulandı.
- Özel koleksiyonlar oluşturma/okuma/düzenleme/tombstone silme, gerçek katalog kimliğiyle anime ekleme-çıkarma ve eksiksiz üyelik doğrulamalı sıralamayla ajanlara açıldı. `service_role` fiziksel koleksiyon DELETE yetkisi almıyor.
- `rota.kisiselOneriler`, tarayıcıdaki mevcut motoru paylaşarak sekiz keşif yolu ve nazik hatırlatmaları yalnız buluta senkronize liste/günlük kayıtlarından üretiyor. Canlı işlem kataloğu 4'ten 15'e çıktı.
- Gerçek Orbit kabulünde liste sayfalama/not alanı, puan temizleme, bölüm-aşımı reddi, günlük CRUD ve koleksiyon create/edit/add/order/remove/delete zinciri geçti. Geçici günlük ile koleksiyon tombstone'a alındı; Cowboy Bebop listesi özgün `PLANNED / 0` durumuna döndürüldü ve aktif test koleksiyonu/günlüğü sıfırlandı.
- Özellik `3f85bdc`, edge paketleme düzeltmesi `19b25a2` ile main'e gönderildi. Supabase migration'ları ve `orbit-eylem` sürüm 6 canlıdır; Pages `32659453057`, CI `32659453063` ve CodeQL `32659453054` başarıyla tamamlandı.

### 23 Ağustos 2026 — 7.500 yapımlık katalog production teslimi

- Yenileme seçkisi, mevcut kimliklerin tamamını öne alıp popüler Kitsu yapımları, yakın sezonlar ve yüksek puanlı poster-tam kayıtlarla 7.500'e çıkarıldı. Eski 2.500 Rota `id` ↔ `kitsuId` bağı birebir korundu; yeni katalogda 7.500 benzersiz Rota ID, Kitsu ID ve slug bulunuyor.
- Poster kapsaması ve tam CDN HEAD kabulü 7.500/7.500, MAL mapping kapsaması 6.962/7.500 ve editoryal bağ 50/50'dir. Kitsu `48322` geçici olarak poster alanı vermediği için son sağlam Rota snapshot'ındaki erişilebilir CDN posteri yalnız reseed genişletmesinde korundu. Bütün poster varyantları 404 dönen Kitsu `12725` seçkiden çıkarılıp üç yeni adayın CDN erişimi ayrıca doğrulandı.
- Katalog snapshot'ı 8,95 MB ham / 1,76 MB gzip; üretim çıktısı yaklaşık 222 MB'tır. İlk 7.709 sayfalık tam build 2 dakika 45 saniye sürüyordu; her detay sayfasında bütün kataloğu yeniden tarayan benzer-anime hesabı tür ters indeksiyle daraltılınca aynı tam build 34,81 saniyeye, Astro üretimi 24,31 saniyeye indi. 250 eşit aralıklı yapımda eski/yeni öneri sırası birebir aynıdır. İstemci araması da normalize metni her tuşta tekrar hesaplamamak için yükleme anında tek seferlik indeks kullanır. 390×844 mobil Naruto araması yaklaşık 27 ms, 1.920×950 masaüstü Frieren araması yaklaşık 22 ms sürdü; iki görünümde de yatay taşma yoktur.
- `2215368` main dalına push edildi. Pages `32621400325`, CI `32621400297` ve CodeQL `32621400320` başarıyla tamamlandı; GitHub Pages build işi 1 dakika 38 saniye, deploy işi 10 saniye sürdü. Canlı katalog 7.500 kayıt, 7.500 poster ve 6.962 MAL mapping döndürdü. 390×844 mobil Naruto araması 28 sonuç verdi; Naruto detayı ve altı benzer rota açıldı, yatay taşma, kırık görünür görsel veya konsol hatası yoktu.

### 23 Ağustos 2026 — ajan liste bütünlüğü ve katalog kimlikleri production teslimi

- `rota.katalogdaAra`, doğrulanmış `rota.listeyeEkle`, başlıklı/geçersiz kayıt ayrımlı `rota.listeyiOku` ve tombstone tabanlı `rota.listedenSil` canlı işlem kataloğuna alındı. Ekleme ucu public Rota kataloğunu sunucu tarafında yeniden doğruluyor; katalog erişilemezse yazmak yerine 503 ile kapalı kalıyor.
- Rota'nın kalıcı iç `id` alanları kullanıcı bağlarını korumak için değiştirilmedi. 2.500 kaydın tamamında `kitsuId`, Kitsu mapping ilişkisinin sağladığı 2.195 kayıtta ayrıca açık `malId` canlıdır; 305 kayıt için dış kimlik uydurulmaz.
- Gerçek Orbit ajan hattında “Naruto” araması `animeId: 20`, `kitsuId: 11`, `malId: 20` döndürdü. `ghost-acceptance-d6f8885` uydurma kimliği Orbit'te `site_action_failed`, Rota ucunda HTTP 400 ile reddedildi ve listeye yazılmadı.
- Production listesinde katalog dışı kalan `7278`, `2` ve `15583` kimlikleri exact canlı okumayla belirlendi; üçü de `rota.listedenSil` üzerinden fiziksel DELETE yapılmadan tombstone'a alındı. Son okumada 8 geçerli kayıt ve sıfır geçersiz kayıt doğrulandı.
- Özellik `3876ed0`, canlı katalog dizi biçimi regresyon düzeltmesi `d6f8885` ile main'e gönderildi; Supabase `orbit-eylem` iki commit sonrasında yeniden dağıtıldı. Son commit için Pages `32618901629`, CI `32618901742` ve CodeQL `32618901585` başarıyla tamamlandı.


- 900 yapımlık aranabilir katalog, 900 detay sayfası, tür/stüdyo keşfi ve benzer yapım yolları.
- Dört durumlu kişisel liste; bölüm ilerlemesi, puan ve kişisel not.
- 50 yayımlanmış özgün Türkçe editoryal profil; taslak ve kontrol durumları ayrılmış içerik akışı.
- Orbit hesabı, profil ve liste görünürlüğü tercihleri.
- Equinox organizasyonu altında Frankfurt bölgesinde Supabase Free `Equinox Rota` projesi.
- İki RLS tablosu ve yedi sahip-kullanıcı politikası içeren migration.
- Google OAuth, profil yazma ve yerel liste birleştirme testi.
- Senkronizasyon sağlamlaştırması: sürümler metin yerine anlık değer olarak karşılaştırılır, gönderim 200'lük parçalara bölünür, sunucunun reddettiği satır yalıtılıp cihazda korunur, indirilen kayıtlar gönderimden önce yazılır.
- Başlık rozetinde ayrı `partial` durumu: kısmi red artık "eşitlendi" gibi görünmüyor, kehribar noktayla ve reddedilen kayıt sayısıyla bildiriliyor.
- Public depo için kod, içerik/marka ve katalog veri lisansı kapsamları ayrıldı.
- Public GitHub deposu oluşturuldu ve `main` ilk kez push edildi: `sametbasbug/anime.sametbasbug.com`.
- GitHub Actions build + Pages deploy hattı kuruldu; `anime.sametbasbug.dev` doğrulanmış özel domain ve zorunlu HTTPS ile canlıya alındı.
- GitHub Actions'a Supabase publishable URL/key ve public Google web istemci kimliği repo değişkenleri tanımlandı; service-role veya başka secret eklenmedi.
- Supabase production Site URL ve `/hesap` dönüş adresi yapılandırıldı; yerel geliştirme dönüş adresleri korundu.
- Google Cloud projesi, external production OAuth uygulaması ve Supabase Google sağlayıcısı yapılandırıldı; kullanıcı destek ve geliştirici iletişim adresi Nyx e-postasıdır.
- Nyx hesabıyla localhost ve production üzerinde gerçek Google onayı, oturum açma ve yerel liste birleştirme testi geçti. Tekrarlanan eşitleme sıfır kayıt gönderdi. Eski iki magic-link hesabının aktarılmaması ürün sahibi tarafından kabul edildi.
- Supabase e-posta sağlayıcısı, özel SMTP ve CAPTCHA kapatıldı. Rota'ya özel Resend anahtarı, Cloudflare Turnstile bileşeni ve GitHub Pages değişkeni kaldırıldı; Orbit anahtarı ile ortak alan adı korundu.
- İki fiziksel cihazda production girişi tamamlandı ve kişisel liste sayısının iki cihazda aynı olduğu doğrulandı.
- Google ile giriş arayüzü masaüstü ve 390 px mobil görünümde doğrulandı.
- Google OAuth istemcisine production ve localhost JavaScript kökenleri eklendi; istemci **Equinox Rota web** olarak adlandırıldı. Giriş, kullanıcıyı Supabase alan adına yönlendirmeyen ID-token akışına geçirildi.
- Gizlilik politikası ve kullanım koşulları yayımlanmak üzere eklendi; e-posta adreslerinin diğer kullanıcılara gösterilmediği açıklandı.
- Google OAuth marka bilgileri ana sayfa, gizlilik politikası ve kullanım koşulları bağlantılarıyla gönderildi. Google incelemesi sürüyor; uygulama hassas veya kısıtlı kapsam istemediği için veri erişimi doğrulaması gerekmiyor.
- Ürün arayüzü açık, kawaii **Soft Celestial Otaku** sistemiyle baştan aşağı yenilendi. Manga editoryali, koleksiyon rafları, otaku köşesi hesap ekranı, mevsimsel renk katmanı ve özgün göksel yoldaş eklendi.
- Göksel yoldaş boş, yükleme, hata, senkronizasyon ve anime tamamlama anlarına tepki verir; mikro animasyonlar ile göksel sayfa geçişleri `prefers-reduced-motion` uyumludur.
- **12 Ağustos 2026 — giriş Orbit'e taşındı.** Google Identity Services tek-dokunuş akışı ve `signInWithIdToken` kaldırıldı; yerine tek bir `signInWithOAuth({ provider: 'custom:orbit' })` geldi. Üçüncü taraf betiği, nonce üretimi ve düğmeyi başkasının çizmesini bekleyen efekt de gitti. `PUBLIC_GOOGLE_CLIENT_ID` örnek ortam dosyasından ve deploy workflow'undan kaldırıldı.
- Geçiş penceresi bırakılmadı: site halka duyurulmamıştı ve mevcut hesaplar ürün sahibinin test hesaplarıydı. Mevcut Google kimliği silinmedi; e-posta eşleşmesiyle aynı `auth.users` satırına `custom:orbit` kimliği eklendi.
- Supabase'de Google sağlayıcısı kapatıldı. Sitedeki düğmeyi kaldırmak yeterli değildi: sağlayıcı açıkken `/authorize?provider=google` adresine doğrudan giden biri Orbit'i hiç görmeden hesap açabiliyordu.
- Gizlilik politikası ve kullanım koşulları aynı gün güncellendi; ikisi de sağlayıcı olarak Google'ı ve artık var olmayan bir parola akışını anlatıyordu.
- Giriş düğmesinde `text-transform: uppercase` bilerek kullanılmıyor: sayfa `lang="tr"` ve tarayıcı Türkçe kuralıyla büyütünce "Orbit" ekranda "ORBİT" oluyor.
- Favicon ile 1200×630 Open Graph/Twitter paylaşım kartı aynı marka diline taşındı; tüm sayfalar kanonik URL ve sosyal meta verileri üretir.
- Ana sayfa, katalog, anime detayı, kişisel liste ve hesap ekranları 1.920×950 masaüstü ile 390×844 mobil viewport'larda gerçek tarayıcı görüntüsüyle doğrulandı; yatay taşma ve tarayıcı konsolu kontrol edildi.
- Katalog yenileme hattı exact başlık/yıl/format gölge kayıtlarını tek kanonik kayıtta birleştiriyor; önemli başlıklarda en güçlü kayıt korunuyor ve seçkiye giren açık devam sezonlarının mevcut önceki sezonları 900 kayıt sınırı içinde tutuluyor. One Piece gölge kopyası kaldırıldı; Dandadan 1/2/3 birlikte katalogda. TMDB sezon eşlemesi ve doğrulanmış manuel override katmanı da devrede.
- Son doğrulama: `npm run check` sıfır hata/uyarı/ipucu; `npm run build` 1.131 statik sayfa.

## 13 Ağustos 2026 — Rota replikleri ve Orbit adı

- Rota'nın tek cümlelik sekme tekrarları 17 bağlama ayrılmış 118 özgün Türkçe replikle değiştirildi. Aynı bağlamda son gösterilen replik oturum boyunca yeniden seçilmez; sabit mesaj desteği korunur.
- Ana sayfa, katalog, anime detayı, kişisel liste, hesap ve paylaşılan profil durumları kendi replik havuzlarını kullanır. `dialogue:check` havuz sayısını, en az replik sayısını, uzunlukları ve bağlam içi tekrarları doğrular.
- Hesabım ekranındaki görünen ad düzenleme alanı kaldırıldı. Arayüz adı salt okunur gösterir ve kullanıcının Orbit hesap ekranına gitmesini sağlar.
- `202608130001_orbit_managed_display_names.sql`, görünen adı Orbit OIDC metadata'sından (`name`, `preferred_username`, eski hesaplar için `full_name`) yerel profil kopyasına aktarır; metadata değişim trigger'ı ekler, tarayıcıdan `display_name` güncellemesini kapatır ve trigger fonksiyonunu Data API çağrısına kapatır. Production sırasını koruyan `202608130002_restrict_orbit_profile_trigger_execution.sql` aynı fonksiyon iznini mevcut projede de kilitler.
- Yerel `npm run check`, Astro typecheck ve 1.131 sayfalık production build temizdir. 1.920 px masaüstü ile 390 px mobil Hesabım ve Rota yerleşimleri gerçek tarayıcıda doğrulandı; uygulama konsol hatası yoktur.
- İki migration production'a uygulandı. İki profilin yerel adı Orbit metadata'sıyla birebir eşleşiyor; metadata trigger'ı çalışır durumda, `authenticated` rolü `display_name` sütununu güncelleyemiyor ve trigger fonksiyonunu `anon`/`authenticated` rolleri çalıştıramıyor. `504a2ff` ile `89e9af3` main dalına push edildi; GitHub Pages çalıştırması `31653922774` başarıyla tamamlandı. Canlı ana sayfada art arda farklı Rota replikleri; girişli Hesabım'da Orbit adı, kaldırılmış ad input'u ve 1.920/390 px taşmasız yerleşim doğrulandı. Konsoldaki tek hata tarayıcının engellediği Cloudflare Analytics isteğiydi, uygulama hatası yoktu.

## 13 Ağustos 2026 — repo bakım ve güvenlik turu

- Astro `7.2.1`, Supabase JS `2.112.3`, Astro Check `0.9.10`, tsx ve React tiplerinin güncel uyumlu sürümleri kuruldu. TypeScript 7 büyük sürümü bilinçli olarak ayrı uyumluluk işi bırakıldı; CI ve Node tipleri Node.js 24 LTS hattında eşleştirildi.
- Pull request ve `main` push'larında tam kontrol/build çalıştıran ayrı CI; JavaScript/TypeScript için CodeQL; npm ile GitHub Actions güncellemeleri için gruplanmış haftalık Dependabot yapılandırması eklendi.
- Public repo sağlık yüzeyi `CONTRIBUTING.md`, `SECURITY.md`, davranış kuralları, CODEOWNERS, issue formları ve pull request şablonuyla tamamlandı. README ürünün güncel özellikleri, mimarisi, kurulum ve bakım hattıyla yenilendi.
- GitHub repository ayarlarında Dependabot alerts, otomatik güvenlik güncellemeleri ve private vulnerability reporting açıldı; mevcut secret scanning ile push protection korunuyor. Açıklama, homepage ve 14 konu etiketi güncel ürün kapsamına taşındı.
- İlk CodeQL taramasının işaretlediği katalog kaynak etiketi eşleşmeleri gerçek hostname ve alt alan adı sınırına bağlandı; yanıltıcı alan adları için regresyon kontrolü ana `npm run check` zincirine eklendi. Dependabot, CI'ın Node.js 24 LTS hattını aşan `@types/node` major güncellemelerini artık açmaz.
- Kawaii cursor/scrollbar katmanı `31c97d4` ile production'a yayımlandı; hassas işaretçi, metin alanı ve dokunmatik ayrımı korunuyor.

## Açık işler

1. Tamamlanan Kitsu kataloğunun tazeliğini ve media CDN erişimini sürekli bakım hattında izle; yeni ürün aşamasını ayrıca seç.
2. AniList API başvurusunun e-posta yanıtını yalnız olası katalog kaynağı kullanımı için takip et; tamamlanan kullanıcı dosyası içe aktarımını veya Kitsu katalog hattını buna bağlama.
3. Kitsu `48322` (The One Piece) güncel API yanıtında poster alanını geçici olarak kaybetmeye devam ediyor; reseed genişletmesi mevcut HTTP 200 CDN posterini son sağlam snapshot'tan koruyor. Normal yenileme eksik upstream verisinde yine kapalı kalır; sonraki katalog bakımında alanı yeniden kontrol et.
3. ~~Google OAuth marka incelemesinin sonucunu takip et.~~ — düştü. Google girişi kaldırıldı ve Supabase sağlayıcısı kapatıldı, yani inceleme sonucunun Rota için bir etkisi kalmadı. Google Cloud'daki uygulama hâlâ duruyor; kullanılmadığı için kapatılıp kapatılmayacağı Nyx'in kararı.
4. Supabase Free planın duraklama/yedek sınırlarını yeniden değerlendir; güvenlik, bağımlılık, katalog/poster tazeliği, erişilebilirlik ve performans bakımını sürdür.
5. Orbit izni geri alındığında Rota oturumunun kapanmaması bilinçli bir sınır (bkz. `docs/ACCOUNT_ARCHITECTURE.md`). Zorunlu çıkış istenirse Supabase tarafında ayrı iş olarak ele alınmalı.

## Sıradaki ürün işleri

1–21. aşamalar production kabulüyle tamamlandı. Sıradaki ürün aşaması henüz seçilmedi; sürekli bakım hattı sürüyor.

Genel sosyal akış, takipçi sistemi veya mesajlaşma ürünün sıradaki yönü değildir. Tamamlanan MAL/AniList kullanıcı dosyası içe aktarımı, Kitsu katalog kaynağından ve olası AniList katalog izninden ayrı kalır.

## 19 Ağustos 2026 — 19. aşama yerel yayın adayı

- Anime metadata, poster ve cover hattı tek harici kaynak olarak Kitsu REST API/CDN'ye geçirildi; Manami/TMDB runtime, yenileme script'i, snapshot ve override dosyaları kaldırıldı.
- Katalog 900'den 2.500 yapımla genişledi. 2.500/2.500 kayıt kararlı `media.kitsu.app` posterine sahip; 1.778 cover, 566 doğrulanmış stüdyo ve 2.487 etiketli kayıt var.
- 797 eski Rota kimliği ve 50/50 editoryal bağ korundu. Güvenli Kitsu eşleşmesi veya poster kapısından geçmeyen 103 eski kayıt, ürün sahibinin onayıyla daha geniş seçkide değiştirildi; eski kullanıcı kayıtları migration ile silinmedi.
- Tam CDN HEAD taramasında 2.499 istek ilk turda geçti; timeout veren tek URL kontrollü tekrarında HTTP 200 verdi. `npm run check` 93 dosyada sıfır hata/uyarı/ipucu, `npm audit` sıfır açık ve `npm run build` 2.627 statik sayfayla geçti.
- 1.920×950 ana sayfa ile 390×844 Naruto arama/detay kabulünde yatay taşma sıfır; görünür ve kaydırılarak yüklenen Kitsu görselleri başarılı, konsol hata/uyarı/issue sayısı sıfır.
- `84af919` main dalına push edildi. Pages `32188334916`, CI `32188334970` ve CodeQL `32188334869` başarıyla tamamlandı. Canlı ana sayfa ve `/anime/naruto-20/` HTTP 200; canlı `/data/catalogue.json` 2.500 kayıt ve 2.500 poster döndürdü.

## 18 Ağustos 2026 — 18. aşama production teslimi

- Yeni `/yillik` sayfası günlükteki gerçek kayıtlardan seçili ay veya yıl için bölüm, anime, yaklaşık süre, aktif gün, izleme ritmi, tür/stüdyo/puan öne çıkanları ve kişisel dönüm noktaları üretir. Yeni bir localStorage alanı, Supabase tablosu, migration veya yedek sürümü eklenmedi.
- “Finali doğrulanan” sayısı yalnız seçili dönemde yapımın bilinen son bölümüne ulaşan bir günlük kaydı varsa ve mevcut kişisel liste durumu `Tamamladım` ise artar. Geçmiş durum değişiklikleri tahmin edilmez; katalogla eşleşmeyen kayıtlar kesin sayaçlarda korunup zenginleştirilmiş sıralamaların dışında tutulur.
- Boş ve erken dönem durumları uydurma eğilim üretmez. Yıllık görünüm 12 aylık, aylık görünüm beş haftalık izleme ritmi kullanır; yoğun gün, en uzun ardışık kayıt dizisi ve dönem aralığı yalnız günlük tarihlerinden türetilir.
- Paylaşım kartı varsayılan kapalıdır ve yalnız açık kullanıcı eylemiyle cihazda SVG'den PNG'ye dönüşür. Anime adları ikinci, varsayılanı kapalı izinle eklenir. Kişisel not, hesap kimliği, tombstone ve senkronizasyon metadatası kart üreticisine verilmez.
- `yearbook:check` dönem sınırlarını, zaman dilimi davranışını, hesapları, final kanıtını, sıralamaları, boş/erken durumları ve SVG gizliliğini korur. Tam `npm run check` sıfır hata/uyarı/ipucuyla, `npm run build` 1.144 statik sayfayla ve `npm audit` sıfır açıkla geçti.
- 1.920×950 masaüstü ve 390×844 mobil görünümde gerçek tarayıcı kabulü tamamlandı: aylık/yıllık geçiş, 390 px'te sıfır yatay taşma, sıfır kırık görsel, mobil tam menüde Yıllık bağlantısı ve gerçek PNG indirme doğrulandı. Kartın hem adsız hem adlı varyantında özel QA notunun bulunmadığı denetlendi.
- `237f460` main dalına push edildi. GitHub Pages `32174487842`, CI `32174487772` ve CodeQL `32174487667` başarıyla tamamlandı; `https://anime.sametbasbug.dev/yillik/` HTTP 200 verdi.
- Canlı sayfa 1.920×950 ve 390×844 görünümde yeniden kabul edildi: yıllık özet ile Ağustos aylık görünümü gerçek günlük kaydıyla doğru açıldı; kart varsayılan kapalı, yatay taşma ve kırık görsel sıfır, taze sayfa yükünde uygulama konsolu temizdi. Mevcut kişisel arşiv değiştirilmedi.

## 17 Ağustos 2026 — 17. aşama tamamlandı

- Yeni `/sezonlar` panosu seçili sezon/yılda başlayan, önceki dönemlerden devam eden ve yaklaşan yapımları ayrı görünümlerde toplar. Yıl, sezon, yayın durumu, format ve tür filtreleri Türkçe ürün diliyle sunulur.
- `Planlıyorum` ve `İzliyorum` kayıtları yalnız tarayıcıda katalogla eşleştirilir; kişisel durum etiketi, kişisel-plan sayacı ve yalnız kendi planını gösteren filtre eklenmiştir. Kartlar mevcut anime detayı ile liste akışlarını kullanır.
- Pano yalnız izinli statik katalogdan çalışır. Kaynak sürümü ve son veri tarihi görünürdür; kesin yayın saati, bölüm bildirimi, scraping, yeni harici API veya yeni kişisel veri alanı yoktur.
- `season:check` sezon sınırlarını, devam/yaklaşan pencerelerini, başlık tekilleştirmesini ve kullanılabilir yılları korur. Tam `npm run check`, `npm run build` ve `npm audit` temizdir; build 1.143 statik sayfa üretmiştir.
- Yerel ve canlı `/sezonlar` 1.920×950 ile 390×844 görünümde doğrulandı: Yaz 2026 için 26 sezon kaydı, 57 devam eden ve 49 yaklaşan sonuç; sıfır yatay taşma, sıfır kırık görsel ve hatasız uygulama konsolu. Kişisel-plan filtresi boş kesişimde mevcut arşivi değiştirmeden güvenli boş durum gösterdi.
- `d46eb7f` main dalına push edildi. GitHub Pages `31985521359`, CI `31985521405` ve CodeQL `31985521466` başarıyla tamamlandı; canlı sayfa `https://anime.sametbasbug.dev/sezonlar/` üzerinden kabul edildi.

## 17 Ağustos 2026 — 17–18. aşamalar kanonik plana eklendi

- 17. aşama Sezon panosu; yeni başlayan, devam eden ve yaklaşan yapımları izinli katalog verisiyle tek ekranda toplar, kişisel `Planlıyorum`/`İzliyorum` kayıtlarını görünür kılar. Kesin yayın saati, bölüm bildirimi, scraping veya yeni harici API bağımlılığı vaat etmez.
- 18. aşama Rota yıllığı; günlük ve arşivden aylık/yıllık özet, tür/stüdyo eğilimleri ve kişisel dönüm noktaları üretir. Paylaşım kartı ayrı ve varsayılanı kapalıdır; kişisel notlar ile kimlik/senkronizasyon alanları dışarı çıkmaz.
- Supabase Free sınırları, güvenlik/bağımlılık, katalog/poster tazeliği, erişilebilirlik ve performans ayrı bir sürekli bakım hattı olarak iki ürün aşamasına paralel yürütülecek.

## 17 Ağustos 2026 — 16. aşama tamamlandı

- İzleme durumu listesinden bağımsız local-first özel koleksiyon modeli ve `/koleksiyonlar` yönetim yüzeyi production'a taşındı.
- Koleksiyonlar ad, kısa açıklama, renk kimliği, anime üyeleri, sürüm ve silme tombstone'u taşır. Anime detayından bir yapım birden fazla koleksiyona eklenebilir; bu işlem yapımı otomatik olarak “Planlıyorum” rafına sokmaz.
- Koleksiyon oluşturma, düzenleme, katalogda arayıp anime ekleme, üyeleri sıralama/çıkarma ve iki adımlı silme akışları hazırlandı. Anime detayındaki kompakt seçici aynı yapımı birden fazla koleksiyonda yönetiyor.
- Tam Rota JSON yedeği v3 koleksiyonları ve silme geçmişini taşır; v1/v2 yedekleri geriye uyumlu okunur. Birleşimde her kayıt için daha yeni koleksiyon veya tombstone kazanır.
- `personal_collections` production migration'ı dört sahip-kullanıcı RLS politikası, iki trigger, JSON üye doğrulaması ve ayrı `profiles.share_collections` izniyle uygulandı. Doğrulama fonksiyonunun tablo `CHECK` değerlendirmesi için gereken dar `authenticated` yürütme izni takip migration'ıyla düzeltildi; anonim erişim kapalı kaldı.
- Koleksiyon senkronu liste ve günlükle aynı hesap eyleminde çalışır. Gerçek Nyx hesabında koleksiyon yazma, buluta yükleme, tombstone silme ve yeniden boş duruma dönme kabulü geçti; geçici production satırı sonrasında fiziksel olarak temizlendi.
- Paylaşım izni varsayılan kapalıdır. Geçici `UNLISTED` kabulünde koleksiyon adı/açıklaması ile Medalist görünürken e-posta, kullanıcı UUID'si, koleksiyon UUID'si, tombstone ve istemci zamanları görünmedi. Son durumda profil `PRIVATE`, koleksiyon paylaşımı kapalı ve açık koleksiyon satırı yoktur.
- `collections:check`, `portability:check`, `sharing:check`, Astro typecheck ve tam production build koleksiyon yakınsaması, yedek v3 ve RPC sınırlarını korur.
- `/koleksiyonlar` 1.920×950 masaüstünde, `/anime/medalist-55318` koleksiyon seçicisi 390×844 mobilde gerçek tarayıcıyla incelendi. İki görünümde yatay taşma, kırık görsel veya konsol hatası yoktu; Medalist'i koleksiyona eklemek kişisel izleme listesinde kayıt oluşturmadı.
- `406ac56` main dalına push edildi. GitHub Pages `31984237536`, CI `31984237560` ve CodeQL `31984237537` başarıyla tamamlandı. Canlı `/hesap` ile `/koleksiyonlar` 1.920×950 ve 390×844 görünümde yeniden doğrulandı: belge genişliği viewport'u aşmadı, kırık görsel ve uygulama konsol hatası yoktu; koleksiyon paylaşım izni kapalı, JSON yedek metni v3 kapsamıyla uyumluydu.

## 17 Ağustos 2026 — 15. aşama tamamlandı

- Medalist, Girls Band Cry, Blue Giant, Kimi wa Houkago Insomnia, Ao no Hako, Takopii no Genzai, Tengoku Daimakyou, Summertime Render, Vivy: Fluorite Eye's Song, Fumetsu no Anata e, Kaoru Hana wa Rin to Saku, Horimiya, Josee to Tora to Sakana-tachi, Watashi no Shiawase na Kekkon, Suzume no Tojimari, Dorohedoro, Honzuki no Gekokujou, Grand Blue, The First Slam Dunk ve Kidou Senshi Gundam: Tekketsu no Orphans için özgün, spoiler kontrollü Türkçe profiller eklendi.
- Yayımlanmış profil sayısı 30'dan 50'ye, ana sayfa rotasyonu altıdan on adet beşli seçkiye çıktı. Her profil rotasyonda tam bir kez görünür; içerik kontrolü artık yayımlanmış profil sayısını tam 50'de tutar.
- Tam `npm run build` 77 Astro dosyasında hata, uyarı veya ipucu vermedi; 1.141 statik sayfa üretildi. Ana sayfa 1.920×950 ve 390×844 görünümde incelendi; on seçki düğmesi, beş kart, taşmasız yerleşim ve yüklenmiş posterler doğrulandı. Medalist detayında üç editoryal gerekçe ve 390 px taşmasız yerleşim ayrıca kontrol edildi.
- `ce388e8` main dalına push edildi. GitHub Pages `31981670683`, CI `31981670681` ve CodeQL `31981670694` başarıyla tamamlandı.
- Canlı ana sayfada 10. seçki elle açıldı; beş doğru kart, yüklenmiş posterler ve 1.920×950 ile 390×844 görünümde sıfır yatay taşma doğrulandı. Medalist profili üç editoryal gerekçe, HTTP 200, 390 px taşmasız görünüm ve hatasız uygulama konsoluyla geçti. 15. aşama tamamlandı.

## 17 Ağustos 2026 — 15. aşama ilk production dilimi

- Yayımlanmış, spoiler kontrollü özgün Türkçe profil sayısı 20'den 30'a çıktı. One Piece taslağı sonuçlandırıldı; Naruto, Bakemonogatari, 3-gatsu no Lion, Yuru Camp△, Pluto, Spy x Family, [Oshi no Ko], Look Back ve Chi. Chikyuu no Undou ni Tsuite eklendi.
- Ana sayfa rotasyonu altı seçkiye ve seçki başına beş profile genişledi. Her yayımlanmış profil rotasyonda tam bir kez görünür.
- Yeni `/rehberler` indeksi ile yedi statik detay sayfası eklendi: yeni başlayanlar, kısa seriler, filmler ve iyileşme teması için dört kalıcı rehber; Makoto Shinkai, Kyoto Animation ve bulunmuş aile anlatısı için üç odak yazısı.
- Editoryal doğrulama; profil sayısı ve alanlarına ek olarak rehber/yazı türünü, odak çeşitliliğini, metin sınırlarını, katalog bağlarını, yinelenen seçimleri ve spoiler/kontrol tarihlerini de korur.
- Tam `npm run build` 77 Astro dosyasında hata/uyarı vermedi ve 1.141 statik sayfa üretti. `/rehberler`, başlangıç rehberi, ana sayfa rotasyonu ve One Piece profili 1.920×950 ile 390×844 görünümde incelendi; yatay taşma, kırık poster veya uygulama konsol hatası yoktur.
- `13c51ea` production'a yayımlandı. GitHub Pages `31980481152`, CI `31980481147` ve CodeQL `31980481140` başarıyla tamamlandı. Canlı `/rehberler`, başlangıç rehberi, One Piece profili ve ana sayfadaki altı seçki doğrulandı.
- Production mobil kabulünde ana sayfanın dekoratif hero/manifesto katmanlarında 19 px yatay taşma yakalandı. `d775efe` bu katmanları 760 px altında güvenle sınırladı; Pages `31980626015`, CI `31980626078` ve CodeQL `31980626033` başarıyla tamamlandı. Canlı ana sayfa 390×844 görünümde yeniden incelendi: belge genişliği 390 px, altı seçki düğmesi, beş editoryal kart, rehber bağlantısı, kırık görsel sayısı sıfır ve konsol hatasızdır.
- Bu ilk dilimin ardından kalan 20 profil tamamlandı; son teslim yukarıdaki kayıtta belgelenmiştir.

## 17 Ağustos 2026 — 14. aşama production teslimi

- `/oneriler` sayfası kişisel liste, puan, izleme durumu ve günlük geçmişini 900 yapımlık statik katalogla yalnız tarayıcıda eşleştirir. Tamamlanan, bırakılan, hâlen izlenen ve henüz yayımlanmamış yapımlar yeni öneri havuzuna alınmaz; planlanan raf adayları açık etiketiyle öncelendirilebilir.
- Her öneri tür, stüdyo, format, plan rafı veya katalog başlangıcı gerekçelerinden en az birini gösterir. Kullanıcıya gizli uyum yüzdesi sunulmaz; harici profil veya öneri servisi kullanılmaz.
- “Kısa bir şey”, film, tamamlanmış 6–26 bölümlük tek sezon ve sakin/enerjik/duygusal/gizemli ruh hâli yolları eklendi. “Başka seç” aynı yol içindeki adayı değiştirir; katalog sonucu tek hareketle planlananlara eklenebilir.
- Uzun süredir bekleyen planlar ile ara verilen aktif yapımlar yalnız eşik aşıldığında, “zorunda değilsin” ve “acelesi yok” diliyle hatırlatılır. Bu yüzey yeni veri saklamaz ve mevcut paylaşılabilir profile katılmaz.
- `discovery:check` kişisel sinyalleri, aday dışlamalarını, sekiz seçim yolunu, plan rafı önceliğini, gerekçe zorunluluğunu ve baskıcı olmayan hatırlatma metnini doğrular.
- `9a7f848` main dalına push edildi. GitHub Pages `31979122628`, CI `31979122623` ve CodeQL `31979122627` başarıyla tamamlandı.
- Canlı `/oneriler` gerçek production arşivindeki planlı Re:Zero kaydını açık “Planladığın raftan” etiketiyle önceliklendirdi. Film yolu yalnız film döndürdü; “Başka seç” Kimi no Na wa.'dan Chainsaw Man Movie: Reze-hen'e geçti.
- Canlı sayfa 1.920×950 masaüstü ve 390×844 mobil görünümde incelendi; yatay taşma ve uygulama konsol hatası yoktur. 14. aşama tamamlandı.

## 17 Ağustos 2026 — 13. aşama production teslimi

- Anime detayına bölüm aralığı, izleme tarihi ve 280 karakterlik özel not kaydeden günlük bestecisi eklendi. Günlük kaydı animeyi gerekirse listeye alır ve ilerlemeyi yalnız ileri taşır.
- `/gunluk` ekranı kayıtları güne göre gruplar; aylık bölüm/anime/izleme günü özetini ve kayıt yoğunluklu takvimi gösterir. Kayıtlar düzenlenebilir ve tombstone bırakarak silinebilir.
- `rota.watch-journal.v1` local-first veri alanı kişisel listeden ayrı tutulur. `watch_journal_entries` için sahip-kullanıcı RLS, sürüm yarışı koruması ve istemci tombstone'ları içeren `202608170001_watch_journal.sql` migration'ı production'a uygulanmıştır.
- Hesap eşitlemesi raf ile günlüğü birlikte çalıştıracak biçimde genişletildi. JSON yedek biçimi v2'ye yükseltildi; günlük ile silme geçmişi tam yedeğe katıldı ve v1 yedekleri geriye uyumlu okunuyor.
- `journal:check`, yerel sanitizasyonu, silme sürümünü, bulut birleşimini ve migration güvenlik kurallarını ana kontrol zincirinde doğrular.
- Production şeması canlı sorguda tablo, açık RLS, dört sahip politikası, iki trigger, kapalı anonim erişim ve kapalı trigger-fonksiyonu çağrı yetkisiyle doğrulandı. Migration sırasında mevcut kişisel liste satırları değişmedi.
- `b4d72f9` main dalına push edildi; GitHub Pages çalıştırması `31976802987` başarıyla tamamlandı. Canlı Nyx hesabında 1–2. bölüm kaydı liste ilerlemesini 2'ye taşıdı, buluta çıktı, boş yerel günlük durumuna geri indirildi ve tombstone olarak eşitlendi. Kesin kimlikli günlük/liste test satırları ile yerel tombstone'ları kabul sonunda temizlendi; production günlük satırı `0`, kişisel liste satırı `4` toplam / `3` aktif oldu. Kabul öncesinden kalan aynı Death Note test tombstone'u da temizlendi; mevcut aktif liste verisi korundu.
- Deploy sonrası Dependabot'un işaretlediği transitive `nanoid <3.3.18` açığı güvenli `3.3.18` override'ıyla kapatıldı (`c6db4e5`). `npm audit` sıfır açık; tam kontrol ve 1.132 sayfalık production build temizdir.
- Canlı `/gunluk/` 1.920×950 ve 390×844 görünümde yatay taşma üretmedi; konsol uygulama hatası vermedi. 13. aşama tamamlandı.

## 12. aşama durumu

- 11 yeni profil eklendi ve Kimetsu no Yaiba editoryal kontrolden geçirilerek yayımlandı; toplam yayımlanmış özgün Türkçe profil sayısı 8'den 20'ye çıktı. Tek taslak One Piece kaydı halka açılmaz.
- Yayımlanmış profiller dörder yapımlık beş tematik seçkiye ayrıldı. Ana sayfadaki Rota Editörlüğü rafı pazartesi temelli UTC haftasına göre otomatik döner; beş numaralı kontrol seçkiler arasında elle geçiş de sağlar.
- `content:check` artık `spoilerSafe` onayını, geçerli kontrol tarihini, editoryal metinde bağlantı ve yinelenen uzun cümle bulunmamasını, 20–30 yayımlanmış profil sınırını ve her profilin rotasyonda tam bir kez bulunmasını doğrular.
- Yerel `content:check`, Astro kontrolü ve 1.131 sayfalık production build temizdir. `a792e4e` production'a yayımlandı ve GitHub Pages çalıştırması `31652279533` başarıyla tamamlandı. Canlı ana sayfa rafı 1.920×950 ve 390×844 boyutlarında görsel kontrolden geçti; beş seçkinin elle geçişi, haftalık sıra ve Vinland Saga'nın başlık, değerlendirme ve hedef kitle metinleri doğrulandı. Mobil profil sayfası 390 px'de yatay taşma üretmedi; konsoldaki tek hata tarayıcı tarafından engellenen Cloudflare Analytics isteğiydi, uygulama hatası yoktu.

## 11. aşama durumu

- Hesap ekranı giriş durumundan bağımsız olarak tam, sürümlü Rota JSON yedeği ve insan tarafından okunabilir CSV üretir. JSON aktif kayıtlarla tombstone geçmişini; CSV başlık, durum, ilerleme, toplam bölüm, puan, not ve güncellenme zamanını taşır.
- JSON geri yükleme biçim, sürüm, tarih, anime kimliği, durum, ilerleme, puan, not, 10 MB dosya ve 20.000 kayıt sınırlarını doğrular. Tanınmayan veya bozuk dosya yerel arşivi değiştirmeden reddedilir.
- Ortak birleşim katmanında aynı anime için daha yeni zaman damgası kazanır. Böylece eski bir yedek daha yeni cihaz kaydını ezmez ve daha yeni tombstone'u diriltmez; bu katman gelecekteki izinli dış kaynak eşleyicileri tarafından da kullanılabilir.
- CSV hücreleri RFC 4180 biçiminde kaçırılır, UTF-8 BOM taşır ve tablo uygulamalarındaki formül enjeksiyonuna karşı metin başlangıçları etkisizleştirilir. CSV geri yükleme formatı değildir.
- `portability:check`, tam `npm run check` ve 1.131 sayfalık build temizdir. 1.920×950 ile 390×844 arayüz doğrulamasında yatay taşma veya konsol hatası yoktur. Gerçek JSON/CSV indirme, bozuk dosya reddi ve eski tarihli geçerli yedeğin mevcut kaydı koruması geçti; production aktif liste sayısı değişmeden `3` kaldı.
- `639484a` main dalına push edildi; GitHub Pages çalışması `31651015501` build ve deploy adımlarını başarıyla tamamladı. Canlı girişli hesapta sürümlü JSON ile BOM'lu CSV gerçek dosya olarak indirildi. Aynı JSON'un geri yüklenmesi `0 yeni / 0 güncellenen / 0 silme` sonucu verdi ve daha yeni/eşit cihaz kaydını korudu; bulut senkronizasyonu tetiklenmedi. 1.920 px masaüstü ile 390 px mobil canlı görünümde taşma ve konsol hatası yoktur. 11. aşama tamamlandı.

## 10. aşama durumu

- Hesap ekranı toplam anime, izlenen bölüm, yaklaşık izleme süresi, tamamlama oranı ve yalnız puanlanmış kayıtlardan ortalama puanı gösterir. En sık görülen üç tür ve stüdyo aynı ortak hesaplama katmanından gelir.
- Hesapsız local-first kullanım da istatistik üretir. “Planlıyorum” toplam animeye dahildir fakat tamamlama oranının paydasına girmez; izleme süresi katalogdaki yaklaşık bölüm sürelerinden türetilir.
- Paylaşılan profil istatistikleri varsayılan olarak kapalıdır ve puan/not tercihlerinden ayrı `share_statistics` izni ister. Puan paylaşımı kapalıysa paylaşılan ortalama puan da üretilmez.
- `statistics:check`, tam `npm run check` ve 1.131 sayfalık production build temizdir. Sahip ve örnek paylaşılan profil 1.920×950 ile 390×844 boyutlarında doğrulandı; yatay taşma veya konsol hatası yoktur.
- `202608120004_personal_statistics.sql` production'a uygulandı. Sütunun varsayılanı kapalı oluşu, girişli kullanıcının yalnız tercih sütununu güncelleyebilmesi, anonim kullanıcının güncelleyememesi ve dar paylaşım RPC'sinin anonim çağrılabilmesi canlı sorguyla doğrulandı.
- Gerçek Nyx hesabında `PRIVATE → UNLISTED`, istatistik paylaşımını açma, profil tercihini kaydetme ve gerçek tokenlı salt-okunur istatistik görünümü geçti. Ardından profil yeniden `PRIVATE`, istatistik izni kapalı duruma getirildi; eski bağlantı güvenli kapalı ekranına döndü. Son sorguda iki profil için de dış görünürlük ve istatistik paylaşımı sıfır, üç aktif liste kaydı değişmeden kaldı. 10. aşama kabulü tamamlandı.

## 9. aşama durumu

- Hesap ekranında `PRIVATE`, `UNLISTED` ve `PUBLIC` görünürlükleri; puan/not izinleri; bağlantıyı kopyalama ve token yenileme kontrolleri production şemasıyla çalışır.
- `/paylas?rota=<uuid>` yalnız dar `get_shared_profile` RPC yanıtını kullanır. E-posta, kullanıcı UUID'si, tombstone ve senkronizasyon zamanları yanıt şemasına girmez; temel tablolar anonim erişime açılmaz.
- Geçersiz, kapalı veya bulunamayan bağlantılar aynı güvenli boş duruma gider; sayfa `noindex,nofollow` yayımlar.
- `sharing:check`, tam `npm run check` ve 1.131 sayfalık production build temizdir. Örnek RPC yanıtıyla 1.920×950 ve 390×844 tarayıcı görselleri doğrulandı; yatay taşma ve konsol hatası yoktur.
- `shareable_profiles` migration'ı production'a uygulandı. İki mevcut profil için tokenların dolu ve benzersiz olduğu; anonim rollerin temel profil/liste tablolarını okuyamadığı; paylaşım RPC'sinin anonim, token yenilemenin yalnız girişli kullanıcı tarafından çağrılabildiği canlı sorguyla doğrulandı.
- Gerçek Nyx hesabında ilk profil kaydı eski `upsert` akışının korumalı `id` sütununda güncelleme yetkisi istemesi nedeniyle reddedildi. Token yetkisini gevşetmek yerine istemci yalnız izinli tercih sütunlarında dar `UPDATE` kullanacak biçimde düzeltildi ve regresyon kontrolü eklendi.
- Ardından `PRIVATE → UNLISTED` kaydı, gerçek paylaşım görünümü, token yenileme, eski bağlantının kapanması, yeni bağlantının açılması ve yeniden `PRIVATE` yapma uçtan uca geçti. Son sorguda açık `UNLISTED/PUBLIC` test profili kalmadı; 9. aşama kabulü tamamlandı.

## 6. aşama durumu

- Samet'in 12 Ağustos 2026 kararıyla MAL/AniList içe aktarma fizibilitesi sonraya ertelendi ve topluluk/moderasyon aktif işe alındı.
- İlk teslim genel sosyal akış değildir: her kullanıcı anime başına tek inceleme, isteğe bağlı 1–10 puan ve spoiler işareti kullanır.
- İnceleme tabloları doğrudan `anon`/`authenticated` erişimine kapalıdır. Kamusal okuma kullanıcı UUID'sini ve moderasyon notunu açmayan RPC'den; yazma, silme ve raporlama doğrulamalı RPC'lerden geçer.
- İncelemelerde bağlantı veritabanı katmanında reddedilir. Yeni inceleme ve raporlara saatlik sınır uygulanır; kullanıcı kendi içeriğini veya aynı içeriği ikinci kez raporlayamaz.
- Raporlar otomatik gizleme üretmez. `app_metadata.rota_role = owner|moderator` kontrolünden geçen kuyruk, ihlal yok/gizle/kaldır kararlarını uygular.
- Anime detay arayüzü, `/moderasyon` kuyruğu, `/topluluk-kurallari`, kullanım koşulları, gizlilik metni ve `community:check` yerelde hazırdır.
- Production migration uygulandı; tablolar, RPC'ler, kapalı temel tablo izinleri ve RPC yetkileri 12/12 canlı sorguyla doğrulandı. Ürün sahibinin `app_metadata.rota_role` değeri `owner` yapıldı.
- `42409b4` production'a yayımlandı. Samet ve Nyx hesaplarıyla inceleme yayımlama, 8'den 9'a güncelleme, spoiler perdesini okuyucu eylemiyle açma, rapor gönderme, owner kuyruğunda `İhlal yok` kararı ve sahip silme akışları geçti. Son kontrolde inceleme ve rapor tablolarında test kaydı kalmadı.
- 6. aşama kabulü tamamlandı.

## 4. aşama kabulü

- İki fiziksel cihazda canlı eşitleme çalıştı ve Samet 12 Ağustos 2026'da bunu ürün kabulü için yeterli saydı.
- Rota çevrimdışı açılma/gezinme vadeden bir PWA değildir; bu nedenle “çevrimdışı site kullanımı” kapanış ölçütü değildir.
- Sıralı ve eşzamanlı cihaz yakınsaması, tombstone silme, kesilen gönderimde indirilen verinin korunması ve 200'lük parçalama otomatik doğrulanır.
- Eski-yazma yarışını kapatan production trigger ile gerçek oturumdaki kısmi-red arayüzü ayrıca canlı doğrulandı.

## Değişiklik sınırı

- Repo, Pages deploy hattı, özel domain ve HTTPS canlıdır; `main` push'ları Actions deploy'unu tetikler.
- Supabase üretim Auth URL yapılandırması canlıdır. Orbit istemci sırrı yalnız Supabase sağlayıcı ayarında ve Orbit veritabanındaki HMAC özeti olarak tutulur; düz metin hâli hiçbir yerde saklanmaz.
- `.env` içindeki Supabase public değerleri yereldir ve git tarafından yok sayılır.
- Katalog yenilemesi yerelde `npm run data:refresh` ile Kitsu REST API üzerinden çalışır; poster erişimi `npm run kitsu:media-check` ile doğrulanır. Ayrı bir görsel sağlayıcı, token veya poster workflow'u yoktur.
- Secret/service-role anahtarı tarayıcıya veya repoya konmaz.

## Son commitler

- `406ac56` — `feat: complete personal collections`
- `6b0a584` — `feat: start personal collections`
- `c6db4e5` — `fix: pin patched nanoid dependency`
- `b4d72f9` — `feat: add local-first watch journal`
- `584a962` — `fix: harden catalogue source labels`
- `f38415a` — `docs: polish the public repository`
- `096d64e` — `ci: add repository security automation`
- `5e3046b` — `chore: refresh Astro project dependencies`
- `31c97d4` — `feat: add kawaii cursors and scrollbars`
- `68fc39a` — `docs: complete Rota dialogue and Orbit name rollout`
- `89e9af3` — `fix: restrict Orbit profile trigger execution`
- `504a2ff` — `feat: expand Rota dialogue and delegate names to Orbit`
- `406b610` — `docs: complete editorial expansion rollout`
- `a792e4e` — `feat: expand Rota editorial selections`
- `91532ed` — `docs: complete portability rollout`
- `639484a` — `feat: add portable Rota backups`
- `0f932b1` — `docs: complete personal statistics rollout`
- `d00d106` — `feat: add personal Rota statistics`
- `e628d19` — `fix: complete share profile rollout`
- `3d34574` — `feat: add shareable Rota profiles`
