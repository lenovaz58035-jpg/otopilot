# OtoPilot — Android & Android Auto Projesi (APK)

Bu proje, **OtoPilot** uygulamasının gerçek bir **Android + Android Auto** yerel projesidir:

- **Telefon Ekranı (`MainActivity`):** Tüm özellikler (Yapay Zeka Sohbet + Türkçe ses, Canlı TV & YouTube, Koyu Harita + GPS hız, Canlı Hava Durumu, Ayarlar) tam ekran çalışır.
- **Araç Ekranı (`Android Auto` — `CarAppService`):** Google'ın resmi **AndroidX Car App Library** (`androidx.car.app:app:1.4.0`, kategori: `POI`) ile aracın ekranında görünür:
  - **Hava Durumu & Sürüş Riski:** Open-Meteo'dan canlı veri + Türkçe **Sesli Oku** butonu
  - **Yol Durumu & Yakın Yerler:** Akaryakıt, şarj istasyonu, otopark, oto servis, hastane, dinlenme tesisi (tek dokunuşla Android Auto navigasyonunda açılır)
  - **Yapay Zeka Asistan (Sesli):** Hızlı sorular + telefon ayarından eklenen **Gemini API** anahtarıyla araç hoparlöründen sesli yanıt
  - **Şehir Değiştir:** Telefon uygulaması ile senkronize şehir seçimi
  - **TV / YouTube (Güvenlik Notu):** Google Android Auto kuralları gereği video/TV/YouTube oynatma araç ekranında desteklenmez; araç park halindeyken telefon ekranından kullanılabilir.

> **Önemli:** Telefon ekranında seçtiğiniz şehir ve girdiğiniz Gemini API anahtarı `OtoPilotNative` köprüsü üzerinden Android Auto ekranıyla otomatik senkronize olur.

---

## 1. Hazır `.apk` Dosyasını Bilgisayara Hiçbir Şey Kurmadan Alma (GitHub Actions)

Bu bilgisayarda Node.js / Android Studio / Android SDK kurulu olmadığından en kolay yol bulutta ücretsiz derlemektir:

1. [github.com](https://github.com) üzerinde ücretsiz yeni bir repository oluşturun (örn: `otopilot-android-auto`).
2. Bu klasördeki **tüm dosya ve alt klasörleri** (`.github` klasörü dahil!) repository'ye yükleyin.
3. GitHub'da **Actions** sekmesine girin → **"Build OtoPilot Android Auto APK"** iş akışı otomatik başlar (başlamazsa **Run workflow** deyin).
4. İşlem bitince (yaklaşık 2-4 dk) **Artifacts** bölümünden **`OtoPilot-AndroidAuto-APK`** zip dosyasını indirip içindeki **`app-debug.apk`** dosyasını Android telefonunuza kurun.

*(İsterseniz bilgisayara Android Studio kurarak da bu klasörü açıp **Build → Build APK(s)** ile doğrudan yerel olarak derleyebilirsiniz.)*

---

## 2. APK'yı Android Auto Ekranında Görünür Yapma

Google, Play Store dışından yüklenen geliştirici/test APK'larını varsayılan olarak gizler. Aracınızda görünmesi için telefonunuzda bir kez şu ayarı açın:

1. Telefonunuzda **Ayarlar → Uygulamalar → Android Auto** (veya doğrudan Android Auto ayarları) menüsüne girin.
2. En alttaki **Sürüm (Version)** satırına **10 kez üst üste** dokunun ve geliştirici modunu onaylayın.
3. Sağ üstteki **üç nokta `⋮` → Geliştirici Ayarları** bölümüne girin.
4. **Bilinmeyen Kaynaklar (Unknown sources)** seçeneğini işaretleyin.
5. Telefonu aracınıza bağlayın; **OtoPilot** uygulama menüsünde görünecektir!

---

## 3. Bilmeniz Gereken Sürüş Güvenliği Kısıtı

- **Android Auto** ekranında Google kuralları gereği yalnızca güvenli şablonlar (liste, bilgi paneli, navigasyon yönlendirme, sesli okuma) çalışır; **canlı TV ve YouTube video oynatma yalnızca park halinde telefon ekranında** kullanılabilir.
- **Apple CarPlay** iPhone (`.ipa`) sistemidir; bu `.apk` dosyası yalnızca **Android** telefonlarda ve **Android Auto** araçlarda çalışır.
