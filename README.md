# tum-sayfalar-menu

Bu repo, sitede enjekte edilen mega menü script'lerinin (örn. `menu_alti_gorseller.js`)
**içeriğini** barındırır. Script her sayfa yüklendiğinde bu repodaki JSON dosyalarını
`raw.githubusercontent.com` üzerinden otomatik çeker ve menüyü ona göre kurar. Menüde
bir sekme/link eklemek veya kaldırmak için artık siteye enjekte edilen koda dokunmaya
ya da yazılımcıya ihtiyaç yok — bu repodaki ilgili JSON dosyasını düzenleyip `main`
branch'ine push etmek yeterli.

`raw.githubusercontent.com` içeriği sabit 5 dakika (`max-age=300`) önbelleğe alır;
push'tan sonra en geç 5 dakika içinde (script tarafındaki 3 dakikalık ek önbellekle
birlikte toplamda en fazla ~8 dakika) canlıya yansır, ekstra bir action/purge adımına
gerek yok. (Not: Daha önce jsDelivr CDN kullanılıyordu ama onun purge/cache davranışı
güvenilmez çıktı — push sonrası eski içerik beklenenden çok daha uzun süre
sunulmaya devam edebiliyordu; bu yüzden raw.githubusercontent.com'a geçildi.)

Script'in ağ isteği tamamen başarısız olursa (GitHub'a hiç erişilemezse), enjekte
edilen kod menüye **hiç dokunmaz** — sitenin kendi orijinal/native menüsü olduğu gibi
kalır. Yani "yanlış/eski" bir menü göstermek yerine, ya doğru güncel menüyü gösterir
ya da hiç karışmaz.

## Klasör yapısı

```
menus/
  eyup-sabri-tuncer/
    manifest.json        - bu müşteride hangi menülerin aktif olduğunu listeler
    kolonyalar.json       - KOLONYA menüsünün içeriği (layout: "grouped")
    kisisel-bakim.json    - KİŞİSEL BAKIM menüsünün içeriği (layout: "sectioned")
```

Yeni bir müşteri/site eklenmek istenirse `menus/<musteri-adi>/` altında aynı şekilde
bir `manifest.json` + menü dosyaları oluşturulur; script tarafı ayrı bir konudur
(bkz. aşağıdaki "Yeni bir siteye bağlamak" bölümü).

## Var olan bir menüye yeni sekme/link eklemek

1. İlgili dosyayı aç (örn. `kolonyalar.json`).
2. `groups` (grouped layout) veya `columns` (sectioned layout) içine yeni bir başlık,
   sütun veya öğe ekle. Var olan alan adlarını (`title`, `className`, `columns`,
   `items`) değiştirme, sadece içerik ekle/çıkar.
3. Eklediğin etiketin (label) metni sitedeki menüde zaten görünen bir linkin metniyle
   **birebir aynıysa**, gerçek href otomatik eşleşir — hiçbir şey yapman gerekmez.
4. Eşleşmiyorsa (yazım farkı, henüz sitede linki yoksa vb.) aynı dosyadaki
   `fallbackLinks` alanına `"Etiket": "https://..."` şeklinde ekle.
5. Commit + push (`main`).

## Yepyeni bir menü eklemek (aynı sitede, örn. yeni bir kategori sayfası)

1. `menus/eyup-sabri-tuncer/` altına yeni bir `<isim>.json` dosyası oluştur.
   - Kolonya tarzı (2-3 sütunlu, sade link grupları) istiyorsan `kolonyalar.json` ile
     aynı şekli kullan (`"groups": [...]`).
   - Kişisel bakım tarzı (4 sütun, her sütunda başlıklı alt bölümler) istiyorsan
     `kisisel-bakim.json` ile aynı şekli kullan (`"columns": [...]`).
2. `manifest.json`'a yeni bir kayıt ekle:
   ```json
   {
     "id": "yeni-menu-id",
     "menuLinkPath": "/site-menusundeki-link-path",
     "layout": "grouped",
     "dataFile": "<isim>.json"
   }
   ```
   `menuLinkPath`, sitenin ana menüsündeki ilgili linkin adres yoludur (örn.
   `/kolonyalar`) — script bu path'e sahip linki bulup menüsünü onun altına kurar.
3. Commit + push.

Not: `layout` şu an sadece `grouped` ve `sectioned` olarak iki tasarımı destekliyor.
Bu ikisinden birine uyan her menü/sekme tamamen kod dokunmadan, sadece bu repo
üzerinden eklenebilir. Tamamen farklı bir görsel tasarım gerekiyorsa (üçüncü bir
layout tipi) enjekte edilen script'e küçük bir kod eklemesi gerekir.

## Yeni bir siteye bağlamak

Başka bir müşterinin sitesine bu sistemi taşımak için o sitenin enjekte edilen
script'i bu repodaki `menus/<musteri>/` klasörüne işaret edecek şekilde ayarlanmalı
(script içindeki `basePath` alanı). Bu adım kod tarafında küçük bir düzenleme
gerektirir.
