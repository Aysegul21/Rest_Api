# REST API Nedir? 
<img width="1210" height="848" alt="image" src="https://github.com/user-attachments/assets/15794b84-cc90-4b53-a360-23634581a3b5" />

REST API, yazılım dünyasında neredeyse her gün duyduğumuz kavramlardan biri. Ama “REST nedir, API nedir, neden bu kadar önemli?” gibi sorular kafanı kurcalıyorsa veya biraz biliyor ama temelini sağlamlaştırmak istiyorsan, doğru yerdesin.

---

## 1. REST ve API Nedir? Kısaca

**REST** (Representational State Transfer), 2000 yılında Roy Fielding’in ortaya attığı ve günümüzde web servislerinin omurgasını oluşturan bir mimari yaklaşımdır.  
**API** ise (Application Programming Interface), iki uygulamanın birbiriyle konuşmasını sağlayan arayüzdür.

Birlikte düşündüğümüzde:  
**REST API**, istemci (mesela mobil uygulama veya frontend) ile sunucu (backend) arasında veri alışverişini standart ve basit şekilde sağlayan bir “konuşma dili”dir.

---

## 2. REST API’yi Neden Kullanıyoruz?

- Dilde, platformda bağımsızdır.
- Web, mobil, IoT, mikroservis gibi her yerde çalışır.
- Hızlı, esnek ve kolay ölçeklenir.

<img width="1600" height="651" alt="image" src="https://github.com/user-attachments/assets/fee34ed3-5d6e-426b-a0b6-383e97ba5f90" />


---

## 3. Temel REST Özellikleri
<img width="1920" height="1080" alt="image" src="https://github.com/user-attachments/assets/95c836a8-980c-4400-ba2b-38681e0f252a" />

- **Stateless (Durumsuz):** Her istek bağımsızdır. Sunucu, önceki isteği hatırlamaz.
- **Client-Server (İstemci/Sunucu Ayrımı):** İstemci arayüzü, sunucu ise veriyle ilgilenir. Birbirinden bağımsız geliştirilirler.
- **Cacheable (Önbelleklenebilir):** Uygun veri, istemci veya ara sunucuda saklanabilir.
- **Uniform Interface (Tekdüze Arayüz):** Her kaynağa aynı şekilde ulaşılır. Sistemi basitleştirir.
- **Layered System (Katmanlı Sistem):** İstemci ile sunucu arasında aracı katmanlar olabilir (proxy, gateway).
- **Code on Demand:** (Çok nadir) Sunucu, istemciye çalıştırılabilir kod gönderebilir.

---

## 4. REST API’de Temel Kavramlar

### Kaynak (Resource)
- Her şey bir kaynaktır: kullanıcı, ürün, sipariş, dosya vs.
- Her kaynağın kendine ait bir adresi (URI) vardır.
    - Tüm kullanıcılar: `/users`
    - Belirli kullanıcı: `/users/5`

### Temsil (Representation)
- Kaynaklar genellikle **JSON** veya **XML** ile temsil edilir. Modern API’lerde %99 oranında JSON kullanılır.

---

## 5. HTTP Metotları (CRUD ile Bağlantısı)
<img width="789" height="375" alt="image" src="https://github.com/user-attachments/assets/4a5190c7-eac2-424c-9793-d9b9bb2b9347" />


| Metot   | Amaç                   | CRUD Karşılığı | Örnek           |
|---------|------------------------|---------------|-----------------|
| GET     | Veri getir             | Read          | GET /users/5    |
| POST    | Yeni veri ekle         | Create        | POST /users     |
| PUT     | Tümünü güncelle        | Update        | PUT /users/5    |
| PATCH   | Bir kısmını güncelle   | Update        | PATCH /users/5  |
| DELETE  | Sil                    | Delete        | DELETE /users/5 |

---

## 6. HTTP Durum Kodları

| Kod | Anlamı                   | Açıklama                                        |
|-----|--------------------------|-------------------------------------------------|
| 200 | OK                       | İşlem başarılı, veri döndü                      |
| 201 | Created                  | Yeni bir kaynak oluşturuldu                     |
| 204 | No Content               | İşlem başarılı, dönüş yok                       |
| 400 | Bad Request              | Hatalı/eksik istek                              |
| 401 | Unauthorized             | Kimlik doğrulama hatası                         |
| 403 | Forbidden                | Yetkin yok                                      |
| 404 | Not Found                | Kaynak yok                                      |
| 409 | Conflict                 | Çakışan işlem                                   |
| 500 | Internal Server Error    | Sunucu hatası                                   |

---

## 7. REST API Mimarisi ve Tasarım Prensipleri

- URI’lar mutlaka çoğul ve isim olmalı: `/users`, `/products`
- URI’da fiil kullanma: `/getUsers` değil `/users`
- Parametreleri sorgu ile aktar: `/users?age=30`
- Versiyonlamayı URI’da (`/v1/users`) veya header’da belirt
- Hataları standart (JSON) şekilde döndür
- Güvenlik, istek limiti gibi ekstra önlemler ekle

---

## 8. Veri Formatları
<img width="1920" height="1014" alt="image" src="https://github.com/user-attachments/assets/6c9fac7d-457e-40d6-a978-370f2858e3de" />

- **JSON:** En yaygın, kolay ve hızlı
- **XML:** Eski sistemler, SOAP entegrasyonları
- **YAML, CSV:** Nadir durumlar

---

## 9. REST API Kullanımına Dair Örnekler
<img width="681" height="424" alt="image" src="https://github.com/user-attachments/assets/6b8aa275-c0e2-4673-881e-5296c86df151" />

### Kullanıcı Kaynağı

- Tüm kullanıcıları getir:  
  `GET /users`
- Belirli kullanıcıyı getir:  
  `GET /users/5`
- Yeni kullanıcı ekle:  
  `POST /users`
- Kullanıcıyı güncelle:  
  `PUT /users/5`
- Sadece e-posta güncelle:  
  `PATCH /users/5`
- Kullanıcıyı sil:  
  `DELETE /users/5`

#### Örnek JSON Yanıtı
```json
{
  "id": 5,
  "name": "Ayşe Yılmaz",
  "email": "ayse@example.com"
}
```

#### Hatalı İstek Yanıtı
```json
{
  "error": "Email adresi gereklidir."
}
```

---

## 10. Güvenlik Temelleri
<img width="796" height="630" alt="image" src="https://github.com/user-attachments/assets/fcddc292-58eb-4b68-8036-25b3302a5ae0" />

- **Authentication (Kimlik Doğrulama):** JWT, OAuth 2.0, API Key
- **Authorization (Yetkilendirme):** Rol tabanlı erişim (RBAC)
- **Rate Limiting:** Kullanıcı başı istek sınırı
- **CORS:** Farklı domainlerden erişim kontrolü
- **HTTPS:** Her zaman şifreli bağlantı

---

## 11. RESTful ve REST Arasındaki Fark

<img width="612" height="290" alt="image" src="https://github.com/user-attachments/assets/3971c872-ca97-47b9-a174-5675f9e6f317" />

### REST (Representational State Transfer)
- **Bir mimari tarzdır:** REST, 2000 yılında Roy Fielding’in doktora tezinde tanımlanmış bir yazılım mimarisi stilidir. 
- **Teorik prensipler bütünüdür:** REST; istemci-sunucu (client-server), durumsuzluk (stateless), önbellekleme (cacheable), katmanlı sistem (layered system), birleştirilebilirlik (code on demand) ve tekdüze arayüz (uniform interface) gibi prensipler içerir.
- **Teknoloji bağımsızdır:** REST’in kendine özgü bir standart protokolü ya da formatı yoktur; HTTP, HTTPS, URI, JSON, XML gibi farklı teknolojilerle uygulanabilir.
- **Bir API veya uygulama değildir:** REST ile oluşturulan sistemler, bu prensiplere ne kadar uyarsa o kadar “RESTful” olur.

### RESTful
- **REST prensiplerine uygunluk:** RESTful, REST’in mimari prensiplerine uygun olarak geliştirilmiş servis veya API’leri tanımlar.
- **Uygulama odaklıdır:** Yani bir servisin, API’nin ya da web uygulamasının, REST kurallarına ve kısıtlamalarına uygun şekilde tasarlanıp uygulanmasına “RESTful” denir.
- **Prensiplere ne kadar uyarsa o kadar RESTful’dur:** Her RESTful API, REST’in tüm kurallarını eksiksiz yerine getirmek zorunda değildir; ancak uyum arttıkça sistem daha “RESTful” olur.
- **Pratik örnek:** HTTP metodlarını (GET, POST, PUT, DELETE) doğru şekilde kullanmak, kaynakları URI’lar üzerinden erişilebilir yapmak, istemci-sunucu ayrımı gibi özelliklere sahip olması beklenir.

---

### Gerçek Hayattan Örnek

#### REST (Prensipler)
- Bir kitap kütüphanesi API’sı tasarlamak istiyorsun. REST’in temel prensipleri sana şunu söyler:
  - Her kaynak (ör. kitaplar) benzersiz bir URI’ya sahip olmalı.
  - Veri üzerinde işlem yapmak için HTTP metodlarını kullanmalısın (GET, POST, PUT, DELETE).
  - Sunucu ile istemci birbirinden bağımsız çalışmalı.

#### RESTful (Uygulama)

Bir RESTful API örneği:  
**GET /api/books** → Tüm kitapları listeler  
**GET /api/books/123** → 123 numaralı kitabın detayını getirir  
**POST /api/books** → Yeni bir kitap ekler  
**PUT /api/books/123** → 123 numaralı kitabı günceller  
**DELETE /api/books/123** → 123 numaralı kitabı siler

Burada;
- Kaynaklar (books) URI ile temsil ediliyor.
- Her işlem için doğru HTTP metodları kullanılıyor.
- Yanıtlarda genellikle JSON formatı tercih ediliyor.
- İstemci ile sunucu arasında durum tutulmuyor (stateless).

---

### Özetle
- **REST:** Bir mimari yaklaşım, kurallar dizisi, genel çerçeve
- **RESTful:** Bu yaklaşımı ve kuralları uygulayan API veya servisler 
---

## 12. REST ve SOAP Karşılaştırması

### SOAP Nedir?

SOAP (Simple Object Access Protocol), web servisleri arasında veri alışverişini sağlamak amacıyla geliştirilmiş, XML tabanlı bir protokoldür. 1998 yılında Microsoft tarafından geliştirilmiş ve daha sonra W3C standardı olmuştur. SOAP, özellikle kurumsal uygulamalarda, güvenlik, standartlaşma ve platformlar arası iletişim gibi güçlü ihtiyaçların olduğu senaryolarda tercih edilir. Temel özellikleri şunlardır:

- **XML Tabanlıdır:** Tüm mesajlar XML formatında iletilir.
- **Protokol Bağımsızdır:** HTTP, SMTP, TCP gibi farklı protokollerde çalışabilir.
- **Katı Standartlara Sahiptir:** WS-Security, WS-ReliableMessaging gibi ek standartlarla güvenli ve güvenilir iletişim sağlar.
- **Ağır ve Karmaşıktır:** Mesaj yapısı ve işleyişi REST’e göre daha karmaşıktır.
- **Platform ve Dil Bağımsızdır:** Farklı platformlar ve programlama dilleri arasında iletişimi kolaylaştırır.

---

### REST ve SOAP Karşılaştırma Tablosu

| Özellik      | REST                        | SOAP                         |
|--------------|-----------------------------|------------------------------|
| Protokol     | HTTP (çoğunlukla)           | HTTP, SMTP, TCP, vb.         |
| Veri formatı | JSON, XML, vb.              | Sadece XML                   |
| Basitlik     | Basit, hafif                | Karmaşık, ağır               |
| Performans   | Hızlı, az veri              | Yavaş, çok veri              |
| Standart     | Az standart                 | Çok standart                 |
| Önbellek     | Var                         | Yok                          |


### Sonuç olarak,

- **REST**: Hız, basitlik ve hafiflik gerektiren, modern web ve mobil uygulamalar için uygundur.
- **SOAP**: Güvenlik, standart ve protokol desteği gerektiren kurumsal uygulamalarda tercih edilir.

---

## 13. REST API Test Araçları
<img width="1200" height="627" alt="image" src="https://github.com/user-attachments/assets/fe2fef86-30d4-4e64-8498-ef56ec77c6d8" />

- **Postman:** En popüler API test aracı
- **Insomnia:** Alternatif test aracı
- **curl:** Komut satırında test
- **Swagger / OpenAPI:** Dokümantasyon ve test

---

## 14. REST API Versiyonlama

REST API'lerde versiyonlama, istemciler ve sunucu arasındaki uyumluluğu korumak ve uygulamayı geriye dönük uyumlu şekilde geliştirmek için önemlidir. Versiyonlama sayesinde, mevcut API kullanıcılarını etkilemeden büyük değişiklikler yapılabilir. REST API'de genellikle üç farklı şekilde versiyonlama yapılır:

### 1. URI (Uniform Resource Identifier) ile Versiyonlama

API versiyonu, doğrudan URL'nin bir parçası olarak belirtilir.  
Bu yöntem en çok tercih edilen ve en açık yöntemlerden biridir.

**Örnek:**
```
/api/v1/users
```
Burada:
- `v1` ifadesi API'nin 1. versiyonunu temsil eder.
- İleride yeni versiyonlar çıktığında `/api/v2/users` gibi yeni yollar eklenebilir.
- Dezavantajı, URL yapısının değişmesi ve kullanıcıların endpoint'leri güncellemesi gerekmesidir.

### 2. Header ile Versiyonlama

API versiyonu, HTTP istek başlığında (`header`) belirtilir.  
Bu yöntem, özellikle istemcinin aynı URL üzerinden farklı versiyonları çağırmasını sağlar.

**Örnek:**
```
Accept: application/vnd.company.v1+json
```
Burada:
- `Accept` header'ı ile API'nın 1. versiyonundan JSON formatında veri alınmak istendiği belirtilmiştir.
- Yeni versiyonlar için `application/vnd.company.v2+json` gibi çağrılar yapılabilir.
- Dezavantajı, tarayıcıda doğrudan test etmek biraz daha zordur ve header bilgisinin ayarlanması gerekir.

### 3. Query String ile Versiyonlama

Versiyon bilgisi, istek yapılan URL'in query string kısmında parametre olarak gönderilir.  
Bu yöntem sayesinde API'nın versiyonu parametreyle kolayca değiştirilebilir.

**Örnek:**
```
/api/users?version=1
```
Burada:
- `version=1` parametresi ile API'nın 1. versiyonu istenmiştir.
- Yeni versiyonlar için `/api/users?version=2` gibi sorgular yapılabilir.
- Dezavantajı, query string karmaşıklığını artırabilir ve standartlara göre daha az tercih edilir.

---

**Sonuç olarak:**
- Versiyonlama yöntemi seçilirken projenin gereksinimleri, istemci ihtiyaçları ve API'nın yaygın kullanım şekli göz önünde bulundurulmalıdır. Büyük projelerde genellikle URI ile versiyonlama önerilir; çünkü en basit ve yönetimi kolay yöntemdir. Ancak, daha ileri düzey özelleştirme isteniyorsa header veya query string ile versiyonlama da kullanılabilir.
---

## 15. REST API Pratik İpuçları

- Anlaşılır ve tutarlı URI’lar kullan
- Gereksiz veri gönderme
- Doğru HTTP metot ve durum kodu seç
- API dokümantasyonu hazırla (Swagger/OpenAPI)
- Gelişmiş hata mesajları döndür
- Güvenlik önlemlerini mutlaka uygula

---
## 16. Mikroservislerde REST API
<img width="539" height="370" alt="image" src="https://github.com/user-attachments/assets/1f3c2426-e9d3-483f-8916-7c5d566532ec" />

Mikroservis mimarisinde, her bir servis kendi işlevselliğine sahip bağımsız birimler olarak tasarlanır ve her mikroservisin kendi REST API’si bulunur. Servisler arası iletişim genellikle HTTP protokolü üzerinden gerçekleştirilir.

### Temel Özellikler

- **Bağımsızlık:** Her mikroservisin kendi veri tabanı, iş mantığı ve REST API’si vardır. Bir serviste yapılan değişiklik, diğer servisleri doğrudan etkilemez.
- **HTTP ile İletişim:** Servisler, genellikle HTTP/HTTPS üzerinden RESTful API çağrıları yaparak birbirleriyle veri alışverişi yapar.
- **Tek Sorumluluk:** Her mikroservis belirli bir iş alanına odaklanır ve sadece o işle ilgili API endpoint’lerine sahip olur.
- **Ölçeklenebilirlik:** İhtiyaç duyulan servisler bağımsız olarak ölçeklendirilebilir. Örneğin, kullanıcı yönetimi çok yoğun kullanılıyorsa sadece o mikroservis daha fazla örnekte (instance) çalıştırılabilir.

### Avantajları

- **Esneklik:** Her servis farklı programlama dili veya teknoloji ile geliştirilebilir. 
- **Bakım Kolaylığı:** Küçük, bağımsız servisler olması sayesinde, hatalar daha hızlı bulunup düzeltilebilir.
- **DevOps Uyumlu:** Her servis bağımsız dağıtılabilir, CI/CD süreçleri daha kolay yönetilir.

### Örnek Mimari

- `Kullanıcı Servisi`: `/api/v1/users`
- `Sipariş Servisi`: `/api/v1/orders`
- `Ürün Servisi`: `/api/v1/products`

Bu servisler birbirleriyle HTTP üzerinden iletişim kurar:
```
Kullanıcı Servisi  <--HTTP-->  Sipariş Servisi  <--HTTP-->  Ürün Servisi
```

### Sonuç

- Mikroservislerde REST API kullanmak, servislerin birbirinden bağımsız ve ölçeklenebilir olmasını sağlar. Bu yaklaşım, büyük ve karmaşık sistemlerin daha yönetilebilir, esnek ve sürdürülebilir olmasına yardımcı olur.
---

## 17. Faydalı Kaynaklar

- [MDN Web Docs - REST](https://developer.mozilla.org/en-US/docs/Glossary/REST)
- [REST API Tutorial](https://restapitutorial.com/)
- [Amazon RESTful API Nedir](https://aws.amazon.com/tr/what-is/restful-api/)
- [Microsoft REST API Guidelines](https://github.com/microsoft/api-guidelines)
- [Postman - What is a REST API?](https://www.postman.com/learn/api/rest/)
- [Wikipedia - Representational State Transfer](https://en.wikipedia.org/wiki/Representational_state_transfer)

---

## Sonuç

REST API, günümüz yazılımında açık, anlaşılır ve esnek servisler geliştirmek için vazgeçilmezdir. Temel mantığı anlamak, hem yeni başlayan hem de deneyimli geliştiriciler için büyük fark yaratır.  

---
