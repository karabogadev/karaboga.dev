# Dersler

## Headless Chrome ile görsel doğrulama

Bu repoda tasarım değişikliğini ekran görüntüsüyle doğrularken üç kez aynı
tuzağa düşüldü: **görüntüdeki kusur sayfada değil, ölçüm yönteminde çıktı.**
Bir sonraki seferde önce yöntemi doğrula, sonra kodu suçla.

- `--window-size` genişliği tam Chrome'da (`--headless` ve `--headless=new`)
  **500px'in altına inmiyor**: 390 istersen 500px layout alırsın, PNG 390'a
  kırpılır — bu "yatay taşma" gibi görünür ama değildir. `chrome-headless-shell`
  (ayrı binary) bu tabana sahip değil. Dar viewport için: shell, sabit genişlikli
  `<iframe>` ya da Playwright `viewport` (emülasyon; 320 gerçekten 320 verir).
  2026-10-10'da Chrome for Testing 151 ile yeniden ölçüldü.
- Taşmayı gözle değil ölçerek doğrula:
  `document.documentElement.scrollWidth` vs `clientWidth`. Iframe içindeki
  taşma ekran görüntüsünde kırpılır, hiç görünmez.
- `scroll-behavior: smooth` + fragment (`#about`) headless'ta yarım kalıyor;
  ekran görüntüsü boş kare yakalayabiliyor. Ölçüm için `scrollBehavior='auto'`.
- `--dump-dom` `load` anında DOM'u alır; load sonrası timer'lar hiç çalışmaz.
  `--virtual-time-budget` timer'ları çalıştırır ama CSS transition'ları
  güvenilir biçimde ilerletmez. Hesaplanan değere değil, sınıfın uygulanıp
  uygulanmadığına bak. Bütçesiz `--screenshot` da geçişi yarıda yakalayabilir.
- Bu makinede taze `--user-data-dir` ile Chrome for Testing `--dump-dom` ve
  `--screenshot`'ta sonsuza dek takılıyor. Bayrağı verme ya da Playwright kullan.

## Yazılara konan iddialar

Bir derse ya da hafızaya dayanan iddia yayınlanmadan önce yeniden üretilir.
`lessons.md`'deki dört headless Chrome iddiasından biri yeniden ölçünce yanlış,
biri eksik çıktı — not olarak yayınlansaydı yanlış bilgi yayılacaktı.

## Reveal animasyonları

Scroll-reveal dekorasyondur; altında sakladığı içerik sayfanın amacıdır.
`opacity: 0` varsayılanını asenkron bir observer'a bağlarken mutlaka zaman
aşımlı bir güvenlik ağı bırak — observer ateşlenmezse içerik kalıcı olarak
görünmez kalır ve bu sessiz bir hatadır.

## Katmanlı CSS ve figürler

2026-11-30 yeniden tasarımında doğrulama ve inceleme şunları yakaladı; hepsi
"doğru görünen ama ölçünce yanlış çıkan" türden:

- `@layer page`, `chrome` katmanını özgüllüğe ve medya sorgusuna bakmadan ezer.
  Sayfa katmanına yazılan geniş bir `max-width` kuralı, ortak dosyadaki mobil
  kuralı da ezer. Sayfa katmanındaki medya sorgularını iki uçtan sınırla.
- `.fig .h` gibi belge kuralları bir `<use>` kopyasının içine ulaşmaz; stil
  alması gereken SVG parçası iki kez yazılır.
- Container query eşiğini yazmadan önce kabın gerçekten ulaşabildiği genişliğe
  bak: 480px altı için yazılan kural, hiç 480px olmayan kapta her zaman geçerlidir.
- Figür de bir iddiadır. Şerit sayısı gibi "çizerken uydurulan" ayrıntı, metindeki
  rakam kadar kaynağından doğrulanır (bkz. "Yazılara konan iddialar").

## Sofistike, daha çok yazı demek değil

2026-11-30: "Çok sofistike" isteğine zanaat gösterisi sayılabilecek küçük
metinler eklendi (canlı saat, piksel sayacı, figür alt yazısı, "Fig. N",
figür içi ikincil etiketler). Cihat canlıyı görünce hepsini "gereksiz" bulup
kaldırttı. Kural:

- Küçük bir etiket eklemeden önce sor: sayfa bunu zaten söylüyor mu? Yanındaki
  metni tekrar ediyorsa ya da yalnızca süsse ekleme.
- Canlı değişen metin (saat, ölçüm) varsayılan olarak yok. Hareketli süs,
  metin değil çizgi olmalı.
- Mobilde hero'da isimden önce meta satırı olmamalı.
- Cihat'ın ölçüsü çıkarılan şeylerde belli oldu: slogan/alt başlık, rol ve
  müsaitlik etiketi, bölüm tanıtım cümleleri, "konuşalım" türü açıklamalar da
  fazlalık. Bir bölüm başlığı ve içeriğinden ibaret; yeni metin önerme.

## İsteği doğru okumak

2026-12-29: "X'i ekleme" isteği "ekle" diye okundu ve istenmeyen bir proje
sayfaya kondu. Kural:

- Türkçede "-me / -ma" ile biten emir olumsuzdur: "ekleme" = ekleme, koyma.
  Cümle iki türlü okunabiliyorsa işe başlamadan tek cümleyle sor.
- Bu repo herkese açık. Private bir repodaki proje, Cihat adını vererek
  istemedikçe ne sayfaya ne de `tasks/` notlarına ya da commit mesajına girer.
