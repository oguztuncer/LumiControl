# LumiControl — Akıllı Aydınlatma Yönetimi

Web Geliştirme; Yapay Zeka eğitim projesi. Fiziksel kontaktör gerektirmeyen Türkçe aydınlatma otomasyonu simülasyonu.

## Kurulum
Node.js 22 LTS veya uyumlu güncel sürüm ve VS Code önerilir. Terminalde proje klasöründe:

```bash
npm install
npm run dev
```
Terminalde gösterilen localhost adresini açın. `npm test` karar motoru testlerini, `npm run build` üretim derlemesini çalıştırır.

## Teknolojiler
React, Vite, JavaScript, JSX/HTML, saf CSS, LocalStorage, Node.js test runner. Grafikler CSS ile çizilir; ek grafik veya CSS kütüphanesi gerekmez.

## Özellikler ve kullanım
- Genel bakış: sanal güç, aktif kontaktörler, tahmini enerji ve arıza sayısı.
- Cihazlar: bölge ekleme, silme, ad/güç değiştirme, manuel kontrol, arıza simülasyonu.
- Zamanlama: haftalık günler, açılış/kapanış saatleri, özel kapalı tarihler. Gece yarısını aşan program başlangıç gününe bağlıdır. Eşit saatler kapalıdır.
- Akıllı kontrol: program + ışık eşiği + isteğe bağlı hareket koşulu. Sanal tarih/saat seçerek farklı senaryoları deneyin.
- Enerji analizi: sabit sensör değerleriyle 24 saatlik dakika bazlı tahmin; kWh = W × saat / 1000. Tarife örnek ve düzenlenebilir.
- Olay geçmişi: son 300 durum kaydı. İlk açılışta başlangıç durumları da kaydedilir.

## Veri modeli ve karar motoru
Her cihaz kimlik, ad, güç, mod, manuel komut, başlangıç/bitiş, haftanın günleri, ışık eşiği, hareket koşulu ve arıza bayrağı içerir. Arıza tüm modlardan önceliklidir. Manuel mod takvimden bağımsızdır; otomatik modlar özel gün ve saat kurallarına uyar. Akıllı mod ayrıca sensör koşullarını değerlendirir. Ayarlar ve kayıtlar tarayıcıda saklanır.

## Yapay zeka kullanımı
ChatGPT ile fikir geliştirme, kapsam ve ekran planlama, veri modeli, React kodu, CSS, karar motoru, otomatik testler ve README taslağı hazırlandı. Karar motoru için beş otomatik test çalıştırıldı ve geçti. npm kayıt sunucusuna geliştirme ortamından erişilemediği için tarayıcı testi ve üretim derlemesi yerel ortamda doğrulanmalıdır. Uygulamanın akıllı modu makine öğrenmesi değil, açıklanabilir kural tabanlı algoritmadır.

## Ekran görüntüsü
Uygulamayı çalıştırdıktan sonra ana ekranın gerçek ekran görüntüsünü `docs/screenshot.png` olarak kaydedin. Bu adım henüz tamamlanmadı.

## Yayınlama
GitHub'da public `LumiControl` deposu oluşturun, proje dosyalarını yükleyin (node_modules hariç). Vercel'de Add New Project ile depoyu içe aktarın, Vite preset, build `npm run build`, output `dist` seçin ve Deploy yapın. GitHub ve canlı URL'yi teslim formuna ekleyin.

## Sınırlar
Fiziksel kontrol, uzaktan cihaz bağlantısı, sunucu ve gerçek ölçüm yoktur. Tarayıcı kapalıyken otomasyon çalışmaz. LocalStorage yalnızca ilgili tarayıcıya aittir. Her cihaz için bir günlük saat aralığı tanımlanabilir. Akıllı kurallar ışık ve hareket koşullarıyla sınırlıdır.
