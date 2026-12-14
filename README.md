# LumiControl — Akıllı Aydınlatma Yönetimi

Web Geliştirme; Yapay Zeka eğitim projesi kapsamında geliştirilen, fiziksel kontaktör gerektirmeyen Türkçe akıllı aydınlatma otomasyonu simülasyonu.

## Canlı Uygulama

[LumiControl - Canlı Demo](https://lumi-control-blue.vercel.app)

## Projenin Amacı

Aydınlatma sistemlerinin web tabanlı bir kontrol paneli üzerinden yönetilmesini, zamanlanmasını ve sensör koşullarına göre otomatik olarak kontrol edilmesini simüle etmek.

## Kullanılan Teknolojiler

- HTML5
- CSS3
- JavaScript
- React
- Vite
- LocalStorage
- Node.js Test Runner
- GitHub
- Vercel
- ChatGPT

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

## Veri Modeli ve Karar Motoru

Her cihaz; kimlik, ad, güç, çalışma modu, manuel komut, başlangıç ve bitiş saatleri, çalışma günleri, ışık eşiği, hareket koşulu ve arıza bilgisi içerir.

Arıza durumu tüm çalışma modlarından önceliklidir. Manuel mod takvimden bağımsız çalışır. Otomatik modlar takvim ve saat kurallarına uyar. Akıllı mod ayrıca ışık ve hareket koşullarını değerlendirir.

Kullanıcı ayarları ve olay kayıtları LocalStorage ile tarayıcıda saklanır.

Enerji tüketimi aşağıdaki formüle göre tahmin edilir:

kWh = Güç (W) × Süre (saat) / 1000

## Yapay Zeka Kullanımı

Projenin geliştirilmesinde ChatGPT yapay zeka asistanı kullanılmıştır.

Yapay zekadan aşağıdaki aşamalarda yararlanılmıştır:

- Proje fikrinin oluşturulması
- Proje kapsamının belirlenmesi
- Uygulama ekranlarının planlanması
- Veri modelinin tasarlanması
- React bileşenlerinin geliştirilmesi
- CSS ve kullanıcı arayüzü tasarımı
- Karar algoritmasının geliştirilmesi
- Otomatik testlerin hazırlanması
- Hata ayıklama
- Proje dokümantasyonu
- GitHub ve Vercel yayınlama süreçleri

Uygulamanın akıllı kontrol mekanizması makine öğrenmesi değil, açıklanabilir kural tabanlı bir algoritmadır.

## Proje Ekran Görüntüleri

### Genel Bakış

![Genel Bakış](dashboard.png)

### Zamanlama

![Zamanlama](zamanlama.png)

### Akıllı Kontrol

![Akıllı Kontrol](akilli-kontrol.png)


## Test ve Doğrulama

- Karar motoru için beş otomatik test geliştirme ortamında başarıyla çalıştırılmıştır.
- Yerel tarayıcıda 11 fonksiyonel kontrol tamamlanmıştır.
- Üretim derlemesi başarıyla gerçekleştirilmiştir.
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

## Geliştirici

Oğuzhan Tuncer

## Proje Bilgileri

- Eğitim alanı: Web Geliştirme; Yapay Zeka
- Proje adı: LumiControl
- Sürüm: 1.0.0
- Yıl: 2026
