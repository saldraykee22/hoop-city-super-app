# HOOP

Isparta'dan başlayan bir şehir süper uygulaması (prototip). v1'in tek işi: öğrenciye "nerede, kaça yerim / indirim nerede" sorusunun **güncel** cevabını vermek.

> **Kaynak kodu kapalıdır.** Bu repo ürünün vitrinidir; demo veya iş birliği için iletişime geçin.
>
> E-posta: [alperyusufkesici@outlook.com](mailto:alperyusufkesici@outlook.com) · GitHub: [@saldraykee22](https://github.com/saldraykee22)

HOOP'un arkasında çalışan bir ekip yok, tek bir geliştirici ve yapay zekâ ajanlarından oluşan denetimli bir üretim hattı var. Bu README, neyin neden böyle yapıldığını anlatır; kodun kendisini değil.

## Ekran görüntüleri

<table>
  <tr>
    <td><img src="ekranlar/ana.png" alt="Ana ekran" width="390"></td>
    <td><img src="ekranlar/ara.png" alt="Arama ve filtre" width="390"></td>
  </tr>
  <tr>
    <td align="center">Ana ekran</td>
    <td align="center">Arama ve filtre</td>
  </tr>
  <tr>
    <td><img src="ekranlar/mekan.png" alt="Mekân sayfası" width="390"></td>
    <td><img src="ekranlar/gez.png" alt="Gezilecek yerler" width="390"></td>
  </tr>
  <tr>
    <td align="center">Mekân sayfası</td>
    <td align="center">Gezilecek yerler</td>
  </tr>
  <tr>
    <td><img src="ekranlar/berber.png" alt="Berber randevusu prototipi" width="390"></td>
    <td></td>
  </tr>
  <tr>
    <td align="center">Berber randevusu (prototip modülü, v1 kapsamı dışında; işletmeler örnek veridir)</td>
    <td></td>
  </tr>
</table>

## Problem ve çözüm

Bir öğrencinin günlük sorusu basit: *"Bugün nerede, kaça yerim; nerede indirim var?"* Cevabı bulmak için kullanılan araçlar bunu iyi vermiyor:

- Harita uygulamalarında fiyat ya hiç yok ya da aylar öncesinden kalma.
- Fiyat bilgisi sosyal medya yorumlarında, ekran görüntülerinde ve kulaktan kulağa dağılmış durumda.
- İşletmenin kendi menüsü varsa bile güncel mi, porsiyon ne kadar, öğrenci indirimi var mı — belli değil.

HOOP bu boşluğu tek bir yapılandırılmış yerde kapatmayı deniyor: mekân listesi, aranabilir/filtrelenebilir menü ve fiyat, öğrenci indirimleri, çalışma saati, iletişim. Harita ve yol tarifi bilinçli olarak HOOP'un işi değil — kullanıcı tek dokunuşla Google Haritalar'a devredilir.

Kalıcı fark, fiyatın **tazeliği**: her fiyatın yanında son güncelleme tarihi ve kaynağı görünür; kullanıcı tek dokunuşla "bu fiyat yanlış/eski" diyebilir ve bildirim esnafa + yönetici kuyruğuna düşer.

## v1 kapsamı

### Giren

1. **Ana ekran** — arama, hizmet ızgarası, şerit ve raflar; içerik ilk hizmete göre dolar ("bugün indirimde", "100 TL altı", "yeni eklenen fiyatlar").
2. **Mekân listesi + arama + filtre** — kategori, fiyat aralığı, "öğrenci indirimi var", "şu an açık" (yalnız saati doğrulanmış mekânlarda).
3. **Mekân sayfası** — fotoğraf, menü ve fiyatlar (her fiyatın son güncelleme tarihi ve kaynağı görünür), indirimler, çalışma saati, seçilebilir/kopyalanabilir iletişim, "Yol tarifi / Google'da gör" bağlantısı, puan ve yorumlar.
4. **Hesap** — e-posta (tek kullanımlık link) ve Google ile giriş. SMS girişi ücretli olduğu için v1'de yok.
5. **Favoriler.**
6. **Yorum + puan** — ayrıntısı aşağıda.
7. **"Fiyat değişmiş" bildirimi** — kullanıcı tek dokunuşla bildirir; kayıt esnafa ve yöneticiye düşer.
8. **Esnaf paneli (web)** — işletmeyi sahiplenme, menü/fiyat/indirim/fotoğraf/saat güncelleme, yorumlara cevap. Ayrı uygulama değil; genel tasarlanır ki berber randevusu sonradan buraya eklenebilsin.
9. **Yönetici paneli** — sahiplenme onayı, yorum/şikâyet kuyruğu, içerik kaldırma.
10. **Ölçüm** — kişisel veri tutmayan sayaç: günlük/haftalık açan, ertesi hafta geri gelen, hangi ekran. Tutundurmanın tek ölçüsü bu.
11. Düşük maliyetli ekler: nöbetçi eczane bağlantısı, acil numaralar, gezilecek yerler.

### Bilinçli olarak girmeyen

- Berber randevusu, taksi, ev/yurt ilanları, ikinci el, etkinlik takvimi, sipariş, ödeme, harita.
- Push bildirimleri (v1.1 adayı) — önce insanların kendiliğinden geri gelip gelmediği ölçülmeli.
- Kullanıcının kendi fiyat girişi — yalnız "değişmiş" bildirimi var; moderasyon yükü düşük kalsın.
- Doluluk göstergesi: esnaf/kullanıcı bildirimi suistimale açık bulundu; yalnız pasif, toplulaştırılmış ve KVKK uyumlu tasarım ileride değerlendirilecek.

Kapsam kararlarının gerekçesi: her ek özellik, doğrulanması gereken ek veri ve moderasyon demek. v1 tek bir soruya iyi cevap vermeyi seçti.

## Güven tasarımı

Şehir rehberi ürünlerinin en büyük riski, içeriğin ilk günden değersizleşmesi: sahte yorumlar, kopyalanmış fotoğraflar, bir yıl öncesinin fiyatları. HOOP bunu ürün kuralı hâline getirdi.

**Yorum kuralları**
- Yalnız giriş yapmış kullanıcı yorum yazar; mekân başına kişi başı **bir yorum** (düzenlenebilir, tarihi görünür).
- Puan 1–5 ve öğrenciye göre kısa etiketler: fiyat/performans, porsiyon, lezzet, temizlik, hız. Metin isteğe bağlı.
- Esnaf hesabı kendi mekânına yorum/puan veremez; yalnız cevap yazar.
- Esnaf bir yorumu **kaldıramaz** — yalnız bildirebilir ve cevaplayabilir. Güvenin temeli bu.

**Sahte yoruma karşı önlemler**
- Yeni hesap ilk 24 saat yorum yazamaz; günlük yorum sınırı var.
- İsteğe bağlı **"ziyaret doğrulandı"** rozeti: mekândaki HOOP QR'ını okutan kullanıcının yorumunda görünür. Konum izni istenmez.
- Ortalama puan son 6 aya ağırlık verir; 5'ten az yorumu olan mekânda puan yerine "yeni" yazar.
- Her yorumda "bildir" (hakaret, alakasız, sahte, kişisel bilgi); 3 bildirim alan yorum incelemeye kadar gizlenir.
- Basit küfür/telefon/IBAN filtresi yayından önce uyarır.

**Uydurma tohum yorum yok.** Yorum yoksa "ilk yorumu sen yaz" görünür. Gerçek uygulamada hiçbir mekâna, hiçbir işletmeye örnek/sahte yorum, puan veya kampanya yazılmaz; bu, tüm repo kurallarında bağlayıcı. (Eski prototipteki berber modülü, ekranda "örnek işletme" etiketiyle gösterilen tasarım verisi kullanır; gerçek uygulamaya taşınmaz.)

**Fiyat ve fotoğraf dürüstlüğü**
- Her fiyatın **son güncelleme tarihi ve kaynağı** (esnaf / HOOP / kullanıcı önerisi) ürün yüzeyinde görünür.
- Google fotoğrafları kopyalanmaz: telif fotoğrafı çekene aittir, kazıma şartlara aykırıdır. Fotoğraf yalnız kendi çekimimiz veya esnafın yüklediği olabilir.
- Dış kaynaklı görseller lisans bilgisiyle (yazar/lisans/kaynak/tarih) birlikte gösterilir; temsili görsel kullanıldıysa bu ekranda bir kez belirtilir.

Hukuk tarafı da tasarıma girdi: kullanıcı içeriği barındırıldığı için 5651 kapsamında "yer sağlayıcı" yükümlülükleri, KVKK için aydınlatma/hesap silme/saklama süresi ve kullanım şartları + yorum kuralları sayfası yayın öncesi tamamlanacak maddeler olarak tutuluyor.

## Mimari

```mermaid
flowchart TB
    subgraph Istemci["İstemci"]
        RN["Mobil uygulama<br/>React Native (Expo, TypeScript)<br/>Android öncelikli, iOS uyumlu"]
        EP["Esnaf web paneli<br/>(menü, fiyat, indirim, fotoğraf, cevap)"]
        YP["Yönetici paneli<br/>(sahiplenme onayı, moderasyon kuyruğu)"]
        WEB["WebView prototipi<br/>(eski, referans)"]
    end

    subgraph Veri["Veri ve yetki"]
        SB["Supabase / PostgreSQL<br/>şema + RLS politikaları<br/>+ yorum kuralları (tetikleyici ve fonksiyonlar)"]
    end

    subgraph Hat["Veri hattı"]
        OSM["OpenStreetMap<br/>1.622 kayıt / 14 grup"]
        GEZ["Gezilecek yerler<br/>42 yer, lisanslı Commons fotoğrafları"]
        SAHA["Saha verisi<br/>fiyatlı menü, esnaf fotoğrafı"]
    end

    RN -->|okuma/yazma, kullanıcı JWT| SB
    EP -->|yalnız kendi işletmesi| SB
    YP -->|moderasyon ve onay| SB
    WEB -.->|eski prototip| SB
    OSM --> SB
    GEZ --> SB
    SAHA --> SB
```

| Katman | Teknoloji | Neden |
|---|---|---|
| Mobil | React Native + Expo (SDK 58), TypeScript | Tek kod tabanından Android + iOS; Android öncelikli geliştirme, iOS uyumu kodda korunur |
| Veritabanı / yetki | Supabase (PostgreSQL), satır düzeyi güvenlik (RLS) | Yetki veritabanında zorlanır: esnaf yalnız kendi işletmesini, kullanıcı yalnız kendi yorum/favorisini değiştirir |
| İş kuralları | PostgreSQL kısıtları, tetikleyici ve fonksiyonları | Yorum kuralları uygulama katmanına bırakılmaz. Bugün veritabanında uygulanan: kişi başı tek yorum. Sıradaki: 24 saat bekleme, günlük sınır, 3 bildirimde gizleme |
| Paneller | Web (Supabase üstünde) | Ayrı uygulama maliyeti yok; esnaf ve yönetici rolleri aynı veritabanında |
| Ölçüm | Anonim sayaç tablosu | Kişisel veri toplamadan tutundurma ölçümü (KVKK) |
| Eski prototip | WebView + saf JavaScript | Hızlı doğrulama içindi; kaynak kodu referansta tutulur, ürüne taşınmaz |

Altyapı kararı bilinçli: geliştirme ve kapalı test Supabase bulutunda; açık kaynak olduğu için kod değişmeden kendi sunucuya taşınabilir. Gerçek yayında Türkiye'de barındırma planlanıyor (KVKK yurt dışı aktarım şartları nedeniyle).

## Veri

- OpenStreetMap'ten **1.622 kayıt**, **14 grup** altında normalize edildi. Kategori ağacı (yeme-içme, sağlık, konaklama, ulaşım, finans, resmî, alışveriş, kişisel bakım, eğitim, spor, park & doğa, gezilecek, ibadet, diğer hizmetler) hem veriyi hem arayüzü besleyen tek bağlayıcı şema.
- **42 gezilecek yer** kayıtlı; bunların bir kısmı lisanslı Wikimedia Commons fotoğraflarıyla, kalanı temsili görsellerle. Her fotoğrafın lisans/kaynak bilgisi veride tutulur.
- OSM verisi yalnız başlangıç listesi: adres, saat, telefon gibi alanlar kısmen eksik (örn. taksi ve yurt kayıtları OSM'de zayıf). Fiyat verisi hiç yok — fiyatlar sahadan ve esnaftan gelecek.
- İşletme bilgisi zenginleştirmesi yalnız işletmelerin kendi/resmî sitelerinden yapıldı; Google, Yandex veya yemek platformlarından veri alınmadı/kopyalanmadı.
- Ücretsiz yol bilinçli tercih: ücretli yer/zaman verisi API'si satın alınmadı. Gerçek kapsam ancak işletme başvurusuyla dolar.

**Veri kaynakları ve lisanslar:** Mekân verisi © OpenStreetMap katkıcıları, [ODbL](https://opendatacommons.org/licenses/odbl/) lisansıyla. Gezilecek yer fotoğrafları [Wikimedia Commons](https://commons.wikimedia.org/) kaynaklıdır; her fotoğrafın yazarı ve lisansı uygulamada fotoğrafın yanında gösterilir.

## Mühendislik yaklaşımı

Proje, tek geliştiricinin yapay zekâ ajanlarıyla otonom geliştirme yürüttüğü bir hat üzerinde ilerliyor. Yöntem, "ajan yazar, insan umut eder" değil:

- **Yazılı, bağlayıcı kurallar.** Repoda ajanlar için bir kural dosyası var: kapsam dışına dokunma, sır yazma, uydurma veri üretme, koyu tema zorunluluğu, iOS uyumu, kişisel veri tutmama, testi atlatma yasağı (boş test, `skip`, testi silme kabul edilmez), migration dosyasının geriye dönük değiştirilmemesi, her yeni tabloda RLS zorunluluğu.
- **Şef denetimi.** İş küçük parçalara bölünür, her parça testle tanımlanır, ajan teslim eder, şef bağımsız olarak testleri ve diff'i denetler. Kabul, anlatılan iş değil çalışan davranış üzerinden yapılır.
- **Testle kabul.** Veritabanı katmanı gerçek PostgreSQL üzerinde, root/sudo/Docker olmadan koşan bir pytest düzeneğiyle sınanıyor; testler Supabase'in rol ve `auth` şemasını taklit ediyor ki RLS politikaları gerçekten sınansın (süper kullanıcı RLS'i atladığı için testler kullanıcı rolüyle koşuyor). İş, tek kontrol komutu sıfır olmayan kod dönerse teslim edilmiş sayılmaz.
- **Saf iş mantığı ayrımı.** Sıralama, filtreleme, puan hesabı ve metin filtresi React Native'den bağımsız saf TypeScript modüllerinde; ekran bileşenleri ince kalır.
- **Belirsizlikte durma kuralı.** Ürün kararı, kapsam, yasal metin veya ücretli servis gerektiren durumda ajan kendi başına karar vermez; işi bloke olarak raporlar.

**118 otomatik test, hepsi geçiyor** (2026-11-28 itibarıyla, atlanan test yok):

| Alan | Test |
|---|---|
| Veritabanı şeması ve kısıtlar (tablolar, RLS açık mı, puan 1–5, fiyat, fotoğraf lisansı, kişisel veri tutmayan sayaç) | 20 |
| Yetki / RLS (gerçek kullanıcı ve anonim rolleriyle: esnaf başkasının işletmesine dokunamaz, kendi işletmesine yorum yazamaz, yorum silemez, kimse kendini yönetici yapamaz...) | 33 |
| Tek yorum kuralı | 4 |
| Test düzeneğinin kendisi (izolasyon, RLS gerçekten devrede mi) | 6 |
| Yorum metni filtresi (telefon, IBAN sağlaması, e-posta, gizlenmiş küfür; masum metinde yanlış alarm vermeme; 2 mutasyon testi) | 42 |
| Puan hesabı (son 6 aya ağırlık, az yorumda puan yok) | 7 |
| Türkçe harf dönüşümleri (İ/ı) | 6 |

## Durum

Dürüst özet:

- **Var olan:** çalışan bir WebView prototipi (mekân rehberi, gezilecek yerler, şehir bilgisi, berber randevu demosu) ve üzerine kurulmuş **gerçek uygulama iskeleti** — Expo/React Native mobil uygulama, Supabase şeması + RLS politikaları, veritabanı test düzeneği, yorum kuralları ve metin filtresi.
- **Henüz olmayan:** yayın. Uygulama mağazalarda değil, gerçek kullanıcıya açılmadı. Esnaf/yönetici panelleri ve saha fiyat verisi sıradaki işler.
- **Pilot planı:** 20–30 mekânın fiyatlı menüsü ve fotoğrafı sahadan toplanacak, 3–5 esnafla sahiplenme denenecek, kapalı testte 30 öğrenciyle 4 haftalık pilot yapılacak. Pilot ölçütü: 100 kişinin açması, bunların en az %30'unun ikinci hafta geri dönmesi ve en az 20 mekânda fiyatın güncel olması.
- **Doğrulanmamış varsayımlar:** hedef kitle, marka adı, iş modeli (açık etiketli sponsorlu içerik / öne çıkarılmış işletme sayfası) ve pilotun ticari sonucu henüz test edilmedi. Bu README bir başarı iddiası değil, ne yapıldığının kaydı.

## English summary

HOOP is an early-stage city super-app prototype starting in Isparta, Türkiye. Its first version answers one question well: *where can a student eat, at what price, and where are the discounts today?*

- **Product:** searchable place list with filters, place pages showing menu prices with the last-updated date and source, student discounts, opening hours, reviews.
- **Trust by design:** one review per user per place, 24-hour wait for new accounts, QR-based "visit verified" badge (no location permission), ratings weighted toward the last six months, no owner deletion of reviews, and **no fabricated seed reviews** ever. Prices always carry a date and source; Google photos are never copied.
- **Architecture:** React Native (Expo, TypeScript) mobile app, Supabase/PostgreSQL with row-level security enforcing all access rules, database-level review rules (one review per user per place today; waiting period and daily limits next), web panels for business owners and admins, OpenStreetMap-derived seed data (1,622 records across 14 categories, 42 sightseeing entries with licensed Commons photos), and a legacy WebView prototype kept as reference.
- **Engineering:** autonomous AI-agent development under written repo rules, with a supervising engineer and test-gated acceptance: 118 automated tests, all passing (63 database/RLS tests on real PostgreSQL roles, 55 pure-TypeScript business-logic tests), plus type checks.
- **Status:** working prototype plus a real app skeleton. Not published, no users yet; a 20–30 place field pilot is the next step.

Source code is closed. This repository is a showcase; contact **alperyusufkesici@outlook.com** for a demo or collaboration.
