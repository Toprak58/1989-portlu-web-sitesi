# Simple Web Server (Java - Port 1989)

**Hazırlayan:** Toprak Kaya  
**Öğrenci No:** 1240505074  
**Ders:** Java Programlama - Socket Uygulaması  

---

## 🎯 Proje Amacı
Bu proje, Java dilinde 3. parti kütüphane kullanılmadan basit bir web sunucusu oluşturmayı amaçlamaktadır.  
Sunucu, `1989` portu üzerinden gelen HTTP bağlantılarını dinleyip, istemciye (tarayıcıya) HTML biçiminde bir yanıt döndürür.

---

## ⚙️ Teknik Özellikler

- Java `ServerSocket` ve `Socket` sınıfları kullanılmıştır.
- Sunucu **1989 portunda** çalışır.
- Tarayıcıdan `http://localhost:1989` adresine gidilerek erişilir.
- HTML sayfasında:
  - `<h1>` etiketiyle ad soyad,
  - `<h2>` etiketiyle öğrenci numarası,
  - ve biçimlendirilmiş bir biyografi yer alır.

---

## 🧱 Çalışma Mantığı

1. Sunucu `ServerSocket` ile 1989 portunu dinlemeye başlar.
2. Tarayıcı bağlantı kurduğunda `Socket` üzerinden istek alınır.
3. `ConnectionHandler` sınıfı, her isteği ayrı bir **iş parçacığında (thread)** işler.
4. `buildHtmlResponse()` metodu HTML yanıtını oluşturur.
5. Tarayıcıya HTTP cevabı olarak HTML içerik gönderilir.

---




