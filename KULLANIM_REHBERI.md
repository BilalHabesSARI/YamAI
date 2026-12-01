# YamAI v1.0.1 — Türkçe Kullanım Rehberi

Bu rehber, **YamAI** uygulamasını Windows bilgisayarında ek kurulum yapmadan çalıştırman ve yasal olarak sahip olduğun tek oyunculu oyunlar için güvenle Türkçe yama hazırlaman için hazırlanmıştır.

---

## 1. İndirme ve Başlatma

1. GitHub **Releases** sayfasından güncel YamAI sürüm paketini indir ve klasöre çıkar (ör. `C:\YamAI`).
2. Klasördeki **`YamAI.exe`** dosyasına çift tıkla — ek kurulum veya ek yazılım gerekmez.
3. İlk açılışta Windows Defender SmartScreen uyarısı görünürse, bağımsız ücretsiz uygulama olduğu için **Ek bilgi → Yine de çalıştır** seçeneğiyle devam edebilirsin.
4. Tüm ayarların, çeviri veritabanın (`yamai.db`) ve SHA-256 yedeklerin otomatik olarak yerel `%APPDATA%\YamAI` klasöründe saklanır.

---

## 2. Ücretsiz Gemini API Anahtarı Alma (0 TL · %0 GPU)

YamAI çeviriyi bilgisayarının donanımında değil, Google'ın bulut API sunucularında yapar. İşlemcin ve ekran kartın yorulmaz (`%0 GPU`).

1. Tarayıcıdan **[https://aistudio.google.com/apikey](https://aistudio.google.com/apikey)** adresine git ve Google hesabınla giriş yap.
2. **"Create API key"** butonuna tıkla ve `AIza...` ile başlayan anahtarını kopyala *(kredi kartı gerekmez; anahtarın yalnızca kendi bilgisayarında saklanır)*.
3. **YamAI → Ayarlar** sekmesine gir:
   - Anahtarını **Gemini API Anahtarı** kutusuna yapıştır.
   - Önerilen varsayılan model **`Gemini 3.5 Flash Lite`** (`500 istek/gün · 15 RPM · 70 satır`) olarak hazırdır. Dilersen **"Modelleri Yenile"** butonuna basıp 8 modelli ücretsiz kota havuzundaki diğer modelleri de görebilirsin (günlük toplam `1.120` ücretsiz istek; kotalar her gün `11:00 TRT`'de yenilenir).
   - **Ücretsiz Kota Koruma Modu** kutusunun işaretli olduğundan emin ol.
   - **"Bağlantıyı Test Et"** butonuna bas ve bağlantı onaylanınca **"Ayarları Kaydet"** de.

---

## 3. Adım Adım Yama Hazırlama

### Adım 1: Oyunu Seç ve Analiz Et
1. **Kütüphanem** sekmesinde Steam, Epic Games, GOG, Xbox PC ve Ubisoft Connect oyunların otomatik taranır. Farklı bir klasördeki oyun için **+ Klasör Ekle** butonunu kullanabilirsin.
2. Tek oyunculu ve **Güvenli** etiketli oyunun kartında **Stüdyoda Aç** butonuna tıkla.
3. Sağ üstten **1. Analiz Et & Metinleri Çıkar** butonuna bas.
   - YamAI oyun dosyalarını salt-okunur okur; satır sayısını, Çeviri Belleği (TM) eşleşmelerini, tahmini süreyi ve ücretsiz maliyeti (`$0.00`) gösterir.
   - Şifreli (AES-256) Unreal Engine arşivleri çözülmez; bu tür paketlerde uygulama güvenli bilgi verip durur.

### Adım 2: Çeviri, Sözlük ve Kalite Kontrol
1. **Ayarlar → Türkçe Üslup Profili** varsayılan olarak **Otomatik**tir (oyunun türüne göre **Oyun Bağlam Kartı** üreterek doğal üslup seçer). İstersen *Doğal & Dengeli*, *Samimi & Günlük*, *Dramatik & Ciddi* veya *Resmî* seçebilirsin.
2. **Sözlük** sekmesinde `338` kilitli evrensel oyun terimi hazır gelir; eklemek istediğin özel terimleri veya korunacak karakter adlarını buradan ekleyebilirsin.
3. **2. Çeviriyi Başlat** butonuna bas.
   - Her paket anında yerel veritabanına kaydedilir. İstediğin an **Duraklat** deyip uygulamayı kapatabilir, daha sonra **Kaldığın Yerden Devam Et** ile kaldığın yerden sürdürebilirsin.
   - Bir modelin günlük ücretsiz kotası dolduğunda veya sunucu geçici yoğunluk verdiğinde YamAI **Onaylı Model Geçiş Penceresi** ile kalan kotası açık modelleri sunar.
4. Alttaki **Metin Satırları & Kalite Kontrol** tablosunda dilediğin satıra tıklayıp çeviriyi elle düzeltebilirsin; **Tag Guard** biçim ve değişken etiketlerini (`%s`, `{0}`, `[player]`, `<color>`, `~r~` vb.) anında doğrular.

### Adım 3: Türkçe Yamayı Kur
1. **Türkçe Karakter & Font Modu** (Ayarlar):
   - **Kusursuz Türkçe (Önerilen):** Tüm Türkçe harfleri (`ç, ğ, ı, İ, ö, ş, ü`) korur; desteklenen motorlarda (Unreal, RE Engine, Rockstar RAGE) otomatik Türkçe font / glif tamamlama uygular.
   - **Otomatik:** Oyun fontunun Türkçe desteğini denetler; eksik harf varsa yalnızca kurulum kopyasında uyarlar (veritabanındaki Kusursuz Türkçe korunur).
   - **Standart Font Uyum Modu:** Eski/bitmap fontlu oyunlarda eksik Türkçe harfleri otomatik olarak ASCII karşılıklarına uyarlar.
2. **3. Türkçe Yamayı Kur** butonuna bas.
   - Mümkün olan motorlarda (Unreal `YamAI_TR_P.pak`, Glacier 2 `chunkXpatchY.rpkg`, RE Engine `.patch_XXX.pak`, Ren'Py `game/tl/turkish/`) orijinal oyun arşivine hiç dokunulmadan ayrı mod paketi kurulur.
   - Doğrudan dil dosyası güncellenen motorlarda (Ubisoft Anvil, Rockstar RAGE, Asura, Unity vb.) kurulum öncesi otomatik SHA-256 yedeği alınır.

---

## 4. DLC / Oyun Güncellemesi (Artımlı Delta Yeniden Analiz)

Oyuna sonradan yeni DLC veya güncelleme geldiğinde:
1. Doğrudan dosya değiştiren bir motorda yama kuruluysa önce **Yedekler** sekmesinden **Orijinale Döndür** de *(veritabanındaki mevcut çevirilerin silinmez)*. Ayrı mod paketi kullanan motorlarda buna gerek yoktur.
2. **1. Analiz Et & Metinleri Çıkar** butonuna tekrar bas.
3. YamAI mevcut tüm çevirilerini ve elle düzenlediğin satırları `%100` koruyarak yalnızca yeni eklenen veya değişen satırları tespit eder; **Kaldığın Yerden Devam Et** ile sadece yeni satırları çevirip yamayı güncelleyebilirsin.

---

## 5. Tek Tıkla Orijinale Dönme (Yamayı Kaldırma)

1. Sol menüden **Yedekler** sekmesine gir.
2. İlgili oyunun yanındaki **Orijinale Döndür** butonuna tıkla.
3. YamAI değiştirilen dosyaları SHA-256 doğrulamasıyla orijinal hâline döndürür ve eklediği tüm mod/yama dosyalarını temizler.

---

## 6. Sık Sorulan Sorular

* **Bilgisayarımın ekran kartı veya işlemcisi çeviri sırasında yorulur mu?**
  Hayır. Çeviri bulut API üzerinden yapılır (`%0 GPU`); yalnızca metin gönderilip alınır.
* **İnternetim kesilirse veya günlük ücretsiz kotam dolarsa çevirilerim kaybolur mu?**
  Hayır. Her paket yerel veritabanına (`%APPDATA%\YamAI\yamai.db`) anında kaydedilir; aynı satırlar tekrar çevrilmez.
* **Hile korumalı (çevrimiçi) bir oyun seçersem ne olur?**
  YamAI; Easy Anti-Cheat, BattlEye, Vanguard gibi koruma sistemlerini otomatik algılar ve ban riskini sıfırlamak için oyunu **Hile Koruması Kilidi** ile salt-okunur (`0 bayt yazma`) modda tutar.
* **Ürettiğim Türkçe çeviriyi veya yama dosyasını başkalarıyla paylaşabilir miyim?**
  Hayır. YamAI yalnızca şahsi kullanım (5846 sayılı FSEK m. 38) amaçlıdır; üretilen Türkçe çeviri/işleme metinleri ile yerel oyun dosyaları veya Windows sistem fontlarıyla oluşturulan yama çıktıları, ilgili hak sahiplerinin FSEK m. 21 ve Bern Sözleşmesi kapsamındaki haklarına tabi olup ticari amaçla kullanılamaz ve üçüncü kişilerle paylaşılmamalıdır.
* **YamAI verilerimi geliştiriciye gönderir mi (Gizlilik & KVKK)?**
  Hayır. YamAI geliştiriciye veya üçüncü taraf analitik sunuculara hiçbir telemetri ya da kişisel veri göndermez (6698 sayılı KVKK kapsamında geliştirici veri işlemez). Çeviri sırasında yalnızca senin girdiğin API anahtarıyla doğrudan Google Gemini API sunucularına bağlanılır; yerel veritabanı ve yedekler tamamen kendi bilgisayarında tutulur.
* **Yama kurmadan önce kendi yedeğimi almam gerekir mi?**
  YamAI kurulum öncesi otomatik SHA-256 yedeği alır; buna rağmen (6098 sayılı TBK kapsamında) önemli oyun ve kayıt dosyalarının bağımsız yedeğini almak her zaman kullanıcının kendi sorumluluğundadır.
