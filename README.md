# Hesap Yöneticisi

Birden fazla Claude hesabını tek yerden yönetmek için **resmi olmayan** bir masaüstü (Windows) ve Android uygulaması.
Hangi hesabın boşta, hangisinin limitinin dolu olduğunu, limitin ne zaman sıfırlanacağını ve hangi projenin hangi hesapta durduğunu tek bakışta gösterir.

> Anthropic ile bağlantısı yoktur. "Claude", Anthropic'in ticari markasıdır.

**İmza: Hexcode 1982**

## Özellikler

- Hesap başına **ayrı oturum**: her hesap kendi çerezleriyle açılır, giriş-çıkış yapmak gerekmez.
- Hesap kartları: Boşta / Dolu durumu, canlı geri sayım, açılış saati.
- **Limit uyarısını otomatik okuma**: "17:10 saatine kadar ücretsiz mesaj hakkınız kalmadı" ve "Duraklatıldı… 17:10 itibarıyla yeniden açılır" gibi yazılardan saati okur, hesabı Dolu yapar; süre dolunca Boşta olur.
- İsteğe bağlı (varsayılan **kapalı**): süre dolunca duraklatılmış sohbetteki "Devam et" düğmesine bir kez basma.
- Proje listesi, durum etiketi (Devam / Yarım / Bitti) ve devir notları. Tüm hesaplarda arama.
- "Boşta olana geç", toplu hesap ekleme, JSON yedek/geri yükleme, günlük limit sayacı.
- Masaüstü: sistem tepsisi, Windows ile (gizli) başlatma, bildirimler, otomatik dosya yedeği (son 7 gün).
- Android: limit sıfırlanınca alarm bildirimi.

## Klasörler

| Klasör | İçerik |
|---|---|
| `desktop/` | Electron uygulaması (Windows) ve testler |
| `android/` | Android Studio projesi (Kotlin + WebView) |

## Masaüstü kurulumu

1. [Node.js](https://nodejs.org) (LTS) kur.
2. `desktop/baslat.bat` dosyasına çift tıkla (ilk açılışta paketleri indirir).
3. Kurulum dosyası (.exe) için `desktop/exe-olustur.bat`; sonuç `desktop/dist` içinde çıkar.

Veriler `%APPDATA%\claude-hesap-yoneticisi` içinde saklanır (oturumlar, `veri.json`, `yedekler\`). Güncellerken bu klasöre dokunma.

## Android kurulumu

1. Android Studio ile `android/` klasörünü aç, Gradle sync bitsin.
2. Build > Build APK(s). Dosya: `android/app/build/outputs/apk/debug/app-debug.apk`.
3. Hesapların ayrı oturumu için telefonda **Android System WebView 110+** gerekir.

## Geliştirme

```
cd desktop
npm install
npm test        # limit uyarısı okuma ve veri temizleme testleri
npm start
```

GitHub Actions: her push/PR'da testler çalışır; APK ve Windows kurulumu elle (workflow_dispatch) ya da `v*` etiketiyle üretilir (denenmedi).
Not: limit okuma mantığı masaüstü ve Android `index.html` dosyalarında kopya olarak durur; birini değiştirirsen diğerini de güncelle.

## Sınırlamalar ve uyarılar

- **Giriş:** Google, gömülü tarayıcılardan girişi engeller. Her hesapta claude.ai'nin **e-posta ile giriş** seçeneğini kullan. Android'de gelen bağlantıyı kopyalayıp üst çubuktaki `Link` ile aç. Üçüncü taraf oturum açma (SSO, Apple vb.) masaüstünde dış tarayıcıya yönlenir.
- **Limitler hesap başınadır.** Uygulama kotaları birleştirmez, sadece takip eder. Mesajları hesaplar arasında otomatik dağıtmaz.
- **Kullanım koşulları:** Çoklu hesap kullanımı ve sayfada betikle okuma/tıklama (özellikle "Devam et" özelliği) Anthropic'in koşullarına aykırı sayılabilir ve hesap kısıtlamasına yol açabilir. Kendi sorumluluğunda kullan.
- Algılama, sayfadaki uyarı yazısına dayanır; yazı değişirse güncellenmesi gerekir. Sohbet içindeki benzer cümleler nadiren yanlış algılanabilir ("Boşta say" ile düzeltilir).
- Android'de uygulama arka planda sistem tarafından durdurulabilir. Bildirim alarmla gelir (birkaç dakika gecikebilir); "Devam et" ve otomatik algılama uygulama çalışırken işler. Android WebView'da mikrofon (sesli mod) desteklenmez.
- Kod sınırlı test edildi; hata bulursan issue aç.

## English (short)

Unofficial multi-account manager for claude.ai (Windows/Electron + Android/WebView). Each account has an isolated session,
shows free/limited status with a live countdown, auto-reads the "limit reached / resumes at HH:MM" banner, tracks projects and handoff notes,
and can optionally click "Continue" once the limit resets (off by default). Not affiliated with Anthropic.
Google sign-in is blocked in embedded browsers, so use email sign-in. Using multiple accounts or scripting the page may violate the provider's terms; use at your own risk.

## Lisans

MIT, Copyright (c) 2026 Hexcode 1982
