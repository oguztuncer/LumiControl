
# LumiControl — Akıllı Aydınlatma Yönetimi

Web Geliştirme; Yapay Zeka eğitim projesi kapsamında geliştirilen, fiziksel kontaktör gerektirmeyen Türkçe akıllı aydınlatma otomasyonu simülasyonu.

## Canlı Uygulama

[LumiControl - Canlı Demo](https://lumi-control-blue.vercel.app)

## Projenin Amacı

Aydınlatma sistemlerinin web tabanlı bir kontrol paneli üzerinden yönetilmesini, zamanlanmasını ve sensör koşullarına göre otomatik olarak kontrol edilmesini simüle etmek.

Proje, akıllı bina sistemleri, enerji yönetimi ve endüstriyel otomasyon uygulamalarının web teknolojileriyle birleştirilmesini amaçlamaktadır.

## Kullanılan Teknolojiler

- HTML5
- CSS3
- JavaScript
- React
- Vite
- LocalStorage
- Node.js Test Runner
- Visual Studio Code
- GitHub
- Vercel
- ChatGPT
- OpenAI Codex

## Kurulum

Node.js 22 LTS veya uyumlu güncel bir sürüm gereklidir.

```bash
git clone https://github.com/oguztuncer/LumiControl.git
cd LumiControl
npm install
npm run dev
```

Terminalde gösterilen localhost adresini tarayıcıda açın.

### Test ve Üretim Derlemesi

```bash
npm test
npm run build
```

## Özellikler

### Genel Bakış

- Aktif kontaktör sayısı
- Anlık sanal güç
- Günlük tahmini enerji tüketimi
- Arıza durumu takibi

### Cihaz Yönetimi

- Yeni aydınlatma bölgesi ekleme
- Cihaz silme ve düzenleme
- Manuel açma ve kapama
- Kurulu güç ayarlama
- Arıza simülasyonu

### Zamanlama ve Takvim

- Haftalık çalışma programı
- Otomatik açılış ve kapanış saatleri
- Özel kapalı gün tanımlama
- Gece yarısını aşan program desteği

### Akıllı Kontrol

- Sanal ortam ışığı sensörü
- Sanal hareket sensörü
- Ayarlanabilir ışık eşiği
- Kural tabanlı otomatik karar mekanizması
- Sanal tarih ve saat simülasyonu

### Enerji Analizi

- 24 saatlik tahmini enerji tüketimi
- Cihaz bazlı tüketim hesaplama
- Düzenlenebilir elektrik tarifesi
- Tahmini enerji maliyeti

### Olay Geçmişi

- Açma ve kapama kayıtları
- Durum değişikliklerinin takibi
- Son 300 olayın saklanması

## Proje Mimarisi

| Dosya | Açıklama |
| --- | --- |
| src/main.jsx | React kullanıcı arayüzü ve durum yönetimi |
| src/engine.js | Karar motoru, zamanlama ve enerji hesaplamaları |
| src/index.css | Kullanıcı arayüzü tasarımı ve CSS stilleri |
| engine.test.js | Karar motoru otomatik testleri |
| package.json | Proje bağımlılıkları ve çalıştırma komutları |
| index.html | Uygulamanın HTML giriş noktası |
| README.md | Proje dokümantasyonu |

## Veri Modeli ve Karar Motoru

Her cihaz; kimlik, ad, güç, çalışma modu, manuel komut, başlangıç ve bitiş saatleri, çalışma günleri, ışık eşiği, hareket koşulu ve arıza bilgisi içerir.

Arıza durumu tüm çalışma modlarından önceliklidir. Manuel mod takvimden bağımsız çalışır. Otomatik modlar takvim ve saat kurallarına uyar. Akıllı mod ayrıca ışık ve hareket koşullarını değerlendirir.

Kullanıcı ayarları ve olay kayıtları LocalStorage ile tarayıcıda saklanır.

### Karar Öncelikleri

1. Arıza kontrolü
2. Manuel çalışma modu kontrolü
3. Özel kapalı gün kontrolü
4. Haftalık çalışma programı kontrolü
5. Ortam ışığı kontrolü
6. Hareket sensörü kontrolü
7. Kontaktör durumunun belirlenmesi

Işık ve hareket sensörü koşulları yalnızca akıllı çalışma modunda değerlendirilir.

### Enerji Hesaplaması

Enerji tüketimi aşağıdaki formüle göre tahmin edilir:

**Enerji (kWh) = Güç (W) × Süre (saat) / 1000**

Tahmini enerji maliyeti ise enerji tüketiminin elektrik birim fiyatı ile çarpılmasıyla hesaplanır.

## Yapay Zeka Kullanımı

Projenin geliştirilmesinde ChatGPT ve OpenAI Codex yapay zeka asistanlarından yararlanılmıştır.

Yapay zeka aşağıdaki aşamalarda kullanılmıştır:

- Proje fikrinin oluşturulması
- Proje kapsamının belirlenmesi
- Uygulama ekranlarının planlanması
- Veri modelinin tasarlanması
- React bileşenlerinin geliştirilmesi
- CSS ve kullanıcı arayüzü tasarımı
- Karar algoritmasının geliştirilmesi
- Otomatik testlerin hazırlanması
- Hata ayıklama
- Kaynak kod incelemesi
- Proje dokümantasyonu
- GitHub ve Vercel yayınlama süreçleri

Projenin son doğrulama aşamasında Visual Studio Code içerisinde OpenAI Codex yapay zeka eklentisi kullanılarak kaynak kod incelemesi gerçekleştirilmiştir.

React mimarisi, LocalStorage veri yönetimi, zamanlama algoritmaları, akıllı kontrol mekanizması ve enerji hesaplamaları değerlendirilmiştir. Beş otomatik test yeniden çalıştırılmış ve tamamı başarılı olmuştur.

Olası iyileştirme alanları belirlenmiş, inceleme sırasında kaynak kodlarda değişiklik yapılmamıştır.

Uygulamanın akıllı kontrol mekanizması makine öğrenmesi değil, açıklanabilir kural tabanlı bir algoritmadır. Yapay zeka araçları uygulamanın geliştirilmesi, doğrulanması ve dokümantasyonu amacıyla kullanılmıştır.

## Proje Ekran Görüntüleri

### Genel Bakış

![Genel Bakış](dashboard.png)

### Zamanlama

![Zamanlama](zamanlama.png)

### Akıllı Kontrol

![Akıllı Kontrol](akilli-kontrol.png)

## Test ve Doğrulama

Karar motoru için hazırlanan beş otomatik test başarıyla tamamlanmıştır.

| Test | Sonuç |
| --- | --- |
| Gece yarısını aşan zamanlama | Başarılı |
| Arızanın manuel komuta üstünlüğü | Başarılı |
| Özel gün kontrolü | Başarılı |
| Akıllı ışık eşiği kontrolü | Başarılı |
| Enerji hesaplaması | Başarılı |

**Toplam test sonucu: 5/5 başarılı.**

Ek olarak:

- Yerel tarayıcıda 11 fonksiyonel kontrol tamamlanmıştır.
- Üretim derlemesi başarıyla gerçekleştirilmiştir.
- Visual Studio Code üzerinden Codex ile kaynak kod incelemesi yapılmıştır.
- GitHub kaynak kodu yayını tamamlanmıştır.
- Vercel üretim ortamına dağıtım başarıyla gerçekleştirilmiştir.

## Yayınlama

Kaynak kodları GitHub üzerinde herkese açık olarak yayınlanmıştır.

Uygulama Vercel üzerinden canlıya alınmıştır.

- GitHub: https://github.com/oguztuncer/LumiControl
- Canlı uygulama: https://lumi-control-blue.vercel.app

## Projenin Sınırları

- Fiziksel kontaktör veya gerçek sensör bağlantısı bulunmamaktadır.
- Tüm cihazlar ve ölçümler sanaldır.
- Uygulama eğitim amaçlı bir simülasyondur.
- Tarayıcı kapalıyken otomasyon çalışmaz.
- LocalStorage verileri ilgili tarayıcıya özeldir.
- Enerji değerleri gerçek ölçüm değil, tahmini hesaplamalardır.
- Her cihaz için bir günlük saat aralığı tanımlanabilir.

## Gelecekteki Geliştirmeler

Projenin ilerleyen sürümlerinde aşağıdaki geliştirmeler değerlendirilebilir:

- Gerçek kontaktör ve IoT cihazlarının entegrasyonu
- ESP32 veya benzeri mikrodenetleyicilerle haberleşme
- MQTT tabanlı uzaktan kontrol
- Sunucu tabanlı veri saklama
- Kullanıcı hesabı ve yetkilendirme sistemi
- Gelişmiş enerji tüketim analizi
- Makine öğrenmesi tabanlı enerji optimizasyonu
- React bileşenlerinin modüler hale getirilmesi
- LocalStorage veri doğrulama ve hata yönetiminin geliştirilmesi
- Tarih ve zaman yönetiminin iyileştirilmesi
- Işık sensörü için histerezis ve hareket sonrası bekleme süresi

Bu özellikler mevcut eğitim projesinin kapsamı dışında olup gelecekteki geliştirme hedefleridir.

## Geliştirici

Oğuzhan Tuncer

## Proje Bilgileri

- Eğitim alanı: Web Geliştirme; Yapay Zeka
- Proje adı: LumiControl
- Proje kategorisi: Akıllı Sistemler ve Otomasyon
- Sürüm: 1.0.0
- Yıl: 2026
- Durum: Geliştirme tamamlandı, canlı yayında.
