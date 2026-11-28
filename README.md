<p align="center"><img src="assets/kapak-en.png" alt="HOOP" width="100%"></p>

<p align="center"><b>English</b> · <a href="#türkçe">Türkçe</a></p>

<p align="center"><b>Where to eat, at what price — kept current, in your city.</b><br>
HOOP is a city super-app designed to work in any city. Its first version answers one question well:
where can I eat today, at what price, and where is the discount? The prototype is being tested in
Isparta, Türkiye.</p>

<p align="center"><a href="mailto:alperyusufkesici@outlook.com?subject=HOOP%20demo%20request">Request a demo</a></p>

> [!NOTE]
> The source code is closed. This repository is the product showcase; get in touch for a demo or collaboration.

- 💸 **Current prices, with a date:** every price shows when it was last updated and where it came from — no menus from months ago.
- 🛡️ **Designed against fake reviews:** no fabricated seed reviews, owners cannot delete reviews, one review per person per place.
- 🏙️ **A super-app that starts with one question:** priced menus and discounts first; barbershops, taxis and classifieds are next in line.

### v1 focus: food prices (design target, M1)

<table>
  <tr>
    <td align="center"><img src="ekranlar/tasarim-ana.png" alt="Home" width="200"></td>
    <td align="center"><img src="ekranlar/tasarim-ana-2.png" alt="Nearby places with prices" width="200"></td>
    <td align="center"><img src="ekranlar/tasarim-mekan.png" alt="Place page" width="200"></td>
    <td align="center"><img src="ekranlar/tasarim-mekan-2.png" alt="Menu, discount and review" width="200"></td>
  </tr>
  <tr>
    <td align="center">Home: today's deals, under 100 ₺</td>
    <td align="center">Nearby, with prices and freshness</td>
    <td align="center">Place page</td>
    <td align="center">Menu prices, discount, verified review</td>
  </tr>
</table>

<sub>Design mockups with sample data: the places, prices and AI-generated example photos are illustrative and do not represent real businesses.</sub>

<details>
<summary><b>Working prototype (current build, earlier visual style)</b></summary>

<p align="center"><img src="assets/demo.gif" alt="HOOP prototype demo" width="300"></p>

<sub>The prototype that runs today (earlier visual style). Sample listings on the home and place screens use AI-generated example photos.</sub>

</details>

## Vision: one city, one app

v1 stays focused on food prices. The same app, account and trust rules are designed to carry the next services, one at a time, in the order of the roadmap.

<table>
  <tr>
    <td align="center"><img src="ekranlar/vizyon-ana.png" alt="Home: one account, every service" width="230"></td>
    <td align="center"><img src="ekranlar/vizyon-berber.png" alt="Barbershop booking" width="230"></td>
    <td align="center"><img src="ekranlar/vizyon-taksi.png" alt="Taxi guide (stands, fare ranges)" width="230"></td>
  </tr>
  <tr>
    <td align="center">Home: one account, every service</td>
    <td align="center">Barbershop booking</td>
    <td align="center">Taxi guide (stands, fare ranges)</td>
  </tr>
  <tr>
    <td align="center"><img src="ekranlar/vizyon-ev.png" alt="Rooms & dorms" width="230"></td>
    <td align="center"><img src="ekranlar/vizyon-etkinlik.png" alt="Events this week" width="230"></td>
    <td align="center"></td>
  </tr>
  <tr>
    <td align="center">Rooms & dorms</td>
    <td align="center">Events this week</td>
    <td align="center"></td>
  </tr>
</table>

<sub>Concept screens, not built yet. Sample data and AI-generated example photos; they do not represent real businesses. Every service follows the same rules as food: dated prices with a source, verified reviews or owners, one account. HOOP does not take payments and does not dispatch cars.</sub>

## By the numbers

<table>
  <tr>
    <td align="center"><h3>1,622</h3>places in the pilot city</td>
    <td align="center"><h3>14</h3>categories</td>
    <td align="center"><h3>42</h3>sights</td>
    <td align="center"><h3>118</h3>automated tests</td>
  </tr>
</table>

## Why HOOP?

- In map apps, prices are either missing or months out of date.
- Price information is scattered across social media comments, screenshots and word of mouth.
- Even when a business has a menu, it is unclear whether it is current, how big the portion is, or whether there is a student discount.

HOOP tries to close that gap in a single structured place. Maps and directions are deliberately not HOOP's job: the user is handed over to Google Maps with one tap.

## Built for any city

**Pilot city: Isparta, Türkiye** — a university city where the prototype is being tried out. Isparta is the pilot, not the product definition.

Why the design carries over to other cities:

- The data pipeline works on OpenStreetMap's worldwide, standard tags (`amenity`, `shop`, `tourism`…). A new city starts with the same import, changing only the region.
- The category tree is independent of any city.
- The rules for prices, reviews, ownership and trust are not city-specific.
- The stack is built on open-source components (Supabase/PostgreSQL) and can be hosted per region.

What does not exist yet — stated plainly:

- No multi-city field in the database yet.
- No interface language support yet; the UI is Turkish only.
- Country-specific text-filter rules are not generalised yet; they currently cover Turkish phone and IBAN formats.

These are planned as a **"multi-city & localization"** step after M5 in the roadmap.

### Proof: the same screen, two cities

<table>
  <tr>
    <td align="center"><img src="ekranlar/kesfet-isparta.png" alt="Discover Isparta" width="260"></td>
    <td align="center"><img src="ekranlar/kesfet-edirne.png" alt="Discover Edirne" width="260"></td>
  </tr>
  <tr>
    <td align="center">Isparta (pilot city)</td>
    <td align="center">Edirne (second prototype city)</td>
  </tr>
</table>

<sub>Design mockup with real places and real photos: every photo comes from Wikimedia Commons and is shown with its author and licence. Isparta is the pilot; Edirne shows how the same screen and data pipeline carry to another city.</sub>

## How it makes money (hypotheses to be tested)

- **Clearly labelled sponsored content** — promotion whose sponsored nature is never hidden from the user.
- **Promoted business page** — a package where a business enriches its own page.
- **Photo/video production package** — on-site shooting and content production for a business.

**Not validated yet.** None of these three models has been tested; none is verified revenue, a partnership or investment.

## Roadmap

| Step | Work | Status |
|---|---|---|
| M0 | Supabase schema + RLS + business/admin web panel skeleton | 🔄 schema, RLS, rating calculation and text filter ready; review rules and panels next |
| M1 | React Native app, read-only: home screen, list, place page (with OSM data) | ⏳ |
| M2 | Account, favourites, reviews, "price changed" reports, measurement counter | ⏳ |
| M3 | Field: priced menus and photos for 20–30 places, ownership claims with 3–5 businesses | ⏳ |
| M4 | Closed test: Play internal testing + TestFlight, 30 students | ⏳ |
| M5 | 4-week pilot and retention measurement | ⏳ |

## Status

- **What exists:** a working WebView prototype (place guide, places to visit, city information, barbershop booking demo) and a real app skeleton built on top of it — Expo/React Native mobile app, Supabase schema + RLS policies, a database test harness, review rules and a text filter.
- **What does not exist yet:** publishing. The app is not in any store and has not been opened to real users; there are no users. Business/admin panels and field price data are the next tasks.
- **Next pilot:** priced menus and photos for 20–30 places will be collected in the field, ownership claims tried with 3–5 businesses, and a 4-week pilot run with 30 students in a closed test. Pilot criteria: 100 people open the app, at least 30% of them return in the second week, and prices are current in at least 20 places.

<details>
<summary><b>v1 scope</b> — what is in, and what is deliberately out</summary>

### In

1. **Home screen** — search, service grid, rails and shelves; content fills in around the first service ("on discount today", "under 100 TL", "recently added prices").
2. **Place list + search + filters** — category, price range, "has student discount", "open now" (only for places whose hours are verified).
3. **Place page** — photos, menu and prices (every price shows its last-updated date and source), discounts, opening hours, selectable/copyable contact details, a "Directions / view on Google" link, rating and reviews.
4. **Account** — sign-in with email (magic link) and Google. SMS sign-in is left out of v1 because it costs money.
5. **Favourites.**
6. **Reviews + ratings** — details in the Trust design section.
7. **"Price changed" reports** — the user reports with one tap; the record lands with the business and the admin.
8. **Business panel (web)** — claiming a business, updating menu/prices/discounts/photos/hours, replying to reviews. Not a separate app; designed generically so barbershop booking can be added later.
9. **Admin panel** — ownership approval, review/complaint queue, content removal.
10. **Measurement** — a counter that holds no personal data: daily/weekly opens, return visits the following week, which screen. This is the only retention measure.
11. Low-cost additions: on-call pharmacy link, emergency numbers, places to visit.

### Deliberately out

- Barbershop booking, taxis, housing/dorm listings, second-hand goods, event calendar, ordering, payment, maps.
- Push notifications (a v1.1 candidate) — first measure whether people come back on their own.
- User-entered prices — only "changed" reports exist, keeping the moderation load low.
- Occupancy indicator: business/user reporting was found open to abuse; only a passive, aggregated and privacy-compliant design will be considered later.

Rationale for these scope decisions: every extra feature means more data to verify and more moderation. v1 chose to answer one question well.

</details>

<details>
<summary><b>Trust design</b> — honesty in reviews, prices and photos</summary>

The biggest risk for city guide products is that the content loses its value from day one: fake reviews, copied photos, prices from a year ago. HOOP turned this into a product rule.

**Review rules**
- Only signed-in users can write reviews; **one review per person per place** (editable, with a visible date).
- Ratings are 1–5 with short student-oriented tags: value for money, portion, taste, cleanliness, speed. Text is optional.
- A business account cannot review or rate its own place; it can only reply.
- A business **cannot remove** a review — it can only report and reply. This is the foundation of trust.

**Measures against fake reviews** (design decisions; the 24-hour, daily limit and 3-report rules enter the database in the next step)
- New accounts cannot write reviews for the first 24 hours; there is a daily review limit.
- Optional **"visit verified"** badge: shown on the review of a user who scanned the HOOP QR code at the place. No location permission is requested.
- Average ratings are weighted toward the last six months; a place with fewer than 5 reviews shows "new" instead of a rating.
- Every review has a "report" action (insult, irrelevant, fake, personal information); a review receiving 3 reports is hidden pending review.
- A simple profanity/phone/IBAN filter warns before publishing.

**No fabricated seed reviews.** If there are no reviews, "be the first to write one" is shown. In the real app, no sample or fake review, rating or campaign is ever written for any place or business; this is binding across all repository rules. (The barbershop module in the old prototype uses design data labelled "sample business" on screen; it is not carried into the real app.)

**Price and photo honesty**
- Every price shows its **last-updated date and source** (business / HOOP / user suggestion) on the product surface.
- Google photos are never copied: copyright belongs to the photographer and scraping violates the terms. Photos can only be our own shots or uploaded by the business.
- Externally sourced images are shown with licence information (author/licence/source/date); if a representative image is used, this is stated once on screen.

Legal work is part of the design too: hosting user content brings "hosting provider" obligations under Turkish Law 5651; for Turkish data protection law (KVKK) the privacy notice, account deletion and retention periods; and the terms of use + review rules page are tracked as items to complete before publishing.

</details>

<details>
<summary><b>Architecture</b> — components and technology choices</summary>

```mermaid
flowchart TB
    subgraph Client["Client"]
        RN["Mobile app<br/>React Native (Expo, TypeScript)<br/>Android first, iOS compatible"]
        EP["Business web panel<br/>(menu, prices, discounts, photos, replies)"]
        YP["Admin panel<br/>(ownership approval, moderation queue)"]
        WEB["WebView prototype<br/>(legacy, kept as reference)"]
    end

    subgraph Data["Data and access control"]
        SB["Supabase / PostgreSQL<br/>schema + RLS policies<br/>+ review rules (triggers and functions)"]
    end

    subgraph Pipeline["Data pipeline"]
        OSM["OpenStreetMap<br/>1,622 records / 14 groups"]
        GEZ["Places to visit<br/>42 places, licensed Commons photos"]
        SAHA["Field data<br/>priced menus, business photos"]
    end

    RN -->|read/write, user JWT| SB
    EP -->|own business only| SB
    YP -->|moderation and approval| SB
    WEB -.->|legacy prototype| SB
    OSM --> SB
    GEZ --> SB
    SAHA --> SB
```

| Layer | Technology | Why |
|---|---|---|
| Mobile | React Native + Expo (SDK 58), TypeScript | One codebase for Android + iOS; Android-first development, iOS compatibility preserved in code |
| Database / access control | Supabase (PostgreSQL), row-level security (RLS) | Permissions are enforced in the database: a business can only change its own listing, a user only their own reviews/favourites |
| Business rules | PostgreSQL constraints, triggers and functions | Review rules are not left to the application layer. Enforced in the database today: one review per person per place. Next: 24-hour wait, daily limit, hiding after 3 reports |
| Panels | Web (on top of Supabase) | No separate app cost; business and admin roles live in the same database |
| Measurement | Anonymous counter table | Retention measurement without collecting personal data (KVKK) |
| Legacy prototype | WebView + plain JavaScript | Built for fast validation; the source is kept as reference and not carried into the product |

The infrastructure choice is deliberate: development and closed testing run on Supabase cloud; because it is open source, it can move to our own servers without code changes. For the real launch, hosting in Türkiye is planned (due to KVKK conditions on transfers abroad).

</details>

<details>
<summary><b>Data and licences</b> — where it came from, what is missing</summary>

- **1,622 records** from OpenStreetMap, normalised under **14 groups**. The category tree (food & drink, health, accommodation, transport, finance, official, shopping, personal care, education, sports, parks & nature, sights, worship, other services) is the single binding schema that feeds both the data and the interface.
- **42 places to visit** are recorded; some carry licensed Wikimedia Commons photos, the rest representative images. Each photo's licence/source information is kept in the data.
- OSM data is only a starting list: fields such as address, hours and phone are partly missing (e.g. taxi and dorm records are weak in OSM). There is no price data at all — prices will come from the field and from businesses.
- Business information enrichment was done only from the businesses' own/official sites; no data was taken or copied from Google, Yandex or food delivery platforms.
- The free route is a deliberate choice: no paid place/time data API was purchased. Real coverage can only fill in through business applications.

**In this repository:** the listings and photos shown in the screenshots are sample listings with AI-generated example photos; they do not represent real businesses.

**Data sources and licences:** Place data © OpenStreetMap contributors, under the [ODbL](https://opendatacommons.org/licenses/odbl/) licence. Sightseeing photos come from [Wikimedia Commons](https://commons.wikimedia.org/); each photo's author and licence are shown next to the photo in the app.

</details>

<details>
<summary><b>Tests</b> — 118 automated tests</summary>

**118 automated tests, all passing** (as of 2026-11-28, no skipped tests):

| Area | Tests |
|---|---|
| Database schema and constraints (tables, RLS enabled, rating 1–5, price, photo licence, personal-data-free counter) | 20 |
| Permissions / RLS (with real user and anonymous roles: a business cannot touch someone else's listing, cannot review its own, cannot delete reviews, nobody can make themselves an admin…) | 33 |
| One-review rule | 4 |
| The test harness itself (isolation, is RLS really active) | 6 |
| Review text filter (phone, IBAN validation, e-mail, disguised profanity; no false alarms on innocent text; 2 mutation tests) | 42 |
| Rating calculation (weighted toward the last 6 months, no rating with few reviews) | 7 |
| Turkish character conversions (İ/ı) | 6 |

</details>

<details>
<summary><b>Engineering approach</b> — agent-built, human-supervised</summary>

The project runs on a pipeline where a single developer carries out autonomous development with AI agents. The method is not "the agent writes, the human hopes":

- **Written, binding rules.** The repository has a rule file for agents: do not touch anything outside scope, never write secrets, never produce fabricated data, dark theme is mandatory, keep iOS compatibility, hold no personal data, no skipping tests (empty tests, `skip` and deleting tests are not acceptable), never rewrite a migration file retroactively, RLS is mandatory on every new table.
- **Supervisor review.** Work is split into small pieces, each piece is defined by a test, the agent delivers, and the supervisor independently checks the tests and the diff. Acceptance is based on working behaviour, not on the story told.
- **Test-gated acceptance.** The database layer is exercised on real PostgreSQL with a pytest harness that runs without root/sudo/Docker; the tests mimic Supabase's roles and `auth` schema so that RLS policies are genuinely tested (tests run as the user role, since a superuser bypasses RLS). A piece of work is not considered delivered if a single check command returns a non-zero code.
- **Separated pure business logic.** Sorting, filtering, rating calculation and the text filter live in pure TypeScript modules independent of React Native; screen components stay thin.
- **Rule to stop on ambiguity.** When a product decision, scope change, legal text or paid service is required, the agent does not decide on its own; it reports the work as blocked.

</details>

## Türkçe

<p align="center"><img src="assets/kapak.png" alt="HOOP" width="100%"></p>

<p align="center"><b>Nerede, kaça yerim — güncel hâliyle, kendi şehrinde.</b><br>
HOOP her şehre uyarlanabilir bir şehir süper uygulaması olarak tasarlandı. İlk sürümde tek soruya iyi
cevap verir: bugün nerede, kaça yerim; indirim nerede? Prototip Isparta'da deneniyor.</p>

<p align="center"><a href="mailto:alperyusufkesici@outlook.com?subject=HOOP%20demo%20iste%C4%9Fi">Demo iste</a></p>

> [!NOTE]
> Kaynak kodu kapalıdır. Bu repo ürünün vitrinidir; demo veya iş birliği için iletişime geçin.

- 💸 **Güncel fiyat, tarihiyle:** her fiyatın yanında son güncelleme tarihi ve kaynağı görünür; aylar öncesinden kalma menü yok.
- 🛡️ **Sahte yoruma karşı tasarım:** uydurma tohum yorum yok, esnaf yorum silemez, kişi başı tek yorum.
- 🏙️ **Tek soruyla başlayan, her şehre uyarlanabilir süper uygulama:** fiyatlı menü ve indirimle başlar; berber, taksi, ilanlar kapıda bekliyor.

### v1 odağı: yemek fiyatları (tasarım hedefi, M1)

<table>
  <tr>
    <td align="center"><img src="ekranlar/tasarim-ana.png" alt="Ana ekran" width="200"></td>
    <td align="center"><img src="ekranlar/tasarim-ana-2.png" alt="Fiyatlı yakındaki mekânlar" width="200"></td>
    <td align="center"><img src="ekranlar/tasarim-mekan.png" alt="Mekân sayfası" width="200"></td>
    <td align="center"><img src="ekranlar/tasarim-mekan-2.png" alt="Menü, indirim ve yorum" width="200"></td>
  </tr>
  <tr>
    <td align="center">Ana ekran: bugün indirimde, 100 ₺ altı</td>
    <td align="center">Yakındakiler: fiyat ve tazelik</td>
    <td align="center">Mekân sayfası</td>
    <td align="center">Menü fiyatları, indirim, doğrulanmış yorum</td>
  </tr>
</table>

<sub>Örnek veriyle tasarım maketi: mekânlar, fiyatlar ve yapay zekâyla üretilmiş örnek fotoğraflar temsilîdir, gerçek işletmeleri göstermez.</sub>

<details>
<summary><b>Çalışan prototip (bugünkü sürüm, önceki görsel stil)</b></summary>

<p align="center"><img src="assets/demo.gif" alt="HOOP prototip demosu" width="300"></p>

<sub>Bugün çalışan prototip (önceki görsel stil). Ana ekran ve mekân sayfasındaki örnek mekânlarda yapay zekâyla üretilmiş örnek fotoğraflar kullanılır.</sub>

</details>

## Vizyon: tek şehir, tek uygulama

v1'in odağı yemek fiyatları. Aynı uygulama, aynı hesap ve aynı güven kuralları sıradaki hizmetleri yol haritasındaki sırayla, tek tek taşıyacak şekilde tasarlandı.

<table>
  <tr>
    <td align="center"><img src="ekranlar/vizyon-ana.png" alt="Ana ekran: tek hesap, tüm hizmetler" width="230"></td>
    <td align="center"><img src="ekranlar/vizyon-berber.png" alt="Berber randevusu" width="230"></td>
    <td align="center"><img src="ekranlar/vizyon-taksi.png" alt="Taksi rehberi (duraklar, ücret aralığı)" width="230"></td>
  </tr>
  <tr>
    <td align="center">Ana ekran: tek hesap, tüm hizmetler</td>
    <td align="center">Berber randevusu</td>
    <td align="center">Taksi rehberi (duraklar, ücret aralığı)</td>
  </tr>
  <tr>
    <td align="center"><img src="ekranlar/vizyon-ev.png" alt="Ev & yurt ilanları" width="230"></td>
    <td align="center"><img src="ekranlar/vizyon-etkinlik.png" alt="Bu hafta etkinlikler" width="230"></td>
    <td align="center"></td>
  </tr>
  <tr>
    <td align="center">Ev & yurt ilanları</td>
    <td align="center">Bu hafta etkinlikler</td>
    <td align="center"></td>
  </tr>
</table>

<sub>Konsept ekranlar, henüz yapılmadı. Örnek veri ve yapay zekâyla üretilmiş örnek fotoğraflar; gerçek işletmeleri göstermez. Her hizmette yemekteki kurallar geçerli: tarihli ve kaynaklı fiyat, doğrulanmış yorum ya da sahip, tek hesap. HOOP ödeme almaz, araç çağırmaz.</sub>

## Rakamlarla

<table>
  <tr>
    <td align="center"><h3>1.622</h3>pilot şehirde mekân kaydı</td>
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

## Her şehre uyarlanabilir

**Pilot şehir: Isparta, Türkiye** — bir üniversite şehri; prototip burada deneniyor. Isparta pilot, ürünün tanımı değil.

Tasarımın başka şehirlere taşınmasının nedeni:

- Veri hattı OpenStreetMap'in dünya çapında standart etiketleriyle (`amenity`, `shop`, `tourism`…) çalışıyor. Yeni şehir aynı içe aktarmayla, yalnız bölge değiştirilerek başlar.
- Kategori ağacı şehirden bağımsız.
- Fiyat, yorum, sahiplik ve güven kuralları şehre özgü değil.
- Altyapı açık kaynak bileşenlerle (Supabase/PostgreSQL) kurulu; bölgeye göre barındırılabilir.

Henüz olmayan — açıkça yazıyoruz:

- Veritabanında çoklu şehir alanı henüz yok.
- Arayüz dil desteği henüz yok; arayüz şu an yalnız Türkçe.
- Ülkeye özgü metin filtresi kuralları henüz genelleştirilmedi; şu an Türkiye telefon ve IBAN biçimlerini kapsıyor.

Bunlar yol haritasında M5 sonrası **"multi-city & localization"** adımı olarak planlandı.

### Kanıt: aynı ekran, iki şehir

<table>
  <tr>
    <td align="center"><img src="ekranlar/kesfet-isparta.png" alt="Isparta'yı keşfet" width="260"></td>
    <td align="center"><img src="ekranlar/kesfet-edirne.png" alt="Edirne'yi keşfet" width="260"></td>
  </tr>
  <tr>
    <td align="center">Isparta (pilot şehir)</td>
    <td align="center">Edirne (ikinci prototip şehri)</td>
  </tr>
</table>

<sub>Gerçek yerler ve gerçek fotoğraflarla tasarım maketi: her fotoğraf Wikimedia Commons'tan, yazarı ve lisansıyla gösterilir. Pilot şehir Isparta; Edirne aynı ekranın ve veri hattının başka bir şehre nasıl taşındığını gösterir.</sub>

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

**Bu repoda:** ekran görüntülerindeki işletmeler ve fotoğraflar örnektir; yapay zekâyla üretilmiş örnek fotoğraflar kullanılır. Gerçek işletmeleri temsil etmez.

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

## Contact · İletişim

<p align="center"><b>Demo or collaboration — get in touch. / Demo veya iş birliği için yazın.</b><br>
<a href="mailto:alperyusufkesici@outlook.com">alperyusufkesici@outlook.com</a> · <a href="https://github.com/saldraykee22">GitHub @saldraykee22</a></p>
