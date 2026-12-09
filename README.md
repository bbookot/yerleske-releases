# Yerleşke · APK sürümleri

Yerleşke, YTÜ öğrencileri için bir Android uygulamasıdır. OBS notlarını takip eder; ders programını ve yemek menüsünü gösterir.

Bu depoda yalnızca hazır APK dosyaları bulunur. Kaynak kod ayrı ve özel bir depodadır.

## Kurulum

1. [Releases](../../releases/latest) sayfasından en son `Yerleske-x.y.z.apk` dosyasını indir.
2. Dosyayı aç. Android bilinmeyen kaynaklardan kurulum izni isterse izin ver.
3. Önceki sürümün üstüne kur. Uygulamayı kaldırmana gerek yok; notların ve ayarların korunur.

0.2.6 ve sonrasında yeni sürüm çıkınca uygulama sorar; **İndir**e dokunursan dosya uygulamanın içinde iner ve doğrulanır. İlk seferde Android "Bilinmeyen uygulamaları yükle" izni ister; bu izin yalnızca Yerleşke'nin kendi güncellemeleri içindir. Kurulumdan önce Android her seferinde **Yükle** onayını sorar.

## Widget'lar

Ana ekrana boş bir yere uzun basıp **Widget'lar → Yerleşke** yolundan eklenir. Widget'lar yalnızca telefonda kayıtlı veriyi gösterir; kendi başlarına OBS kontrolü başlatmazlar, not kontrolünden sonra kendiliğinden yenilenirler.

### Notlar widget'ı (Lavanta Kart)

- Varsayılan boyutu 2×2'dir, 2×4'e kadar büyütülebilir.
- Notu en son açıklanan ders her zaman en üstte görünür.
- Her ders kartında sınav kutucukları bulunur (V1 · V2 · F).
  - Açıklanmamış not `—` olarak görünür.
  - Girilmeyen sınav `G` olarak görünür.
  - Değişen not `70 → 82` biçiminde gösterilir.
- Yeni gelen not, uygulamada Notlar sayfasını açana kadar parlayan bir işaretle belirtilir.
- Dokununca Notlar sayfası açılır.
- **Ayarlar → Not widget'ı ayarları** ekranında şunlar canlı önizlemeyle ayarlanır:
  - Renk teması, arka plan saydamlığı ve yazı boyutu
  - Yeni not işareti ve sınıf ortalaması
  - Açıklanmamış sınavları gizleme
  - Son kontrol saati ve ders adı kısaltması

### Yemek widget'ı

- Varsayılan boyutu 4×2'dir, yatayda ve dikeyde büyütülüp küçültülebilir.
- YTÜ SKS öğrenci yemek menüsünden öğle ve akşam yemeklerini gösterir.
  - Normal ya da vejetaryen menü seçilebilir.
  - Liste sığmazsa widget içinde kaydırılabilir.
- Hafta sonu ve resmî tatillerde bir sonraki hizmet gününü gösterir.
- Widget eklendiğinde menü 6 saatte bir kendiliğinden yenilenir.
- Dokununca uygulamada Yemek sayfası açılır.
- **Ayarlar → Yemek menüsü → Yemek widget'ı ayarları** ekranında şunlar ayarlanır:
  - Görünüm modu ve renk paleti
  - Yıldız stili ve belirginliği
  - Arka plan saydamlığı ve yazı boyutu
  - Menü türü
  - Saate göre tek öğün gösterme
  - Kalori bilgileri, servis saatleri ve son yenileme zamanı

## Kurulumdan sonra verilmesi gereken izinler

Not kontrolünün arka planda zamanında yapılması ve bildirimlerin gelmesi için bu ayarları bir kez yap:

1. **Bildirim izni:** Uygulama ilk açıldığında izin ister, **İzin ver** de. Kaçırdıysan: Ayarlar → Uygulamalar → Yerleşke → Bildirimler → açık.
2. **Pil:** Ayarlar → Uygulamalar → Yerleşke → Pil → **Kısıtlanmamış**. Samsung'da uygulamayı "Uyuyan uygulamalar" ve "Derin uykudaki uygulamalar" listelerine ekleme. Kısıtlı kalırsa Android arka plan kontrollerini saatlerce geciktirebilir.
3. **Alarmlar ve hatırlatıcılar:** Ayarlar → Uygulamalar → Yerleşke → **Alarmlar ve hatırlatıcılar** → açık. Kontrollerin seçtiğin aralıkta tam zamanında yapılmasını sağlar. Uygulamada Ayarlar → Arka plan zamanlaması bölümünden de açabilirsin.

Her sürümde `SHA256SUMS.txt` dosyası bulunur. İndirdiğin dosyanın değiştirilmediğini bu özetle kontrol edebilirsin.

## Geri bildirim

Hata bildirmek veya öneride bulunmak için [Issues → New issue](../../issues/new/choose) sayfasını kullan. Uygulamada **Ayarlar → Geri bildirim gönder** de seni buraya getirir. Gönderim için bir GitHub hesabı gerekir; geliştiricinin kişisel iletişim bilgileri paylaşılmaz.

Bu sayfalar herkese açıktır: **adını, öğrenci numaranı, OBS şifreni veya notlarını yazma.** Ders programı ya da not sayfası okunamıyorsa uygulamadaki **Hatayı paylaş** metnini yapıştırman yeterli; o metin kişisel bilgi içermez.

## Gizlilik

Uygulamayı ilk açtığında Kullanım Koşulları ve KVKK Aydınlatma Metni gösterilir; ikisine de sonradan Ayarlar → Yasal bölümünden ulaşabilirsin. Kısaca:

- OBS giriş bilgilerin yalnızca telefonunda şifreli olarak saklanır.
- Notların hiçbir sunucuya gönderilmez.
- Uygulama güncelleme kontrolü için bu deponun herkese açık sürüm listesini okur. **İndir**e dokunursan APK dosyası da yalnızca GitHub'dan indirilir ve kurulmadan önce özeti, imzası ve sürümü kontrol edilir. Bu sırada senden hiçbir bilgi gönderilmez.
- Yemek menüsü sks.yildiz.edu.tr adresinden alınır. Bu sırada kişisel bilgi gönderilmez.
- Girişteki doğrulama görseli telefonda Google ML Kit ile okunur, görsel hiçbir yere gönderilmez. ML Kit kütüphanesi kendi performans ve kullanım istatistiklerini Google'a gönderebilir; bu istatistikler geliştiriciye ulaşmaz.
- Uygulamada reklam veya analiz aracı yoktur. Bağlanılan her sunucuya, her internet isteğinde olduğu gibi IP adresin ulaşır.
