<p align="center"><img src="assets/kapak.png" alt="HOOP" width="100%"></p>

<p align="center"><b>Isparta'dan başlayan, öğrenciye fiyatı söyleyen şehir uygulaması.</b><br>
HOOP ilk sürümde tek soruya iyi cevap verir: bugün nerede, kaça yerim; indirim nerede?</p>

<p align="center"><a href="mailto:alperyusufkesici@outlook.com?subject=HOOP%20demo%20iste%C4%9Fi">Demo iste</a> · <a href="#english-summary">English summary</a></p>

> [!NOTE]
> Kaynak kodu kapalıdır. Bu repo ürünün vitrinidir; demo veya iş birliği için iletişime geçin.

- 💸 **Güncel fiyat, tarihiyle:** her fiyatın yanında son güncelleme tarihi ve kaynağı görünür; aylar öncesinden kalma menü yok.
- 🛡️ **Sahte yoruma karşı tasarım:** uydurma tohum yorum yok, esnaf yorum silemez, kişi başı tek yorum.
- 🏙️ **Tek şehirden başlayan süper uygulama:** Isparta'da fiyatlı menü ve indirimle başlar; berber, taksi, ilanlar kapıda bekliyor.

<p align="center"><img src="assets/demo.gif" alt="HOOP demo" width="300"></p>

<table>
  <tr>
    <td align="center"><img src="ekranlar/ana.png" alt="Ana ekran" width="200"></td>
    <td align="center"><img src="ekranlar/ara.png" alt="Arama ve filtre" width="200"></td>
    <td align="center"><img src="ekranlar/gez.png" alt="Gezilecek yerler" width="200"></td>
    <td align="center"><img src="ekranlar/berber.png" alt="Berber randevusu prototipi" width="200"></td>
  </tr>
  <tr>
    <td align="center">Ana ekran</td>
    <td align="center">Arama ve filtre</td>
    <td align="center">Gezilecek yerler</td>
    <td align="center">Berber randevusu<br><sub>prototip modülü, v1 kapsamı dışında; işletmeler örnek veridir</sub></td>
  </tr>
</table>

## Rakamlarla

<table>
  <tr>
    <td align="center"><h3>1.622</h3>mekân kaydı</td>
    <td align="center"><h3>14</h3>kategori</td>
    <td align="center"><h3>42</h3>gezilecek yer</td>
    <td align="center"><h3>118</h3>otomatik test</td>
  </tr>
</table>

## Neden HOOP?

- Harita uygulamalarında fiyat ya hiç yok ya da aylar öncesinden kalma.
- Fiyat bilgisi sosyal medya yorumlarında, ekran görüntülerinde ve kulaktan kulağa dağılmış.
- İşletmenin menüsü varsa bile güncel mi, porsiyon ne kadar, öğrenci indirimi var mı — belli değil.

HOOP bu boşluğu tek bir yapılandırılmış yerde kapatmayı deniyor. Harita ve yol tarifi bilinçli olarak HOOP'un işi değil: kullanıcı tek dokunuşla Google Haritalar'a devredilir.

## Nasıl gelir getirir? (test edilecek hipotezler)

- **Açık etiketli sponsorlu içerik** — sponsorlu olduğu kullanıcıdan gizlenmeyen tanıtım.
- **Öne çıkarılmış işletme sayfası** — işletmenin kendi sayfasını zenginleştirdiği paket.
- **Foto/video üretim paketi** — işletme için yerinde çekim ve içerik üretimi.

**Henüz doğrulanmadı.** Bu üç model test edilmedi; hiçbiri doğrulanmış gelir, ortaklık veya yatırım değil.

## Yol haritası

| Adım | İş | Durum |
|---|---|---|
| M0 | Supabase şema + RLS + esnaf/yönetici web paneli iskeleti | 🔄 şema, RLS, puan hesabı ve metin filtresi hazır; yorum kuralları ve paneller sırada |
| M1 | React Native uygulama, salt okunur: ana ekran, liste, mekân sayfası (OSM verisiyle) | ⏳ |
| M2 | Hesap, favori, yorum, "fiyat değişmiş" bildirimi, ölçüm sayacı | ⏳ |
| M3 | Saha: 20–30 mekânın fiyatlı menüsü + fotoğrafı, 3–5 esnafla sahiplenme | ⏳ |
| M4 | Kapalı test: Play dahili test + TestFlight, 30 öğrenci | ⏳ |
| M5 | 4 haftalık pilot ve tutundurma ölçümü | ⏳ |

## Durum

- **Var olan:** çalışan bir WebView prototipi (mekân rehberi, gezilecek yerler, şehir bilgisi, berber randevu demosu) ve üzerine kurulmuş gerçek uygulama iskeleti — Expo/React Native mobil uygulama, Supabase şeması + RLS politikaları, veritabanı test düzeneği, yorum kuralları ve metin filtresi.
- **Henüz olmayan:** yayın. Uygulama mağazalarda değil, gerçek kullanıcıya açılmadı; kullanıcı yok. Esnaf/yönetici panelleri ve saha fiyat verisi sıradaki işler.
- **Sıradaki pilot:** 20–30 mekânın fiyatlı menüsü ve fotoğrafı sahadan toplanacak, 3–5 esnafla sahiplenme denenecek, kapalı testte 30 öğrenciyle 4 haftalık pilot yapılacak. Pilot ölçütü: 100 kişinin açması, bunların en az %30'unun ikinci hafta geri dönmesi ve en az 20 mekânda fiyatın güncel olması.

<details>
<summary><b>v1 kapsamı</b> — giren ve bilinçli olarak girmeyen</summary>

### Giren

1. **Ana ekran** — arama, hizmet ızgarası, şerit ve raflar; içerik ilk hizmete göre dolar ("bugün indirimde", "100 TL altı", "yeni eklenen fiyatlar").
2. **Mekân listesi + arama + filtre** — kategori, fiyat aralığı, "öğrenci indirimi var", "şu an açık" (yalnız saati doğrulanmış mekânlarda).
3. **Mekân sayfası** — fotoğraf, menü ve fiyatlar (her fiyatın son güncelleme tarihi ve kaynağı görünür), indirimler, çalışma saati, seçilebilir/kopyalanabilir iletişim, "Yol tarifi / Google'da gör" bağlantısı, puan ve yorumlar.
4. **Hesap** — e-posta (tek kullanımlık link) ve Google ile giriş. SMS girişi ücretli olduğu için v1'de yok.
5. **Favoriler.**
6. **Yorum + puan** — ayrıntısı Güven tasarımında.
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

</details>

<details>
<summary><b>Güven tasarımı</b> — yorum, fiyat ve fotoğraf dürüstlüğü</summary>

Şehir rehberi ürünlerinin en büyük riski, içeriğin ilk günden değersizleşmesi: sahte yorumlar, kopyalanmış fotoğraflar, bir yıl öncesinin fiyatları. HOOP bunu ürün kuralı hâline getirdi.

**Yorum kuralları**
- Yalnız giriş yapmış kullanıcı yorum yazar; mekân başına kişi başı **bir yorum** (düzenlenebilir, tarihi görünür).
- Puan 1–5 ve öğrenciye göre kısa etiketler: fiyat/performans, porsiyon, lezzet, temizlik, hız. Metin isteğe bağlı.
- Esnaf hesabı kendi mekânına yorum/puan veremez; yalnız cevap yazar.
- Esnaf bir yorumu **kaldıramaz** — yalnız bildirebilir ve cevaplayabilir. Güvenin temeli bu.

**Sahte yoruma karşı önlemler** (tasarım kararı; 24 saat, günlük sınır ve 3 bildirim kuralı veritabanına sıradaki adımda giriyor)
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

</details>

<details>
<summary><b>Mimari</b> — bileşenler ve teknoloji seçimi</summary>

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

</details>

<details>
<summary><b>Veri ve lisanslar</b> — nereden geldi, ne eksik</summary>

- OpenStreetMap'ten **1.622 kayıt**, **14 grup** altında normalize edildi. Kategori ağacı (yeme-içme, sağlık, konaklama, ulaşım, finans, resmî, alışveriş, kişisel bakım, eğitim, spor, park & doğa, gezilecek, ibadet, diğer hizmetler) hem veriyi hem arayüzü besleyen tek bağlayıcı şema.
- **42 gezilecek yer** kayıtlı; bunların bir kısmı lisanslı Wikimedia Commons fotoğraflarıyla, kalanı temsili görsellerle. Her fotoğrafın lisans/kaynak bilgisi veride tutulur.
- OSM verisi yalnız başlangıç listesi: adres, saat, telefon gibi alanlar kısmen eksik (örn. taksi ve yurt kayıtları OSM'de zayıf). Fiyat verisi hiç yok — fiyatlar sahadan ve esnaftan gelecek.
- İşletme bilgisi zenginleştirmesi yalnız işletmelerin kendi/resmî sitelerinden yapıldı; Google, Yandex veya yemek platformlarından veri alınmadı/kopyalanmadı.
- Ücretsiz yol bilinçli tercih: ücretli yer/zaman verisi API'si satın alınmadı. Gerçek kapsam ancak işletme başvurusuyla dolar.

**Veri kaynakları ve lisanslar:** Mekân verisi © OpenStreetMap katkıcıları, [ODbL](https://opendatacommons.org/licenses/odbl/) lisansıyla. Gezilecek yer fotoğrafları [Wikimedia Commons](https://commons.wikimedia.org/) kaynaklıdır; her fotoğrafın yazarı ve lisansı uygulamada fotoğrafın yanında gösterilir.

</details>

<details>
<summary><b>Testler</b> — 118 otomatik test</summary>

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

</details>

<details>
<summary><b>Mühendislik yaklaşımı</b> — ajan üretimi, insan denetimi</summary>

Proje, tek geliştiricinin yapay zekâ ajanlarıyla otonom geliştirme yürüttüğü bir hat üzerinde ilerliyor. Yöntem, "ajan yazar, insan umut eder" değil:

- **Yazılı, bağlayıcı kurallar.** Repoda ajanlar için bir kural dosyası var: kapsam dışına dokunma, sır yazma, uydurma veri üretme, koyu tema zorunluluğu, iOS uyumu, kişisel veri tutmama, testi atlatma yasağı (boş test, `skip`, testi silme kabul edilmez), migration dosyasının geriye dönük değiştirilmemesi, her yeni tabloda RLS zorunluluğu.
- **Şef denetimi.** İş küçük parçalara bölünür, her parça testle tanımlanır, ajan teslim eder, şef bağımsız olarak testleri ve diff'i denetler. Kabul, anlatılan iş değil çalışan davranış üzerinden yapılır.
- **Testle kabul.** Veritabanı katmanı gerçek PostgreSQL üzerinde, root/sudo/Docker olmadan koşan bir pytest düzeneğiyle sınanıyor; testler Supabase'in rol ve `auth` şemasını taklit ediyor ki RLS politikaları gerçekten sınansın (süper kullanıcı RLS'i atladığı için testler kullanıcı rolüyle koşuyor). İş, tek kontrol komutu sıfır olmayan kod dönerse teslim edilmiş sayılmaz.
- **Saf iş mantığı ayrımı.** Sıralama, filtreleme, puan hesabı ve metin filtresi React Native'den bağımsız saf TypeScript modüllerinde; ekran bileşenleri ince kalır.
- **Belirsizlikte durma kuralı.** Ürün kararı, kapsam, yasal metin veya ücretli servis gerektiren durumda ajan kendi başına karar vermez; işi bloke olarak raporlar.

</details>

## İletişim

<p align="center"><b>Demo veya iş birliği için yazın.</b><br>
<a href="mailto:alperyusufkesici@outlook.com">alperyusufkesici@outlook.com</a> · <a href="https://github.com/saldraykee22">GitHub @saldraykee22</a></p>

## English summary

HOOP is an early-stage city super-app prototype starting in Isparta, Türkiye. Its first version answers one question well: *where can a student eat, at what price, and where are the discounts today?*

- **Product:** searchable place list with filters, place pages showing menu prices with the last-updated date and source, student discounts, opening hours, reviews.
- **Trust by design:** one review per user per place (enforced today), a 24-hour wait for new accounts (planned), QR-based "visit verified" badge (no location permission), ratings weighted toward the last six months, no owner deletion of reviews, and **no fabricated seed reviews** ever. Prices always carry a date and source; Google photos are never copied.
- **Architecture:** React Native (Expo, TypeScript) mobile app, Supabase/PostgreSQL with row-level security enforcing all access rules, database-level review rules (one review per user per place today; waiting period and daily limits next), web panels for business owners and admins, OpenStreetMap-derived seed data (1,622 records across 14 categories, 42 sightseeing entries with licensed Commons photos), and a legacy WebView prototype kept as reference.
- **Engineering:** autonomous AI-agent development under written repo rules, with a supervising engineer and test-gated acceptance: 118 automated tests, all passing (63 database/RLS tests on real PostgreSQL roles, 55 pure-TypeScript business-logic tests), plus type checks.
- **Status:** working prototype plus a real app skeleton. Not published, no users yet; a 20–30 place field pilot is the next step.

Source code is closed. This repository is a showcase; contact **alperyusufkesici@outlook.com** for a demo or collaboration.
