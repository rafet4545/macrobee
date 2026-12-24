# Macrobee

Rafet'in kişisel kalori ve calisthenics takip uygulaması. FatSecret tarzı koyu temalı bir PWA (web uygulaması). Telefona "Uygulamayı yükle" ile kuruluyor, Google ile giriş yapılıyor, veriler Firebase'de tutuluyor.

- Canlı adres: https://macrobee-fd6a3.web.app
- Firebase projesi: `macrobee-fd6a3` (Spark, ücretsiz plan)
- Şu an tek kullanıcı Rafet.

## Kurallar (çok önemli)

- **"Ateş" demeden hiçbir kod değişikliği yapma.** "yap", "başla", "ekle", "düzelt" tek başına başlama demek değil. Önce ne yapacağını kısaca anlat, Ateş'i bekle. "Atel" gibi bariz yazım hataları Ateş sayılır.
- Türkçe yanıt ver, Rafet'e "ortak" de. Cevaplar kısa ve telefonda okunacak kadar olsun.
- Rafet'e dosya gönderirsen adı `a-` ile başlasın (örn. `a-macrobee-v2.zip`).
- Güncellemelerde sadece değişen dosyaları gönder. Değişmeyen resim ve ikonları tekrar gönderme.
- Besin değerlerinde uydurma yapma. USDA ya da paket etiketi kaynaklı değer kullan, tahminiyse "yaklaşık" de.

## Dosya yapısı

```
public/
  index.html            Uygulamanın tamamı: HTML + CSS + tek <script type="module">
  sw.js                 Service worker (önbellek). CACHE sürümü her yayında artırılmalı
  manifest.webmanifest  PWA ayarları (ad, ikonlar, renkler)
  firebase-config.js    Firebase web yapılandırması (gizli değil)
  icons/                Arı ikonları (192, 512, maskable, favicon, apple-touch)
firebase.json           Hosting ayarları
firestore.rules         Veritabanı kuralları (otomatik YÜKLENMİYOR, aşağıya bak)
.firebaserc             Varsayılan proje: macrobee-fd6a3
.github/workflows/deploy.yml   main'e push'ta Firebase Hosting'e yükler
KURULUM.md              İlk kurulum notları (eski, CLI yöntemi)
```

Derleme adımı yok, paketleyici yok. Kod düz JavaScript, bilerek tek dosyada.

## Yayınlama

1. `public/sw.js` içindeki `CACHE = 'macrobee-vN'` sürümünü ve `public/index.html` içindeki `VER = N` sayısını birlikte bir artır (ikisi aynı olmalı; yoksa telefonlar eski sürümde kalır).
2. `main`'e commit ve push.
3. GitHub Actions (`Firebase'e yükle`) yaklaşık 40 sn'de yayına alır. Durum: `gh run list -R rafet4545/macrobee -L 1`.
4. Uygulama açılışta ve öne gelince `sw.js`'teki sürüme bakar, yeniyse "Yeni sürüm hazır, Yenile" düğmesi çıkar (tam ekranlarda ve antrenmanda gizli). Sürüm Ben sekmesinin en altında yazar.

Actions, `FIREBASE_SERVICE_ACCOUNT` secret'ı ile sadece **hosting** yükler. Bu anahtarın Firestore kurallarını yükleme yetkisi yok. `firestore.rules` değişirse Rafet'in Firebase konsolunda Firestore → Rules'a elle yapıştırıp Publish demesi gerekir.

## Mimari

- **Firebase SDK:** `www.gstatic.com/firebasejs/12.19.0/` üzerinden dinamik `import()`. İlk ekran Firebase beklenmeden, `localStorage['macrobee.cache']` içindeki son verilerle hemen çiziliyor, Firebase arka planda bağlanıyor.
- **Kapı ekranları:** Tarayıcıda (standalone değilse) sadece "Yükle" ekranı çıkar. iPhone'da Safari/Chrome için "Paylaş → Ana Ekrana Ekle" adımları gösterilir. Test için adresin sonuna `?dev` ekle.
- **Durum:** `S` = kullanıcı verisi, `U` = ekran durumu (view, scr, fn, date...). Her şey `render()` ile `#app.innerHTML`'e çiziliyor. Tıklamalar `data-act` ile `act()` → `actInner()` switch'ine gidiyor.
- **Geri tuşu:** Her ekran değişiminde `history.pushState` (Chrome, kullanıcı dokunuşu olmadan eklenen kayıtları atladığı için ilk dokunuşta bir guard kaydı eklenir). `popstate` durumu geri yükler.
- **Kaydetme:** `saveMain()` (debounce'lu) ve `saveDay(date)`. Snapshot dinleyiciler, yazma bekleyen (hasPendingWrites) güncellemelerde yeniden çizmez. Kullanıcı bir kutuya yazarken render ertelenir (`softRender`).

## Veri yapısı (Firestore)

`users/{uid}` (ana belge):
- `foods` kullanıcının eklediği yiyecekler (`{n, kcal, p, c, f, sf, tf, mf, pf, s, fi, na, ch, k, piece, bc, src}`; değerler 100 g başına, `piece` 1 adet gramı, `bc` barkod)
- `meas` vücut ölçüleri `{bel: {tarih: cm}, ukolR: {...}}` (anahtarlar `MEAS` listesinde; kilo `weights`'te kalır, `boy`un son kaydı `settings.height` ile eşitlenir)
- `weights` `{tarih: kg}`, `settings` (kcal, protein, carb, fat, height, age, sex, eggSize)
- `moves` hareket kütüphanesi `[{id, n, media}]`
- `prog` haftalık program `{0..6: {off, name, items:[{mid, sets, mode:'reps'|'time', reps, secs, restSet, restNext}]}}` (dinlenmeler saniye)
- `anchor` `{date, pi}` kaçırılan antrenman kayması hesabının başlangıcı
- `deloads`, `recent` (son aramalar), `name`, `seeds`, eski alanlar `exercises`, `plan`

`users/{uid}/days/{YYYY-MM-DD}`:
- `log` yenenler `[{n, g, m:'kahvalti'|'ogle'|'aksam'|'ara', ql?, kcal, p, c, f, ...}]` (`ql` adet etiketi, örn. "4 adet (L boy)")
- `wo` o günün antrenmanı `{pi, name, fin, startAt, finAt, items:[{...programItem, n, doneSets, log:[{kg, reps, skip?:'set'|'move'}]}]}` (atlanan setler de `doneSets`'i artırır; gerçekten yapılan için `doneReal(it)`)
- `steps`, `act` (ekstra aktiviteler `[{t, min, kcal?}]`), `exs` (eski)

`profiles/{uid}`: `{name, email, photo, created, lastSeen}`. Her kullanıcı açılışta ve birkaç dakikada bir kendi profilini günceller. Admin paneli (`vAdmin`, Ben sekmesinde) sadece `ADMIN_UIDS` içindeki kullanıcıya görünür; kurallarda da aynı UID tanımlı olmalı. Diğer kullanıcıların yemek/antrenman verisi admin dahil kimseye açık değil.

Fotoğraflar (form fotoğrafları ve hareket görselleri) **sadece telefonda**, IndexedDB `macrobee-media`, store `m`. Anahtarlar `form:YYYY-MM-DD`, `form:YYYY-MM-DD#2`..., `move:{id}`. Firebase Storage kullanılmıyor (Blaze plan gerektiriyor). Zip yedekleme `vYedek` ekranında (JSZip, cdnjs), ama Ayarlar menüsü Rafet'in isteğiyle v26'dan beri gizli. Çıkış yapmak fotoğrafları silmez.

## Önemli davranışlar

- **Yiyecek listesi:** `DEF_FOODS` (USDA ortalamaları, ~150 yiyecek) + `S.foods` (aynı adlı kullanıcı yiyeceği varsayılanı ezer). Arama `fold()` ile Türkçe karakter ve kelime sırası bağımsız.
- **İnternet araması ve barkod:** Open Food Facts. İsim araması önce `search.openfoodfacts.org`, olmazsa `cgi/search.pl` (Türkiye filtresiyle). Dakikada ~10 istek sınırı olduğu için arama otomatik değil, butonla/Enter ile. Barkod: `BarcodeDetector` + kamera (ana arka kamera seçimi, zoom, odak, flaş).
- **Yumurta:** Adında "yumurta" geçen (beyaz/sarı hariç) ürünlerde S/M/L/XL adet seçimi (`EGG` yenen kısım gramları). Son seçilen boy `settings.eggSize`.
- **Ondalık giriş:** Türkçe klavye virgül verdiği için ondalıklı kutular `type="text" inputmode="decimal"` ve `numIn()` ile okunuyor. Yeni kutularda da böyle yap.
- **Kayma:** `planFor(date)` anchor'dan itibaren gün gün yürür. Geçmiş bir antrenman günü bitirilmemişse program bir gün kayar (o gün aynı plan tekrarlanır).
- **Yakılan kalori:** Mifflin-St Jeor × 1.2 + adım (boy × 0.415 adım uzunluğu, 0.5 kcal/kg/km) + antrenman (net MET 5, süre startAt-finAt) + aktiviteler (MET tablosu `ACTS`). Hepsi tahmin.
- **Antrenman modu:** Set tamamla / geri al, dinlenme sayacı (son 3 sn bip, bitişte ses + titreşim), Wake Lock, kilo ve tekrar kaydı, set bazında "geçen sefer", kaydırarak ön izleme.

## Test

Firebase'e bağlanmadan arayüzü denemek için:

```bash
cd public && python3 -m http.server 8765
```

Playwright ile `http://localhost:8765/?dev` aç, `localStorage['macrobee.cache']` içine `{"u":{"uid":"u1"},"S":{...}}` şeklinde örnek veri koy ve sayfayı yenile. Uygulama önbellekten çizilir, Firebase isteklerinin başarısız olması bu testte normal. Open Food Facts isteklerini `page.route` ile taklit et. JS sözdizimi kontrolü: script bloğunu ayrı bir `.mjs` dosyasına çıkarıp `node --check`.

## Yapılabilecekler (konuşuldu, henüz yapılmadı)

- Öğün şablonları (sık yenen öğünü tek dokunuşla ekleme).
- Kilo trendine göre kalori hedefini otomatik ayarlama.
