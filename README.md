# Tüketici Hakları ve Başvuru Asistanı

> Sorununu anlat, belgelerini ekle, eksiklerini tamamla, doğru başvuruya hazırlan.

Arızalı ürün gibi tüketici sorunlarında kullanıcının belgelerini toplayan, eksik evrakı gösteren,
olayların kronolojisini çıkaran ve başvuruya hazır bir dosya üreten Android uygulaması + Spring Boot backend.
Uygulama e-Devlet'in alternatifi değil; başvurudan önce hazırlık yardımcısıdır.

## Durum

🚧 Geliştirme aşamasında (Hafta 1). Ayrıntılı kapsam: [docs/URUN_DOKUMANI.md](docs/URUN_DOKUMANI.md)

## Mimari (planlanan)

| Parça | Teknoloji | Görevi |
| --- | --- | --- |
| `case-api` | Java 21, Spring Boot, Spring Security + JWT, JPA, PostgreSQL, Flyway | Kullanıcılar, dosyalar, belgeler, eksik evrak kontrolü, kural motoru |
| `document-service` | Spring Boot, RabbitMQ, MinIO | PDF başvuru dosyası üretme, belge saklama |
| `android-app` | Kotlin, Jetpack Compose, ML Kit OCR | Problem anlatımı, belge tarama, bildirimler |
| Altyapı | Docker, GitHub Actions | Paketleme, test, yayın |

## Yol haritası

- [x] Hafta 1: Ürün dokümanı, repo, Java 21 + Maven iskeleti
- [ ] Hafta 1: Domain sınıfları ve eksik evrak kontrolü (düz Java + JUnit)
- [ ] Hafta 2: Spring Boot ve veritabanı
- [ ] Faz 1 sonu: Kayıt/giriş, dosya ve belge yönetimi, testli ve Swagger dokümanlı API

## Çalıştırma

Gereksinim: Java 21

`case-api` modülünü IntelliJ IDEA ile açıp `Main` sınıfını çalıştırın.

## Uyarı

Bu uygulama hukuki tavsiye vermez. Gösterilen bilgiler resmî kaynaklara dayanır ve kaynak linkiyle birlikte sunulur.