# YamAI v1.0.0 — Türkçe Oyun Yama Stüdyosu

**YamAI**, Steam, Epic Games, GOG, Xbox PC ve Ubisoft Connect kütüphanelerindeki tek oyunculu ve hile korumasız PC oyunlarını otomatik tarayan, bilgisayarının ekran kartını **hiç yormadan (%0 GPU — Bulut API)** doğal Türkçe yamalar hazırlamanı sağlayan Windows masaüstü uygulamasıdır.

> **Lisans:** Ücretsiz Kapalı Kaynak (Freeware) — Tüm hakları **Bilal Habeş SARI**'ya aittir. Detaylar için [LICENSE.txt](LICENSE.txt) ve gömülü açık kaynak bileşenler için [THIRD_PARTY_LICENSES.txt](THIRD_PARTY_LICENSES.txt) dosyalarına bakabilirsiniz.

---

## Hızlı Başlangıç (3 Adımda Kurulumsuz Kullanım)

1. **İndir ve Çıkar:**
   GitHub **Releases** sayfasından güncel sürüm paketini indir, istediğin bir klasöre (ör. `C:\YamAI`) çıkar ve doğrudan **`YamAI.exe`** dosyasına çift tıkla.
   *(Ek Python veya kütüphane kurulumu gerekmez. Bağımsız ücretsiz yazılım olduğu için Windows Defender SmartScreen uyarısı çıkarsa **Ek bilgi → Yine de çalıştır** seçeneğini kullanabilirsin.)*
2. **Ücretsiz Gemini API Anahtarını Ekle (0 TL · %0 GPU):**
   - [Google AI Studio API Key](https://aistudio.google.com/apikey) sayfasına Google hesabınla girip **"Create API key"** butonuna bas (kredi kartı gerekmez).
   - YamAI içinde **Ayarlar** sekmesine yapıştır, **"Bağlantıyı Test Et"** ve **"Ayarları Kaydet"** butonlarına tıkla.
   - *(İstersen anahtar girmeden önce Ayarlar'dan **Demo / Çevrimdışı Test Modu**nu açarak sistemi hemen deneyebilirsin.)*
3. **Analiz Et → Çevir → Yamayı Kur:**
   - **Kütüphanem** ekranından desteklenen tek oyunculu oyununu seç (**Stüdyoda Aç**).
   - **1. Analiz Et & Metinleri Çıkar:** Metin sayısını, tahmini süreyi ve maliyeti (`$0.00`) anında gör. Oyuna sonradan DLC veya güncelleme gelirse **Artımlı (Delta) Yeniden Analiz** mevcut çevirilerini koruyarak yalnızca yeni/değişen satırları yakalar.
   - **2. Çeviriyi Başlat:** Her paket anında yerel SQLite veritabanına (`%APPDATA%\YamAI\yamai.db`) kaydedilir. İnternet kesilse, uygulamayı kapatsan veya günlük kota dolsa bile **Kaldığın Yerden Devam Et** ile tek satır kayıp olmadan sürer.
   - **3. Türkçe Yamayı Kur:** Orijinal dosyalar SHA-256 doğrulamasıyla yedeklenir veya orijinal arşive dokunmadan mod yaması (`YamAI_TR_P.pak`, `chunkXpatchY.rpkg`, `game/tl/turkish/` vb.) kurulur. İstediğin an **Yedekler** sekmesinden tek tıkla orijinale dönebilirsin.

---

## Öne Çıkan Özellikler

| Kategori | Kapsam |
| :--- | :--- |
| **5 Mağaza Tarayıcısı** | Steam, Epic Games, GOG, Xbox PC (`Content` klasörü destekli), Ubisoft Connect + Manuel Klasör Ekleme |
| **Desteklenen Oyun Motorları** | Unreal Engine 4/5 *(şifresiz `.locres`, `.pak`, `.utoc`)*, Unreal Engine 3, Capcom RE Engine *(cerrahi Türkçe glif tamamlama)*, Rockstar RAGE Engine *(GTA IV `.gxt` + otomatik bitmap font)*, Ubisoft Anvil *(cerrahi EOF `.forge`)*, Glacier 2 (`.rpkg`), Asura Engine (`.asr`), Unity, Lithtech Engine, Ren'Py ve Genel Metin (`JSON`, `XML`, `CSV`, `INI`) |
| **8 Modelli Ücretsiz Kota Havuzu** | Varsayılan `Gemini 3.5 Flash Lite` (`500/gün · 15 RPM`) dâhil 8 ücretsiz Gemini modeliyle günlük toplam `1.120` ücretsiz istek (`11:00 TRT` sıfırlama) ve onaylı model geçiş penceresi |
| **Doğal Türkçe Kalite Motoru** | `338` kilitli kalıcı sistem sözlüğü, Oyun Bağlam Kartı, Sahne Bağlam Penceresi, Karakter Adı Koruması, Tag Guard (`[player]`, `{0}`, `<color>`, `%s`, `~r~`, `\n`), Çeviri Belleği (TM) ve Türkçe Font Modları (`Kusursuz Türkçe` / `Otomatik` / `Standart Uyum`) |
| **Güvenlik & Geri Yükleme** | Hile Koruması Kilidi (EAC, BattlEye, Vanguard vb. için salt-okunur 0 bayt yazma koruması), SHA-256 doğrulamalı otomatik yedekleme ve tek tıkla orijinale dönme |

---

## Yasal Bildirimler, Gizlilik ve Hak Sahibi İletişimi

* **Kişisel Kullanım ve Telif (5846 sayılı FSEK & Bern Sözleşmesi):** YamAI hazır oyun yaması, telifli oyun metni, oyun DLL'i veya sistem fontu dağıtmaz. Yalnızca kullanıcının yasal olarak sahip olduğu tek oyunculu oyunlarda şahsi kullanım (FSEK m. 38) içindir. Üretilen Türkçe çeviri/işleme metinleri ile yerel Windows sistem fontları veya oyun dosyaları içeren yama çıktıları, ilgili hak sahiplerinin FSEK m. 21 ve Bern Sözleşmesi kapsamındaki haklarına tabi olup ticari amaçla kullanılamaz ve üçüncü kişilerle paylaşılmamalıdır.
* **Şifre, DRM ve Hile Koruması Politikası:** YamAI şifreli oyun arşivlerini (AES-256 vb.) çözmez; DRM sistemlerini, teknolojik koruma önlemlerini veya hile korumalarını kırmaz / atlatmaz.
* **Gizlilik, Sıfır Telemetri ve 6698 Sayılı KVKK:** YamAI geliştiriciye veya üçüncü taraf analitik sunuculara hiçbir telemetri ya da kişisel veri göndermez; 6698 sayılı KVKK kapsamında geliştirici veri işlemez. Kullanıcı kendi Gemini API anahtarıyla doğrudan Google sunucularına bağlanır; bu aktarım ve yerel cihazındaki verilerden (`yamai.db`, `settings.json`, yedekler) bizzat sorumludur.
* **Sorumluluk ve Yedekleme (6098 sayılı TBK):** Yazılım ücretsiz ve "OLDUĞU GİBİ (AS-IS)" sunulur (uygulanabilir mevzuatın — TBK m. 115 dâhil — izin verdiği azami ölçüde). YamAI otomatik SHA-256 yedekleme sunsa dahi kullanıcı oyun ve kayıt dosyalarının bağımsız yedeğini almaktan bizzat sorumludur.
* **Marka Bildirimi (6769 sayılı SMK):** YamAI bağımsız bir yazılımdır; Google, Steam, Epic Games, GOG, Xbox, Ubisoft veya adı geçen oyun/motor isimleri yalnızca teknik uyumluluk ve tanımlama amacıyla (SMK m. 7/5) anılmaktadır. İlgili şirketlerle resmi bir bağlantı yoktur ve tüm markalar hak sahiplerine aittir.
* **Hak Sahibi Bildirimleri (DMCA / FSEK):** Telif veya marka haklarına ilişkin tüm bildirimler bu GitHub deposunun **Issues** sekmesi veya GitHub'ın resmi DMCA bildirim sistemi (`https://github.com/contact/dmca-takedown`) üzerinden iletilebilir.

Detaylı kullanım adımları ve ipuçları için **[KULLANIM_REHBERI.md](KULLANIM_REHBERI.md)** dosyasına göz atabilirsiniz.
