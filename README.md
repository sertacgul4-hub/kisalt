# Kısalt

[English](README.en.md) · [İndirme sayfası](https://sertacgul4-hub.github.io/kisalt/)

Uzun metinleri karakter ya da satır sınırına sığdıran masaüstü uygulaması: canlı sayaç ve üç farklı kısa versiyon.

## Neler yapar
- Yazarken canlı sayaç: karakter, kelime ve satır; sınır aşılınca kırmızı.
- Hazır sınırlar: LinkedIn notu 400, X 280, SMS 160, Instagram bio 150, çiçek kartı 8 satır.
- Kendi sınırını karakter ya da satır olarak gir.
- Ton seç: aynı, daha resmi, daha samimi. Dil seç: aynı, Türkçe, İngilizce.
- Üç kısa versiyon; her biri sınırla yerelde yeniden sayılır, aşan varsa daha kısası istenir.
- Sayaç anahtarsız ve çevrimdışı çalışır.

## İndir
[Releases](https://github.com/sertacgul4-hub/kisalt/releases/latest) sayfasından:
- **Mac (Apple Silicon):** `.dmg`
- **Windows:** `-setup.exe`

### İlk açılış uyarısı
İlk sürümler Apple notarization ve Windows imzası olmadan yayınlanıyor, bu yüzden işletim sistemi bir kez uyarır.
- **Mac:** Uygulamayı açmayı dene, uyarıyı kapat, sonra **Sistem Ayarları → Gizlilik ve Güvenlik** altında **Yine de Aç**'a bas. Olmazsa Terminal'de: `xattr -cr "/Applications/Kisalt.app"`
- **Windows:** SmartScreen penceresinde **Ek bilgi → Yine de çalıştır**.

## Yapay zekâ anahtarı
Uygulama kendi API anahtarınla çalışır. **Ayarlar**'dan birini seç:
- **Gemini:** [aistudio.google.com/apikey](https://aistudio.google.com/apikey) adresinden Google hesabınla ücretsiz alınır; ücretsiz kotası vardır.
- **Claude:** [console.anthropic.com](https://console.anthropic.com/settings/keys) adresinden; kullandıkça ücretlendirilir.

Model adları Ayarlar → Gelişmiş bölümünden değiştirilebilir.

## Gizlilik
- Anahtarın ve metinlerin yalnızca bu bilgisayarda saklanır.
- Metin, yalnızca bir işlem başlattığında ve yalnızca seçtiğin sağlayıcıya (Google ya da Anthropic) gönderilir.
- Analitik, hesap ya da sunucu yok.
## Geliştirme
Gerekenler: Node 22, Rust, [Tauri ön koşulları](https://v2.tauri.app/start/prerequisites/).
```
npm ci
npm run dev     # geliştirme penceresi
npm run build   # kurulum dosyası
```
Yeni sürüm: `src-tauri/tauri.conf.json` ve `package.json` içindeki sürümü artırıp `main`'e gönder. GitHub Actions `v<sürüm>` etiketini ve sürümü oluşturur, Mac ve Windows dosyalarını Releases'e koyar. Actions sekmesinden **Run workflow** ile elle de başlatılabilir.

## Lisans
MIT
