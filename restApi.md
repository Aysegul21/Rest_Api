# Rest API Nedir?

REST (Representational State Transfer), web servislerinin daha kolay, hızlı ve ölçeklenebilir şekilde oluşturulmasını sağlayan bir mimari tarzdır. REST API ise bu mimarinin uygulandığı, istemci ve sunucu arasında HTTP protokolü üzerinden veri alışverişi yapılmasını sağlayan bir arayüzdür.

## Temel Özellikler

- **Stateless**: Her istek birbirinden bağımsızdır. Sunucu, istemcinin önceki istekleriyle ilgili bir bilgi tutmaz.
- **Kaynak Tabanlı**: Her veri (kullanıcı, ürün, sipariş vb.) bir kaynaktır ve her kaynağın kendine ait bir URL’si vardır.
- **HTTP Metotları**: 
  - `GET`: Veri (kaynak) çekmek için kullanılır.
  - `POST`: Yeni veri eklemek için kullanılır.
  - `PUT`: Var olan veriyi güncellemek için kullanılır.
  - `DELETE`: Var olan veriyi silmek için kullanılır.

## REST API'nin Avantajları

- Platformdan bağımsızdır.
- Kolay ölçeklenebilir.
- Kolay anlaşılır ve kullanılır.
- HTTP protokolünün avantajlarından faydalanır.

## Örnek Kullanım

Bir kullanıcı kaynağı için örnek istekler:

- Tüm kullanıcıları listele:  
  `GET /users`
- Belirli bir kullanıcıyı getir:  
  `GET /users/5`
- Yeni kullanıcı ekle:  
  `POST /users`
- Kullanıcıyı güncelle:  
  `PUT /users/5`
- Kullanıcıyı sil:  
  `DELETE /users/5`

---

Bu dosya, REST API kavramının temelini ve kullanım örneklerini özetlemektedir.