# Hesap ve kalıcı veri mimarisi

İlk karar tarihi: 7 Ağustos 2026

Kimlik doğrulama güncellemesi: 12 Ağustos 2026 (Google kaldırıldı, Orbit geldi)

## Karar

Equinox Rota, hesap ve kullanıcı verisi için **Supabase Auth + Postgres + Row Level Security** kullanır. Bu değişmedi.

Değişen kimliğin nereden geldiği: **giriş artık Equinox Orbit üzerinden.** Orbit,
Supabase'de `custom:orbit` adlı bir OIDC sağlayıcısı olarak kayıtlı; site tek bir
`signInWithOAuth({ provider: 'custom:orbit' })` çağrısı yapıyor, tarayıcı Orbit'e
gidiyor, kullanıcı orada onay veriyor ve `/hesap` adresine dönüyor. Google,
e-posta/parola, magic-link ve Discord sunulmaz. Hesap açmak istemeyen kullanıcı
için local-first kullanım değişmeden devam eder.

Orbit geçişinde RLS politikaları, kullanıcı tabloları ve senkronizasyon katmanı
değişmedi. Supabase Auth bırakılmadı; yalnız kimliği getiren sağlayıcı değişti.
Sonraki ürün aşamaları izleme günlüğünü ve kişisel koleksiyonları aynı sahip
kullanıcı güven sınırına ayrıca ekledi.

Kimlik yönteminin geçmişi, tekrar edilmemesi için duruyor: ilk üretim
doğrulaması şifresiz e-posta bağlantıları ve Resend özel SMTP ile yapıldı; her
girişin e-posta kotası tüketmesi nedeniyle kaldırıldı. Ardından Google Identity
Services tek-dokunuş akışı geldi (`signInWithIdToken`, nonce korumalı). O da
12 Ağustos 2026'da kaldırıldı — geçiş penceresi bırakılmadı, çünkü site henüz
halka duyurulmamıştı ve mevcut hesaplar ürün sahibinin test hesaplarıydı.
Supabase e-posta sağlayıcısı, özel SMTP ve CAPTCHA kapalı kalmaya devam ediyor.

Bu karar katalog veya editoryal içeriği veritabanına taşımaz. Bunlar sürüm kontrollü statik veri olarak kalır. Supabase yalnızca kullanıcıya ait değişken veriyi saklar:

- Orbit OIDC kimliğinden alınan görünen adın yerel kopyası; liste, puan, not ve türetilmiş istatistik görünürlüğü tercihleri;
- anime durumu, bölüm ilerlemesi, kişisel puan ve özel not;
- bölüm aralığı, izleme tarihi ve 280 karakterlik özel günlük notu;
- özel koleksiyon adı, açıklaması, renk kimliği ve sıralı anime üyeleri;
- cihazlar arası silme işlemlerini taşıyan tombstone kayıtları.

## Güven sınırı

- Tarayıcıya yalnız Supabase URL'si ve **publishable** anahtar verilir. Secret/service-role anahtarı istemciye konmaz.
- `profiles`, `personal_list_entries`, `watch_journal_entries` ve `personal_collections` tablolarında RLS zorunludur.
- Temel tablolar yalnız sahip kullanıcı tarafından okunabilir ve değiştirilebilir.
- Görünen ad Rota'da düzenlenmez. Orbit `name` talebi bu alanın tek kaynağıdır; Supabase Auth metadatası değiştiğinde tetikleyici `profiles.display_name` kopyasını yeniler. Tarayıcının bu kolonu doğrudan güncelleme yetkisi yoktur.
- `PUBLIC` veya `UNLISTED` tercihi temel tablolara anonim erişim açmaz. Paylaşım ekranı yüksek entropili UUID token ve `get_shared_profile` security-definer RPC'sini kullanır; yalnız aktif kayıtları ve sahibin açtığı alanları döndürür. E-posta, kullanıcı UUID'si, tombstone ve senkronizasyon zamanları yanıt şemasında yoktur.
- Hesap isteğe bağlıdır; giriş yapmayan kullanıcının listesi yalnız tarayıcıda çalışır.

## Local-first senkronizasyon

1. Her değişiklik önce ilgili `rota.personal-list.v1`, `rota.watch-journal.v1` veya `rota.personal-collections.v1` yerel kaydına yazılır.
2. Liste depolama biçimi v2'ye yükseltilmiştir; eski v1 liste kayıtları otomatik okunur. Günlük ve koleksiyonlar bağımsız sürümlü depolardır.
3. Giriş yapılmışsa değişiklikler kısa bir debounce sonrasında buluta gönderilir.
4. İlk girişte yerel ve bulut kayıtları `client_updated_at` üzerinden birleştirilir; daha yeni değişiklik korunur. Karşılaştırma metin olarak değil anlık değer olarak yapılır: PostgREST timestamptz'i `+00:00` ofsetiyle döndürürken yerel kayıt `Z` biçimindedir ve iki biçim metin olarak asla eşit görünmez. Aynı cihazda art arda gelen iki değişiklik saat aynı milisaniyeyi verse bile yerel sürüm en az bir milisaniye ilerletilir.
5. Silmeler fiziksel olarak hemen kaldırılmaz. `deleted_at` tombstone'u çevrimdışı cihazların silinen kaydı geri getirmesini önler.
6. İndirilen kayıtlar gönderimden önce yerele yazılır; gönderim yarıda kesilse bile uzaktan alınan değişiklik kaybolmaz.
7. Gönderim sınırlı parçalara bölünür. Sunucu bir parçayı veri (22xxx) veya kısıt (23xxx) hatasıyla reddederse satırlar tek tek denenir; yalnız bozuk kayıt elenir, cihazda korunur ve hesap ekranında bildirilir. Ağ, JWT ve RLS hataları isteğin tamamını ilgilendirdiği için satır satır yeniden denenmez.
8. Senkronizasyon hatası yerel yazmayı engellemez; daha sonra yeniden denenebilir.
9. Liste, günlük ve koleksiyon tablolarındaki yenisi-kazanır trigger'ları; iki cihaz aynı eski bulut sürümünü okuyup eşzamanlı yükleme yaptığında daha eski `client_updated_at` değerini taşıyan güncellemeyi atlar. Böylece istemcideki karar koşulsuz `upsert` yarışıyla tersine dönmez.

Bu ilk senkronizasyon modeli cihaz saatine dayanır. Ürün geniş kullanıcı kitlesine açılmadan önce saat sapması telemetrisi incelenmeli; gerekirse sunucu revizyonu/optimistic concurrency protokolüne geçilmelidir.

## Yedekleme ve taşınabilirlik

- Rota JSON yedeği v3; aktif liste, günlük ve koleksiyon kayıtlarıyla üç veri kümesinin tombstone geçmişini birlikte taşır. E-posta, kullanıcı UUID'si, paylaşım tokenı, profil tercihleri veya Supabase oturum bilgisi yedeğe girmez.
- Geri yükleme tarayıcıda doğrulanır ve ilgili local-first depolara birleşir; toplu silme/üstüne yazma yapılmaz. Her kayıt kimliğinde daha yeni `updatedAt` veya tombstone zamanı kazanır.
- V1 liste yedekleri ile v2 liste+günlük yedekleri geriye uyumlu okunur; eksik koleksiyon alanları boş kabul edilir.
- Geçerli birleşim giriş yapılmış cihazda normal sahip-kullanıcı senkronizasyonunu tetikler; Supabase RLS ve satır kısıtları değişmez.
- CSV yalnız okunabilir taşınabilirlik çıktısıdır. İç tombstone geçmişini içermez ve geri yükleme girdisi olarak kabul edilmez.

## Yapılandırma

```bash
cp .env.example .env
```

Gerekli public değerler:

```text
PUBLIC_SUPABASE_URL=
PUBLIC_SUPABASE_PUBLISHABLE_KEY=
```

Migration dosyaları:

- `supabase/migrations/202608070001_accounts_and_personal_lists.sql`
- `supabase/migrations/202608120001_keep_newer_personal_list_version.sql`
- `supabase/migrations/202608120002_community_reviews_and_moderation.sql`
- `supabase/migrations/202608120003_shareable_profiles.sql`
- `supabase/migrations/202608120004_personal_statistics.sql`
- `supabase/migrations/202608130001_orbit_managed_display_names.sql`
- `supabase/migrations/202608170001_watch_journal.sql`
- `supabase/migrations/202608170002_personal_collections.sql`
- `supabase/migrations/202608170003_allow_collection_constraint_validation.sql`
- `supabase/migrations/202608170004_require_unique_collection_anime_ids.sql`

## İzleme günlüğü

13. aşamadaki günlük, `personal_list_entries` tablosuna gömülmez. Her izleme olayı ayrı kimlik, anime kimliği, bölüm aralığı, `watched_on`, özel not ve istemci sürüm zamanlarını taşıyan `watch_journal_entries` tablosundadır.

- Yerel kaynak `rota.watch-journal.v1`; yazma ve silme önce tarayıcıda gerçekleşir.
- Silme fiziksel kayıp yerine tombstone üretir; çevrimdışı cihaz eski kaydı geri getiremez.
- RLS yalnız `auth.uid() = user_id` sahibine okuma/yazma verir; `anon` rolünün tablo erişimi yoktur.
- Eşzamanlı cihaz yarışında `keep_newer_watch_journal_version` daha eski istemci sürümünü atlar.
- Günlük paylaşılabilir profile veya topluluk RPC'lerine dahil değildir; özel kullanıcı verisi olarak kalır.
- Migration production'a uygulanmıştır. Canlı şemada RLS, dört sahip politikası, iki trigger, kapalı anonim tablo erişimi ve tarayıcı rollerine kapalı trigger fonksiyonu doğrulanmıştır.
- Gerçek Nyx hesabında günlük yazma, otomatik liste ilerlemesi, boş yerel günlük durumundan bulut indirme ve tombstone eşitlemesi geçti. Kabul kayıtları kesin kimlikleriyle temizlendi; kullanıcının önceki liste verisi korundu.

## Kişisel koleksiyonlar

16. aşamadaki koleksiyonlar `personal_list_entries` durum raflarından bağımsızdır. Her koleksiyon ayrı kimlik, ad, açıklama, renk, sıralı anime kimlikleri ve istemci sürüm zamanlarını taşır.

- Yerel kaynak `rota.personal-collections.v1`; oluşturma, üyelik ve silme önce tarayıcıda gerçekleşir.
- Silme tombstone üretir. İstemci ve `keep_newer_personal_collection_version` trigger'ı eski cihazın yeni koleksiyonu veya silmeyi ezmesini engeller.
- `personal_collections` tablosunun dört sahip-kullanıcı RLS politikası vardır; `anon` rolünün temel tablo erişimi yoktur.
- `anime_ids` en fazla 200, benzersiz ve 1–300 karakterlik metin kimliklerinden oluşur. Saf `valid_collection_anime_ids(jsonb)` fonksiyonu yalnız bu `CHECK` kısıtını değerlendirir; tablo yazarı `authenticated` çalıştırabilir, `anon` çalıştıramaz.
- `profiles.share_collections` varsayılan `false` değerindedir. Yalnız açıkça etkinleştirildiğinde dar `get_shared_profile` RPC'si aktif koleksiyonların adını, açıklamasını, rengini ve anime üyelerini verir; koleksiyon kimliği arayüzde gösterilmez, tombstone ve zamanlar yanıt şemasına girmez.
- Production kabulünde gerçek hesapla oluşturma, senkronizasyon, `UNLISTED` salt-okunur görünüm ve tombstone silme geçti. Profil yeniden `PRIVATE`, izin kapalı duruma getirildi; geçici test satırı temizlendi.

## Kişisel keşif ve veri sınırı

14. aşamadaki öneri motoru için yeni tablo, RPC, profil sütunu veya harici öneri servisi yoktur.

- `/oneriler`, mevcut `rota.personal-list.v1` ve `rota.watch-journal.v1` yerel görünümlerini statik katalogla tarayıcı içinde eşleştirir.
- Tür, stüdyo ve format ağırlıkları yalnız sayfa açıkken bellekte türetilir; ayrı bir kullanıcı profili veya görünür/gizli uyum yüzdesi saklanmaz.
- Öneri filtreleri kalıcı tercih değildir. Listeye ekleme yalnız kullanıcının açık düğme eylemiyle mevcut local-first kişisel liste akışını kullanır.
- Öneri sinyalleri, sonuçları ve hatırlatmalar paylaşılabilir profil RPC'sine, topluluk verisine veya analitik isteğine dahil edilmez.
- Kişisel keşif yeni server-side veri işlemediği için production migration gerektirmez.

## Orbit ile giriş

Canlı alan adı değişikliğindeki iki origin, PKCE dönüşleri ve issuer sırası için [alan adı geçişine](DOMAIN_MIGRATION.md) bak. Aşağıdaki üretim ölçümleri ilk kurulumu belgeler.

- Supabase sağlayıcısı: **Custom / OIDC**, tanımlayıcı `custom:orbit`, görünen ad
  `Orbit`. SDK'da adı birebir `custom:orbit` yazılmak zorunda.
- Issuer: `https://orbit.sametbasbug.dev`. Discovery URL alanı **bilerek boş** —
  boş bırakıldığında Supabase adresi issuer'dan türetiyor
  (`{issuer}/.well-known/openid-configuration`) ve keşif belgesi tam orada
  duruyor. İki alanı birden doldurmak, biri değişip diğeri değişmediğinde
  sessizce kırılan bir çift bırakırdı.
- İstemci: `orbit-equinox-rota`. İstemci gizli anahtarı yalnız Supabase sağlayıcı
  ayarında ve Orbit'in veritabanındaki HMAC özeti olarak var; düz metin hâli
  hiçbir yerde saklanmıyor.
- Kapsamlar: `openid, email, profile`. Orbit tarafında da izin bu üçüyle sınırlı
  kayıtlı; daha fazlası istenirse Orbit kullanıcıya yeniden sorar.
- Orbit'in gönderdiği talepler: `sub` (Rota'ya özel, siteye göre farklı),
  `name`, `preferred_username`, `picture`, `email`, `email_verified`.
- Akış PKCE: sitenin Supabase istemcisi `flowType: "pkce"` ile kurulu, dönüş
  `?code=` ile geliyor. **Elle** Supabase'in `/authorize` adresine gidip akış
  başlatılırsa Supabase implicit biçimde (adres parçasında token) döner ve site
  oturumu görmez — bu bir hata değil, sitenin kendi giriş düğmesini atlamanın
  sonucudur. Doğrulama her zaman düğmeden başlar.
- İzinli dönüş adresleri jokersiz: `https://anime.sametbasbug.dev/hesap`,
  `http://localhost:4321/hesap`, `http://127.0.0.1:4321/hesap`. Yerel geliştirme
  **4321** portunda koşmalı; başka portta düğme Orbit'e gider ama dönüş tutmaz.
- Barındırma katmanı `/hesap` için `/hesap/`'e 301 veriyor ve sorgu dizesi
  korunuyor, yani yetki kodu hayatta kalıyor. Kod sorgu dizesinde taşındığı için
  bu adım kırılgandır; değiştirilirse yeniden ölçülmeli.
- Mevcut Google kimliği silinmedi: e-posta eşleşmesi üzerinden aynı
  `auth.users` satırına `custom:orbit` kimliği eklendi, ikinci hesap açılmadı.
- Supabase'de Google sağlayıcısı **kapatıldı**. Sitedeki düğmeyi kaldırmak
  yeterli değildi: sağlayıcı açık kaldığı sürece `/authorize?provider=google`
  adresine doğrudan giden biri Orbit'i hiç görmeden hesap açabiliyordu.

### İzni geri almanın sınırı

Kullanıcı Orbit panelindeki **bağlı siteler** bölümünden izni geri alabilir.
Bu, Orbit'in Rota'ya verdiği anahtarları anında düşürür ve Rota Orbit'ten yeni
bilgi alamaz. **Ama Rota'daki oturumu kapatmaz.** Supabase kendi JWT'sini ve
yenileme anahtarını üretiyor ve yenilerken Orbit'e bir daha sormuyor; özel OIDC
sağlayıcısında geri kanal çıkışı (back-channel logout) yok. Kullanıcının Rota'dan
ayrıca çıkması gerekiyor ve arayüz bunu böyle yazıyor. Bir gün zorunlu çıkış
gerekirse bu, Supabase tarafında ayrı bir iş olarak ele alınmalı.

Orbit geçişi katalog ve editoryal veri modelini veya mevcut RLS politikalarını
değiştirmez. Gelecekte zorunlu işlem e-postası gerekirse giriş akışından bağımsız
değerlendirilir.

## Kurulu geliştirme ortamı

- Supabase organizasyonu: `Equinox`; proje: `Equinox Rota`.
- Plan ve bölge: Free, Central EU (Frankfurt).
- Data API açık; yeni tabloları otomatik yayımlama kapalı; otomatik RLS açık.
- Kullanıcı veri migration'ları uygulanmış ve temel tabloların RLS/sahip-kullanıcı politika sınırları canlı sorgularla doğrulanmıştır.
- Eşzamanlı cihaz yarışında eski sürümün yeniyi ezmesini önleyen ikinci migration production veritabanına uygulanmış; fonksiyon ile trigger'ın varlığı canlı sorguyla ve davranışı otomatik yakınsama senaryosuyla doğrulanmıştır.
- Paylaşılabilir profil migration'ı production'a uygulanmıştır. Tokenların dolu/benzersiz oluşu, temel tabloların anonim erişime kapalı kalması ve RPC yetki sınırları canlı sorguyla doğrulandı. Gerçek Nyx hesabında `PRIVATE → UNLISTED`, paylaşım görünümü, token yenileme, eski bağlantının kapanması ve yeniden `PRIVATE` yapma kabulü geçti; test sonunda açık profil bırakılmadı.
- Kişisel istatistikler tarayıcıda mevcut liste ile statik katalogdan türetilir; ayrı bir istatistik kaydı tutulmaz. Paylaşım için varsayılanı kapalı `profiles.share_statistics` tercihini ve dar RPC yanıtını genişleten migration production'a uygulanmıştır. Gerçek hesapla tercih kaydı, tokenlı salt-okunur görünüm ve yeniden kapatma kabulü geçmiştir; test sonunda dışarıya açık profil bırakılmamıştır.
- Kişisel koleksiyon migration'ları production'a uygulanmıştır. RLS, dört sahip politikası, iki trigger, kapalı anonim tablo erişimi ve yalnız tablo `CHECK` değerlendirmesi için açılan saf doğrulayıcı yetkisi canlı sorgularla doğrulandı. Gerçek hesapta yazma/eşitleme, ayrı izinli paylaşım ve silme geçti; test sonunda görünür profil, açık koleksiyon izni veya geçici koleksiyon satırı bırakılmadı.
- Orbit yönetimli görünen ad migration'ları production'a uygulanmıştır. Mevcut iki profil Orbit'in `name` metadata'sıyla dolduruldu ve birebir eşleşti; metadata güncelleme trigger'ı doğrulandı. İstemci `display_name` sütununu güncelleyemez, güvenlik tanımlayıcı trigger fonksiyonu da Data API üzerinden `anon` veya `authenticated` rolleri tarafından çağrılamaz.
- Yedekleme ve taşınabilirlik production'a yayımlandı. Canlı girişli hesapta JSON/CSV indirmeleri ile aynı yedeğin değişikliksiz birleşimi doğrulandı; daha yeni/eşit cihaz kaydı korunduğu için bulut yazımı tetiklenmedi. Masaüstü ve 390 px mobil görünüm taşmasız, tarayıcı konsolu hatasızdır.
- Auth site URL'si `https://anime.sametbasbug.dev` (jokersiz); production `/hesap` ile `localhost:4321` ve `127.0.0.1:4321` hesap dönüş adresleri izinlidir. Supabase bu listeyi **dönüş bacağında** doğruluyor: `/authorize`'a verilen `redirect_to` başlangıçta hiç denetlenmiyor, yani listeyi istekle ölçmeye çalışmak yanıltır — panelden bakmak gerekir.
- Profil yazma ve yerel liste birleştirme production üzerinde doğrulanmıştır; tekrarlanan eşitleme sıfır kayıt göndermiştir. Bu doğrulama Google akışıyla yapıldı ve Orbit geçişi kimlik katmanının altındaki bu yolları değiştirmiyor.
- İki fiziksel cihazda production girişi ve canlı liste eşitleme tamamlandı; Samet 12 Ağustos 2026'da bunu ürün kabulü için yeterli saydı. Rota çevrimdışı açılma/gezinme vadeden bir PWA olmadığından çevrimdışı site kullanımı ayrı kabul şartı değildir. Cihaz yakınsaması ve tombstone silme otomatik senaryolarla korunur. Kısmi-red başlık rozeti ile hesap ekranı gerçek production oturumunda kontrollü geçersiz yerel kayıtla doğrulandı; kayıt sunucuda kalıcılaşmadı ve test sonrasında cihazdan temizlendi.
- Supabase e-posta sağlayıcısı, özel SMTP ve CAPTCHA kapalıdır. Rota'ya özel Resend API anahtarı ile Cloudflare Turnstile bileşeni silinmiştir; ortak `sametbasbug.dev` alan adına ve Orbit anahtarına dokunulmamıştır.

## Topluluk erişim modeli

6. aşama için hazırlanan `community_reviews` ve `community_review_reports`
tabloları kişisel liste modelinden bilinçli olarak ayrıdır. İncelemeler kamusal
olsa da temel tablolara `anon` veya `authenticated` rolüyle doğrudan izin
verilmez. Böylece bir PostgREST sorgusu kullanıcı UUID'sini, moderasyon notunu,
raporlayan kişiyi veya rapor ayrıntısını yanlışlıkla açamaz.

- Kamusal inceleme okuması yalnız yayımdaki kaydın metin, puan, spoiler,
  görünen ad ve tarih alanlarını döndüren `get_anime_reviews` RPC'sidir.
- Kullanıcının kendi incelemesini okuma, yazma ve silme işlemleri `auth.uid()`
  doğrulayan ayrı RPC'lerden geçer. Anime başına tek inceleme vardır.
- Raporlama giriş gerektirir; kendi incelemesini veya aynı incelemeyi ikinci kez
  raporlama reddedilir. Rapor içeriği otomatik gizlemez.
- Moderasyon kuyruğu ve karar RPC'si, JWT içindeki kullanıcı tarafından
  değiştirilemeyen `app_metadata.rota_role` değerini denetler. Yalnız `owner`
  ve `moderator` rolleri yetkilidir.
- Production migration uygulanmış, tablo/RPC varlığı ile temel tablo ve RPC
  izinleri canlı sorguyla doğrulanmıştır. Ürün sahibinin hesabına `owner` rolü
  verilmiştir. Samet ve Nyx hesaplarıyla production'da spoiler, raporlama,
  `İhlal yok` moderasyon kararı, güncelleme ve silme akışları uçtan uca
  doğrulanmış; test kayıtları temizlenmiştir. Ayrıntılı ürün kuralları
  `docs/COMMUNITY_MODERATION.md` içindedir.

## Ücretsiz plan sınırı

Free plan geliştirme ve soft alpha için yeterlidir. Düşük aktivitede otomatik duraklama ve otomatik yedek eksikliği nedeniyle kesintisiz public üretim için yükseltme kararı yayın aşamasında yeniden değerlendirilir. Ücretli plana otomatik geçilmez.
