# Ürün Dokümanı — Tüketici Hakları ve Başvuru Asistanı

> Sürüm: v0 · Tarih: 2026-12-02 · Durum: Taslak

## 1. Amacımız (tek cümle)
Sorununu anlat, belgelerini ekle, eksiklerini tamamla, doğru başvuruya hazırlan.

Uygulama e-Devlet'in alternatifi değildir; başvurudan önce hazırlık yardımcısıdır.

## 2. Problem
Arızalı bir ürün alan tüketici çoğu zaman:
- Hangi hakkı olduğunu (onarım, değişim, iade, indirim) bilmiyor.
- Hangi belgelerin gerektiğini bilmiyor; fatura, garanti belgesi, servis fişi dağınık duruyor.
- Nereye başvuracağını bilmiyor (satıcı, Tüketici Hakem Heyeti, tüketici mahkemesi).
- Olayların tarihlerini unutuyor; başvuru metnini nasıl yazacağını bilmiyor.

Sonuç: eksik belgeyle başvuruyor, yanlış kanala gidiyor ya da hiç başvurmuyor.

## 3. Hedef kullanıcı
- **Birincil:** Teknik bilgisi sınırlı, ilk kez tüketici sorunu yaşayan yetişkin.
  Örnek: Elif, 34, öğretmen. 4 ay önce aldığı telefon üçüncü kez servise gitti.
- **İkincil:** Ailesinin başvurusuna yardım eden genç.
  Örnek: Can, 23, üniversite öğrencisi. Babasının bulaşık makinesi sorununu çözmeye çalışıyor.

## 4. Kullanıcı akışı (MVP)
1. Kullanıcı kayıt olur, yeni bir dosya (case) açar.
2. Sorununu yazıyla anlatır; uygulama kategori ve talep türünü önerir.
3. Belgelerini (fatura, garanti, servis fişi) fotoğraflayıp ekler.
4. Uygulama eksik belgeleri listeler ve olayların kronolojisini çıkarır.
5. Dosya HAZIR olduğunda uygun başvuru kanalı ve resmî sayfa linki gösterilir.
6. Kullanıcı başvuru dosyasını PDF olarak indirir ve başvuruyu kendisi yapar.

## 5. MVP kapsamı (ilk yayın)
- Tek kategori ailesi: **ayıplı mal** (örn. arızalı telefon, beyaz eşya).
- Kayıt / giriş, dosya oluşturma, belge yükleme.
- Eksik evrak kontrolü (gerekli belgeler - yüklenen belgeler).
- Kronoloji (olay, tarih, kaynak belge).
- Kural motoru: kurallar veri olarak tutulur (kural + resmî kaynak + geçerlilik tarihi) ve kodla çalışır.
- Uygun kanalı gösterme; parasal sınırlar resmî kaynaktan alınır ve her yıl güncellenir.
- Başvuru dosyasını PDF olarak üretme.

## 6. MVP dışı (şimdilik yapmıyoruz)
- Abonelik, e-ticaret iadesi, telekom, havayolu kategorileri (kuralları hazır olunca eklenecek).
- Kullanıcı adına başvuru yapmak.
- Avukat eşleştirme, ödeme alma.
- Web arayüzü (önce Android).

## 7. Sınırlar (asla yapmayacağımız şeyler)
- Hukuki tavsiye vermeyiz. Her açıklamanın altında "Hukuki tavsiye değildir" uyarısı ve kaynak linki bulunur.
- Kesin sonuç vaat etmeyiz ("kesin kazanırsınız" gibi ifadeler yasak).
- Karar ağacını yapay zekâya bırakmayız. LLM sadece kullanıcı metnini yapılandırır ve açıklamayı sadeleştirir.
- e-Devlet şifresi istemeyiz; kullanıcıyı sadece ilgili resmî sayfaya yönlendiririz.

## 8. Kişisel veri (KVKK)
- Belgeler şifreli saklanır.
- Kullanıcı hesabını ve tüm verisini silebilir.
- Aydınlatma metni ve açık rıza ekranı vardır.
- OCR mümkün olduğunca cihazda yapılır.
- LLM'e gönderilen metinde TC kimlik no, telefon gibi alanlar maskelenir.

## 9. Temel veri modeli (ilk taslak)
- User: kullanıcı
- Case: dosya (kategori, talep türü, durum, tutar, satıcı)
- Document: belge (tür, dosya yolu, OCR'dan çıkan alanlar)
- TimelineEvent: kronoloji olayı (tarih, olay, kaynak belge)
- Requirement: bu kategori için gerekli / önerilen belge
- Rule, RuleSource: kural + resmî kaynak linki + geçerlilik tarihi
- Reminder: hatırlatma

Dosya durumları: TASLAK -> BELGE_TOPLANIYOR -> HAZIR -> BASVURULDU -> SONUCLANDI
(Geçersiz geçişler reddedilir; örneğin TASLAK'tan doğrudan BASVURULDU'ya geçilemez.)

## 10. Başarı ölçütleri
- Kullanıcı bir dosyayı [ ] dakikadan kısa sürede HAZIR durumuna getirebiliyor.
- HAZIR dosyalarda eksik zorunlu belge oranı %0.
- Kapalı testte en az [ ] gerçek kullanıcı.

## 11. Kontrol edilecek resmî kaynaklar (ezberden yazılmaz)
- 6502 sayılı Tüketicinin Korunması Hakkında Kanun: https://www.mevzuat.gov.tr
- Ticaret Bakanlığı (hakem heyeti parasal sınırları, her yıl güncellenir): https://ticaret.gov.tr
- e-Devlet başvuru sayfaları: https://www.turkiye.gov.tr

Koda girecek her kural kaynağı ve kontrol tarihiyle birlikte saklanır.

## 12. Açık sorular (kullanıcı görüşmeleriyle cevaplanacak)
- [ ] İnsanlar tüketici sorununu en son nasıl çözdü? En zor kısım neydi?
- [ ] Belgelerini nerede saklıyorlar?
- [ ] Bu uygulama için para öderler miydi?