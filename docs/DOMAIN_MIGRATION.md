# Alan adı geçişi: Equinox Rota

Rota'nın yeni adresi `https://anime.sametbasbug.com`. Alan adı değişikliği yeni veritabanı, kullanıcı, OAuth sağlayıcısı veya uygulama istemcisi oluşturmayı gerektirmez. GitHub Pages özel alan adı **panel/API ayarıdır**; yalnız Astro yapılandırmasını veya GitHub repo adını değiştirmek yeterli değildir.

## Yayın sırası

1. Eski sürümün Pages üretim artifact'ını sakla; anasayfa, /hesap/, işlem ve veri kataloğunu eski sunucuyla bayt düzeyinde karşılaştır. Aynı artifact ile eski adres için geçici statik köprü hazırla. Yeni DNS kaydını sertifika doğrulaması sırasında yalnız DNS olarak tut. Eski adresten yanıt vermeden tek Pages alan adını değiştirme.
2. Aynı Supabase projesi ve aynı `custom:orbit` sağlayıcısı üzerinde mevcut izinli dönüşlere tam `https://anime.sametbasbug.com/hesap` adresini ekle. Eski `.dev/hesap` ve mevcut geliştirme adreslerini koru; joker ekleme. SDK PKCE doğrulayıcısı başlangıç origin'inde saklandığından eski giriş başlangıcı yeni origin'e zorla aktarılmaz. Geçiş sırasında açık giriş akışlarının eski hostta tamamlanabilmesi gerekir.
3. Orbit'te **aynı** `orbit-equinox-rota` istemci satırını, secret'ı, anahtarları ve kullanıcı kimliklerini koru. Orbit'teki callback mevcut Supabase `/auth/v1/callback` adresidir ve değişmez. Rota'da doğrudan Google girişi açılmaz. Yeni Orbit issuer/discovery/JWKS ve callback çalışınca Supabase'de **mevcut** OIDC sağlayıcısının issuer'ını güncelle; boş discovery alanı, kapsamlar ve diğer değerler aynı kalsın. Eski OAuth isterleri sürerken o issuer hâlâ doğrudan hizmet vermelidir.
4. Yeni Pages alan adı ve HTTPS doğrulanınca bu sürümün üretim artifact'ını dağıt. `/data/catalogue.json` ve `/orbit-actions.json` doğrudan 200, sitemap ve canonical'lar yeni domainde olmalı. Var olan Supabase `orbit-eylem` fonksiyonunu aynen kendi endpoint'ine, platform doğrulama seçeneğini değiştirmeden dağıt; varsa `ROTA_CATALOGUE_URL` yeni doğrudan katalog adresini göstermeli. Fonksiyon geçişte yalnız iki kayıtlı Orbit issuer'ını kabul eder, anahtarları ayrı önbellekler ve issuer/JWKS yönlendirmelerini izlemez. Sonra Orbit'de aynı istemci satırının site ve katalog adreslerini beraber değiştir; işlem endpoint'i aynı kalır.
5. İki origin'de gerçek site giriş düğmesinden aynı hesapla giriş ve eski bulut listesini doğrula. Mevcut paylaşım bağlantısında sorgu ve görünürlük; eski/yeni ajan bağlantısında aynı kişi adına okuma kontrol edilir. Yeni origin oturumu başlatır, eski tarayıcı oturumu kopyalanmaz. Supabase Site URL'sini yeni origin'e çevir. Login ve kimlik kanıtı olmadan taşıma tamamlanmış sayılmaz.
6. Eski giriş akışları tamamlanınca eski alan adının **tüm yollarını** .com'a taşıyan, yolu ve sorguyu koruyan 301'i etkinleştir. Kalıcı istisna yoktur. Yeni ve eski Search Console mülklerini, sitemap'i, GitHub About bağlantısını, eski paylaşım bağlantılarının hedefini ve 301 sonrasındaki cevapları doğrula. Geçici statik köprü artık kaldırılabilir.

## Veriler ve geri dönüş

Kayıtlı kullanıcıların bulut arşivi ve paylaşım kayıtları aynı Supabase projesinde durur. Cihaza özel misafir verileri ile oturum çerezleri yeni origin'e otomatik taşınmaz. Uygulamadaki normal JSON dışa aktarma/içe aktarma özelliği değişmez; geçiş için ayrı bir misafir kurtarma hizmeti yoktur.

Eski istemcilerdeki işlemler ve entegrasyonların tamamı yeni issuer ile doğrulanınca eski issuer güven listesinden çıkarılabilir. Geri dönüş gerekirse önceki deployment ve eski DNS/Pages köprüsü aynı veri tabanıyla kullanılabilir; genel 301 öncesi eski köprünün çalıştığı doğrulanmalıdır.
