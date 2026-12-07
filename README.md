# Yerleşke · APK sürümleri

Yerleşke, YTÜ öğrencileri için bir Android uygulamasıdır. OBS notlarını takip eder; ders programını ve yemek menüsünü gösterir.

Bu depoda yalnızca hazır APK dosyaları bulunur. Kaynak kod ayrı ve özel bir depodadır.

## Kurulum

1. [Releases](../../releases/latest) sayfasından en son `Yerleske-x.y.z.apk` dosyasını indir.
2. Dosyayı aç. Android bilinmeyen kaynaklardan kurulum izni isterse izin ver.
3. Önceki sürümün üstüne kur. Uygulamayı kaldırmana gerek yok; notların ve ayarların korunur.

## Kurulumdan sonra verilmesi gereken izinler

Not kontrolünün arka planda zamanında yapılması ve bildirimlerin gelmesi için bu ayarları bir kez yap:

1. **Bildirim izni:** Uygulama ilk açıldığında izin ister, **İzin ver** de. Kaçırdıysan: Ayarlar → Uygulamalar → Yerleşke → Bildirimler → açık.
2. **Pil:** Ayarlar → Uygulamalar → Yerleşke → Pil → **Kısıtlanmamış**. Samsung'da uygulamayı "Uyuyan uygulamalar" ve "Derin uykudaki uygulamalar" listelerine ekleme. Kısıtlı kalırsa Android arka plan kontrollerini saatlerce geciktirebilir.
3. **Alarmlar ve hatırlatıcılar:** Ayarlar → Uygulamalar → Yerleşke → **Alarmlar ve hatırlatıcılar** → açık. Kontrollerin seçtiğin aralıkta tam zamanında yapılmasını sağlar. Uygulamada Ayarlar → Arka plan zamanlaması bölümünden de açabilirsin.

Her sürümde `SHA256SUMS.txt` dosyası bulunur. İndirdiğin dosyanın değiştirilmediğini bu özetle kontrol edebilirsin.

## Gizlilik

- OBS giriş bilgilerin yalnızca telefonunda şifreli olarak saklanır.
- Notların hiçbir sunucuya gönderilmez.
- Uygulama güncelleme kontrolü için bu deponun herkese açık sürüm listesini okur. Bu sırada senden hiçbir bilgi gönderilmez.
