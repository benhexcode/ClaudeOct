# Değişiklik günlüğü

## 1.1.0
**Güvenlik**
- Sohbetteki dış bağlantılar hesap oturumunda değil varsayılan tarayıcıda açılır (masaüstü).
- Sayfa izinleri kısıtlandı: yalnızca bildirim, mikrofon ve pano (masaüstü).
- İçe aktarılan/yüklenen veri doğrulanır ve temizlenir (kimlik, tür, uzunluk). Yedekten yüklemeden önce eski veri `_prev` olarak saklanır.

**Veri kaybına karşı**
- Masaüstü: `veri.json` ve son 7 günlük `yedekler/` otomatik yazılır; localStorage silinirse buradan geri gelir.
- Android: veri ayrıca SharedPreferences'a yedeklenir; açılışta alarmlar yeniden kurulur.

**Dayanıklılık / performans**
- Hesap sayfası çökerse ya da bağlantı hatası olursa otomatik yenilenir (masaüstü).
- 30 dakikadır kullanılmayan, boşta hesap sayfaları kapatılır; dolu/bekleyen hesaplar açık kalır (masaüstü ve Android).
- Windows ile başlatınca pencere açılmadan tepsiye iner; pencere boyutu/konumu hatırlanır; Windows kapanışını engellemez.

**Android**
- Limit penceresi panelde ayarlı varsayılan süreyle açılır; dokunma hedefleri büyütüldü.

**Geliştirme**
- `npm test` (Node yerleşik test koşucusu): limit uyarısı okuma ve veri temizleme testleri.
- CI: her push/PR'da testler; APK ve Windows kurulumu elle ya da `v*` etiketiyle.
- `.gitattributes` ile `.bat` dosyaları CRLF kalır.

## 1.0.0
İlk sürüm: hesap başına ayrı oturum, durum paneli, otomatik limit algılama, isteğe bağlı "Devam et", tepsi, alarm bildirimi.
