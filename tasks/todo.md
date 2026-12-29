# karaboga.dev — İki plakanın kaldırılması

**İstek (Cihat, 2026-12-29):** Traffic Racer ve karaboga.dev plakalarını kaldır.

- [x] İki plaka, çevirileri ve yalnızca onların kullandığı stiller silindi
- [x] `DESIGN.md`, `README.md`, `dateModified` ve sitemap `lastmod` güncellendi
- [x] Headless Brave ile 6 genişlik × EN/TR × açık/koyu, JS kapalı, reduced motion
- [x] Cihat'ın onayıyla iki plaka eklendi: CrewNotch ve Reel Pilot. Metin ve çizimler
      repoların README'lerinden; aynı kontroller yeniden koşuldu (135, 0 hata)

---

# karaboga.dev — "Mühendislik monografı" yeniden tasarımı

**İstek:** "Tasarımı çok sofistike hale getir."
**Yön:** Kişi kitap serifiyle konuşur; ölçülen, etiketlenen, tıklanan her şey
teknik yazıyla yazılır; projeler ince çizgili teknik çizimlerle gösterilir;
iki tema aynı paftanın iki kopyasıdır (blueline / blueprint).

## Kararlar (Cihat, 2026-11-30)

| Soru | Karar |
|---|---|
| Yön | Mühendislik monografı |
| Kimlik | Font ve palet serbest; boğa işareti ve isim kalır |
| Palet | Blueline (açık) + Blueprint (koyu), nadir "redline" vurgu |
| Hareket | Orkestre: tek açılış sekansı, scroll'da çizilen plakalar, tema geçişi, mikro etkileşimler |
| Kapsam | Tüm site |
| Mimari | Temiz: her sayfa tek `/site.css`'i kullanır. **"Tek dosya index.html" kararı bununla kalktı.** |
| Deneyim tarihleri | Doğru; Yolcu360 / Bookcars çakışması gerçek |

## Yapılacaklar

### Temel
- [x] Tip numunesi kontrolü: Newsreader + Sofia Sans Semi Condensed seçildi
      (Literata ve Source Serif 4, Barlow ve IBM Plex ile yan yana denendi)
- [x] `/site.css`: token'lar, reset/base, iskelet, ortak bileşenler, makale tipografisi, reduced-motion
- [x] `Dockerfile` COPY listesine `site.css`

### Ana sayfa (`index.html`)
- [x] `<head>`: font linki, `site.css` linki, `theme-color` (SEO alanları aynen)
- [x] Header: işaret (CSS mask), nav'a Notes, kolon cetveli
- [x] Hero: künye şeridi, serif isim, ölçü çizgisi, ön kapak figürü
- [x] İşler: 4 plaka + figürler; önizleme markup/CSS/JS silindi, `header` değişkeni taşındı
- [x] Notlar, deneyim yıl şeridi, hakkımda, stack, iletişim, kolofon
- [x] JS: `setTheme` + View Transition; ölçü değeri, çizim gözlemcisi + güvenlik ağı, ızgara düğmesi, kopyalama onayı
- [x] `STRINGS.tr` yeni anahtarlar

### Diğer sayfalar ve varlıklar
- [x] 3 not sayfası `/site.css`'e taşındı, `notes/notes.css` silindi
- [x] `privacy.html`, `404.html` taşındı
- [x] `og.html` → `og.png`, `manifest.webmanifest`, 6 sayfada `theme-color`
- [x] `DESIGN.md` yeniden yazıldı, `README.md` güncellendi

### Doğrulama
- [x] 320/360/390/768/1024/1440 × EN/TR × açık/koyu × 6 sayfa: taşma ölçümü, konsol
- [x] JS kapalı, reduced-motion, güvenlik ağı, klavye, kopyalama, tema/dil kalıcılığı
- [x] i18n anahtar kapsamı, kontrast (AA), JSON-LD, manifest, iç linkler
- [x] `git diff` ile `<head>` SEO alanları ve mevcut `STRINGS.tr` değerleri
- [x] Docker imajı yerelde derlenmedi (daemon kapalıydı); push sonrası canlıda
      doğrulandı: `/site.css` 200 + gzip, temiz URL'ler, derin 404 stilli, özel dosyalar 404
- [x] Üç code-reviewer ajanı

## Review

**Doğrulama (Playwright 1.65 + Chromium, hepsi çalıştırıldı):** 459 kontrol, 0 hata.
- 6 sayfa × 6 genişlik × açık/koyu (ana sayfa ve 404 ayrıca TR):
  `scrollWidth == clientWidth`, tema ve `lang` doğru, konsol ve ağ hatası yok.
- JS kapalı: tüm bölümler ve 4 plaka görünür, figürler tam çizili, JS'e bağlı
  kontroller gizli. Reduced motion: çalışan animasyon 0, tema yine değişiyor.
- Güvenlik ağı: `IntersectionObserver` susturulunca 1.8 sn sonra `.is-armed` kalmıyor.
- Normal akış: 4 plaka kuruluyor, her biri görünüme girince çiziliyor; nav vurgusu
  5 bölümde doğru; dil ve tema yeniden yüklemede korunuyor; iki kopyala düğmesi
  doğru adresi kopyalıyor, izin yokken adres seçilip bu duyuruluyor.
- Kontrast: en düşük metin oranı 4.74 (seçim), figür etiketleri 4.79+.
- Dockerfile statik denetimi: imaja giren 17 dosya diskte var; sayfaların
  kök-mutlak 10 referansı `try_files` ile çözülüyor; özel dosya sızmıyor.

**Doğrulama ve incelemenin yakaladığı gerçek hatalar (düzeltildi):**
1. 320px'te nav taşıyordu: `@layer page` içindeki 1000px kuralı, `chrome`
   katmanındaki mobil boşlukları eziyordu. Kural 761–1000px aralığına alındı.
2. Fig. 3 yolu dört şeritli çizilmişti; oyunda `laneCount = 3`. Üç şeride indi.
3. Ön kapak figürünün koordinat etiketleri hiç görünmüyordu: genel 480px
   container kuralı, hiçbir zaman 480px'i geçmeyen figürü de kapsıyordu.
4. Açık temada plaka üstündeki soluk etiketler 4.25:1 kalıyordu; `--ink-3` koyulaştı.
5. `<use>` ile çoğaltılan ekran çizimi stil almıyordu (siyah bloklar); iki kez yazıldı.

**Bilinçli olarak yapılmayanlar:**
- 12 satır içi ok/kopyala ikonu mask token'ına taşınmadı (−85 satır olurdu; ikonlar
  eskiden beri böyle, ayrı bir temizlik işi).
- Gerçek Safari ve fiziksel cihazda denenmedi (Playwright WebKit ve Firefox koşuldu).
- `WRITING.md:48` hâlâ var olmayan `notes/_template.html`'e işaret ediyor (eskiden kalma).

**Cihat'ın düzeltmesi (aynı gün, canlıyı gördükten sonra):** "Yazıları daha da
sabitleştir, gereksiz birçok metni kaldır: saat, İstanbul vs." Kaldırılanlar:
canlı saat ve "İstanbul, Türkiye", ismin altındaki piksel sayacı (Safari'de
`ResizeObserver loop` hatası da veriyordu), işaretin alt yazısı ve koordinatları,
"Fig. N" satırları, figürlerde metni tekrar eden etiketler (tam kare hızı, kayıt,
ekran görüntüsü, dokunma, BLoC, Hive CE, index.html, site.css, 12 col) ve
kolofondaki yazı tipi cümlesi. Ardından Cihat tek tek saydı ve şunlar da silindi:
hero alt başlığı ("Thoughtful apps, solid engineering."), künye şeridinin tamamı
("Mobile Software Engineer", "Open to new projects"), İşler / Notlar / Deneyim
tanıtım cümleleri ve iletişim açıklaması. Hero artık isim, çizgi, tek paragraf,
iki bağlantı ve işaretten ibaret.

**Cihat'ın bilmesi gerekenler:**
- "Tek dosya index.html" kimliği bitti; `README.md` ve `DESIGN.md` buna göre yazıldı.
- Ana sayfanın `dateModified` ve sitemap `lastmod` değeri 2026-11-30 yapıldı.
- Not ve privacy başlıklarındaki süs italiği kalktı (metin aynı).
- Yıl şeridi 2021–2026; 2027'de bir hücre eklenmeli.
- `og.png` ve ikonlar 30 gün cache'li; sosyal önizlemeler bir süre eski görseli gösterebilir.

---

# karaboga.dev — AI SEO motoru

**Kaynak:** Julian Goldie'nin "everywhere engine" özeti — 5 hamle.
**Hedef:** ChatGPT / AI Overviews "Flutter geliştirici" konularında Cihat'ın adını anar hâle gelsin.
**Kısıt:** Tek repo, build adımı yok, statik nginx. Uydurma deneyim yok.
**Kararlar (Cihat):** Yazılar İngilizce · ilk taslakları Claude yazar, Cihat onaylar · GSC CSV export'u Cihat verecek.

## Hamle → karaboga.dev karşılığı

| # | Makaledeki hamle | Burada | Durum |
|---|---|---|---|
| 1 | Flywheel: 1 keyword + 1 gerçek örnek → yayın → ping | `/notes/` + `scripts/indexnow.sh` | yapıldı |
| 1 | Birden çok site ağı | **Yapılmadı** — scaled content abuse / link scheme riski; marka tek alan adında | red |
| 2 | Search Console gap/leak avı | `scripts/gsc.py` | yapıldı, gerçek veri bekliyor |
| 3 | Yazım kuralları AI'dan önce | `WRITING.md` | yapıldı |
| 4 | Başkalarının seni anması | `WRITING.md` → "Beyond the site" — paylaşımı Cihat yapar | checklist |
| 5 | Kalan tıklamanın kalitesi | Her not tek net "next step" ile biter | yapıldı |

## Yapılacaklar

### Altyapı
- [x] `sitemap.xml` — ana sayfa `lastmod` güncel, notlar eklendi
- [x] IndexNow anahtar dosyası + `scripts/indexnow.sh`
- [x] Dockerfile — `notes/` ve anahtar kopyalanıyor
- [x] nginx `absolute_redirect off` (yol boyunca bulunan hata, aşağıda)

### /notes/
- [x] `notes/index.html` + ortak `notes/notes.css`
- [x] `BlogPosting` JSON-LD, `author` → `#person`; `Blog` JSON-LD index'te
- [x] Ana sayfada Notes bölümü (TR etiketli, notlar `lang="en"`) + sitemap
- [x] Not 1: `flutter-offline-sync-queue-hive-ce` (boilerplate @ `47bfb7b`)
- [x] Not 2: `headless-chrome-500px-minimum-width` (bu makinede yeniden ölçüldü)
- [ ] **Cihat iki notu satır satır okur** → sonra deploy

### Kurallar & veri
- [x] `WRITING.md` — 11 kural + brief şablonu + yayın checklist'i
- [x] `scripts/gsc.py` — EN/TR export, zip veya CSV
- [ ] Gerçek GSC export'u ile ilk çalıştırma

### Deploy sonrası (Cihat)
- [ ] Push → deploy, sonra `scripts/indexnow.sh`
- [ ] Search Console'da sitemap'i yeniden gönder
- [ ] Boilerplate README'sinden not 1'e link; dev.to'ya canonical'lı cross-post

## Review

**Doğrulama (hepsi çalıştırıldı):**
- Docker imajı (nginx) üzerinde: `/`, `/notes/`, iki not, `/privacy`, anahtar
  dosyası 200; `/notes/nope`, `/WRITING.md`, `/scripts/gsc.py` 404 (sızmıyor).
- Playwright + Chrome for Testing 151: 4 sayfa × 320/360/768/1440 × açık/koyu —
  hepsinde `scrollWidth == clientWidth`, konsol hatası yok; TR'de bölüm başlığı
  "Notlar".
- html-validate (repo stil kuralları hariç) 6 sayfada temiz; JSON-LD'ler geçerli;
  notlardaki tüm iç linkler ve commit'e sabitlenmiş GitHub linkleri 200.
- `gsc.py` sentetik EN zip, TR zip (virgüllü ondalık), düz CSV ve yanlış dosya
  ile denendi.

**Yol boyunca çıkan gerçek düzeltmeler:**
1. nginx `/notes` → `/notes/` yönlendirmesini `http://host:3000/notes/` olarak
   veriyordu; proxy arkasında kırık link olurdu. `absolute_redirect off`.
2. Boilerplate'te `queueOperation` hiç çağrılmıyor — not 1 "offline-first
   uygulamam" değil, "altyapı ve eksikleri" olarak yazıldı.
3. `lessons.md`'deki headless Chrome iddialarından biri (`--dump-dom` ve
   transition) yeniden ölçünce yanlış, biri (500px tabanı) eksik çıktı;
   ders düzeltildi, not 2 ölçülen hâliyle yazıldı.

**Cihat'ın bilmesi gerekenler:**
- Not 1 boilerplate'teki gerçek eksikleri herkese açık yazıyor (8s yorumu,
  idempotency yok, testler ince). İstersen önce repoda düzelt, not "ne
  düzelttim" diye güncellenir — bu da flywheel'in bir sonraki turu.
- Notların tarihi 10 Ekim 2026; deploy günü farklıysa tarihleri güncelle.

---

# karaboga.dev — Tasarım elden geçirme

**Yön:** Rafine minimal (mevcut ember + Geist çizgisinin ustalaşmış hâli)
**Kapsam:** Görsel yenileme + yeni bölümler · İki dilli (TR/EN) · Tek dosya, build yok

---

## Kararlar

- Tek dosya + inline CSS + build adımı yok kuralı korunur (README'nin kimliği).
- Server-rendered markup **İngilizce** kalır → mevcut SEO/JSON-LD/OG bozulmaz.
  TR, `data-i18n` sözlüğüyle istemci tarafında uygulanır. Paylaşılabilir link
  için `?lang=tr`. Ayrı URL olmadığı için hreflang eklenmez (anlamsız olurdu).
- Yıldız sayıları yazılmaz (bayatlar). Yıl + dil + teknoloji etiketi yeter.
- Marka işareti olarak `favicon.svg` içindeki mevcut amblem esas alınır;
  404'teki ayrık lama silüeti onunla değiştirilir.

## Yapılacaklar

### Temel sistem (index.html)
- [x] Tasarım token'ları: renk (+ `--surface`, `--ink-3`), tipografik ölçek,
      boşluk ölçeği, radius, hairline — hepsi tek yerde
- [x] Geist Mono eklenir (yıl, bölüm numarası, etiket, meta için); tabular-nums
- [x] Açık/koyu tema kontrast denetimi (WCAG AA, özellikle ember-on-light)
- [x] Rail düzeni: solda `01 / Work` etiketi, sağda içerik; mobilde tek kolon

### Bölümler
- [x] Header: marka · anchor nav · dil butonu (TR/EN) · tema butonu
- [x] Hero: eyebrow (rol · Istanbul), isim, bio, müsaitlik rozeti, 2 CTA
- [x] 01 Seçili işler — flutter_app_boilerplate, traffic_racer, karaboga.dev
      + "tümü GitHub'da" linki
- [x] 02 Deneyim — **içerik Cihat'tan gelecek**, şimdilik işaretli yer tutucu
- [x] 03 Stack — Mobile / Architecture / Data / Tooling grupları
- [x] 04 Hakkımda — 2 paragraf taslak
- [x] Footer: e-posta, sosyal, ©

### i18n
- [x] `data-i18n` / `data-i18n-label` altyapısı + TR/EN sözlük
- [x] Dil tespiti: localStorage → `?lang` → navigator.language → en
- [x] Dil değişince `<html lang>`, `<title>`, meta description güncellenir

### Hareket & erişilebilirlik
- [x] IntersectionObserver ile kademeli scroll-reveal
- [x] `prefers-reduced-motion` altında tüm hareket kapalı
- [x] Klavye odağı, skip link, aria etiketleri, kontrast

### Diğer dosyalar
- [x] `404.html` — yeni token'lar, açık/koyu tema desteği, marka işareti hizası
- [x] `og.html` — yeni tipografi/palet · `og.png` headless Chrome ile yeniden render
- [x] `manifest.webmanifest` + `theme-color` — palet güncellenirse
- [x] `README.md` — i18n notu, font listesi, dosya tablosu

### Doğrulama
- [x] Headless Chrome ile 4 ekran görüntüsü: masaüstü/mobil × açık/koyu
- [x] TR ve EN ayrı ayrı render kontrolü
- [x] HTML doğrulama + JSON-LD sağlamlığı

## Tamamlananlar
- [x] Boş `lamatia/` klasörü silindi (dangling referans yok — nginx/Dockerfile zaten temizdi)

## Review

**Doğrulama (hepsi çalıştırıldı):**
- Kontrast: her ink/accent token'ı kendi arka planına karşı WCAG AA'yı geçiyor.
  Eski açık tema accent'i (`#e0481f`) normal metin için 3.96:1 ile kalıyordu —
  metin için `--accent-ink` (`#c23d18`, 5.10:1) ayrıldı, `--accent` dekorasyonda kaldı.
- 360px'te `scrollWidth == clientWidth` → yatay taşma yok.
- Konsol hatası yok; TR/EN geçişi `lang` ve `<title>`'ı doğru güncelliyor.
- 38 `data-i18n` anahtarının tamamının TR karşılığı var, fazlalık yok.
- JSON-LD ve manifest geçerli JSON; 4 dış link 200 dönüyor.
- Piksel doğrulaması: masaüstü açık/koyu, 360px mobil TR, 404 açık/koyu, og.png.

**Yol boyunca çıkan iki gerçek düzeltme:**
1. Accent fazla yerdeydi (rail numaraları + 4 şirket adı + CTA + marka noktası).
   `.xp-org` `--ink-2`'ye indi; vurgu artık seyrek.
2. Reveal `rootMargin: -12%` fazla agresifti, uzun ekranlarda görünür alandaki
   içeriği ıskalıyordu → `-5%` / `threshold 0`. Ayrıca güvenlik ağı eklendi:
   observer hiç ateşlenmezse 2.5sn sonra her şey yine de gösteriliyor. Reveal
   dekorasyon; altında sakladığı içerik sayfanın asıl amacı.

**Cihat'ın onayını bekleyen iki içerik notu:**
- Yolcu360 (2022—2024) ile Bookcars.com (2023—2024) tarihleri CV'de çakışıyor.
  Siteye CV'deki hâliyle yazıldı; kasıtlı değilse düzeltilmeli.
- Deneyim bölümü CV'den geldi, LinkedIn'den değil (LinkedIn HTTP 999 ile
  otomatik erişimi engelliyor).
