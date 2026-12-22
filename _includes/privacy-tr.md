# Gizlilik Politikası

Bu politika, **Ring** (Yuseung Jang tarafından temsil edilen şahıs işletmesi, "biz") tarafından işletilen **It Is Done** ("Uygulama") uygulamasının verilerini nasıl işlediğini açıklar.

Yürürlük tarihi: **2026-12-23** (önceki sürüm: 2026-12-19)

## 1. Özet

- Uygulamada **kayıt ve giriş yoktur.** E-posta adresini, telefon numaranı, konumunu, kişilerini veya fotoğraflarını toplamayız. Uygulamaya girdiğin ad cihazından hiç çıkmaz. Tek istisna: bir cevapta ‘(benim adım)’ gibi bir ad yeri yazarsan uygulama adını oraya koyar ve o sahne metni aşağıdaki 1. maddede anlatıldığı gibi gönderilir.
- Olumlaman, adın, sahnen, sahnenin sesi ve günlük kayıtların **iPhone’unda saklanır.** Sunucuda kopyasını tutmayız. (iCloud Yedekleme açıksa bu veriler Apple yedeğinde yer alır.)
- Veriler cihazından yalnızca iki durumda ve yalnızca sen seçersen çıkar:
  1. **Sahneni yazdırmak ve sesli dinlemek.** Yalnızca **Evet, oku**’ya dokunursan: tanıtım sırasında verdiğin cevaplar (adın asla) aktarma sunucumuz üzerinden Anthropic’in Claude API’sine gider; sonraki soruları, sahneni ve her gün söylediğin tek cümlelik olumlamayı o yazar. Cevaplarında başka birinin adını yazarsan o ad da gönderilir; ad yerine “annem” ya da “bir arkadaşım” yazman da aynı işi görür. Ardından sahne metni sesi oluşturmak için Neosapience’ın ses hizmeti Typecast’e gider. Aşağıda "sahne metni" sahne ve olumlama anlamına gelir. **Gönderme, cümlemi kendim yazacağım**’a dokunursan cihazından hiçbir şey çıkmaz: bir cümleyi kendin yazar, istersen kendi sesinle kaydedersin. Uygulamada kendi sesinle yaptığın kayıtlar (o anda ya da sonra) iPhone’unda kalır ve hiçbir yere yüklenmez. Uygulama mikrofon iznini yalnızca ilk kez kayıt başlattığında ister ve kaydı Ayarlar’dan silebilirsin. Uygulamada bulunan sesli yönlendirme yalnızca cihazında çalınır.
  2. **Dışa aktardığın yedekler.** **Ayarlar > Kayıtları dışa aktar ve geri yükle** bölümünde dışa aktarma; sahneni, kayıtlarını ve seslerini içeren tek bir dosya oluşturur ve paylaşma menüsü onu senin seçtiğin yere gönderir (Dosyalar, AirDrop, Mail vb.). O dosya bize hiçbir zaman ulaşmaz.
- Reklam SDK’sı ve App Tracking Transparency kullanmayız; seni başka şirketlerin uygulamalarında veya web sitelerinde izlemeyiz.
- **Anonim kullanım verisi ve hata raporları** **yalnızca Uygulamada İzin ver’e dokunursan gönderilir.** Reddedersen tüm özellikler ve satın alımlar aynı şekilde çalışır.
- Anonim kullanım verisi, yazdıklarını veya tanıtım sırasındaki cevaplarının içeriğini asla içermez. Birkaç olay yalnızca evet/hayır değeri (örneğin gri örnek bir kelimenin cevabına girip girmediği) veya bir uzunluk aralığı (örneğin yeniden yazılan bir sahnenin uzunluğu) içerir.

## 2. Hangi verileri neden işliyoruz

| Kategori | Veriler | Amaç | Ne zaman |
|---|---|---|---|
| Anonim kullanım verisi | Rastgele anonim kimlik; sabit bir olay kümesi (tanıtımdaki ilerleme, satın alma ekranının görüntülenmesi gibi) ve değerleri (adım numarası, evet/hayır değerleri, uzunluk aralıkları, satın alınan ürün, fiyat ve para birimi gibi); uygulama sürümü; cihaz türü ve işletim sistemi sürümü; dil; IP adresinden tahmin edilen ülke/şehir | İnsanların nerede takıldığını görmek ve Uygulamayı geliştirmek | **Yalnızca iznin varsa** |
| Hata raporları | Hatanın adı ve mesajı (mesaj uzunsa veya girdiğin bir şeyi içerebilecekse yalnızca adı), koddaki yeri, uygulama ve işletim sistemi sürümü | Çökmeleri ve hataları bulup düzeltmek | **Yalnızca iznin varsa** |
| Satın alma durumu | Anonim alıcı kimliği; satın alma ve abonelik geçmişi (ürün, dönem, deneme, yenileme/iptal durumu); mağaza ülkesi | Satın aldığın şeyin kilidini açmak ve satın alımları geri yüklemek | Satın aldığında veya geri yüklediğinde (izin anahtarından bağımsız) |
| Destek e-postası | E-posta adresin ve mesajın, ayrıca e-postanın sonuna eklenen uygulama sürümü ve derlemesi, iOS sürümü, cihaz modeli ve dil | Mesajını yanıtlamak | Ayarlar > Bize ulaş üzerinden bize yazdığında |
| Sahne yazımı | Tanıtım sırasındaki cevapların (ne istediğin, gerçekleşince ilk yapmak istediğin şey, seçtiğin duygu sözcükleri, gerçekleştiğinde ağzından çıkan ilk söz, sonraki sorulara verdiğin cevaplar ve bu habere en çok sevinecek kişi (ona nasıl sesleniyorsan, ör. “Annem”) ile ondan duyduğun sözler; adın asla), dil, günlük sınır için rastgele bir cihaz kimliği, IP adresin | Sonraki soruları, sahneni ve tek cümlelik günlük olumlamanı yazmak | **Yalnızca Uygulamada izin verirsen**, tanıtım sırasında cevap verirken ve sahnen oluşturulurken |
| Sahne sesi | Sahne metni, dili, günlük sınır için rastgele bir cihaz kimliği, IP adresin | Sahneni cihazında saklanan bir ses dosyasına dönüştürmek | **Yalnızca Uygulamada izin verirsen**, sahnen ilk oluşturulduğunda veya değiştiğinde |

- Ödeme bilgileri (kart numaraları gibi) Apple tarafından işlenir. Biz bunları hiçbir zaman almayız.
- Yedek cihazında oluşturulur ve yalnızca senin gönderdiğin yere gider, bu yüzden onu biz işlemeyiz. Kendi sözlerini ve seslerini içerir; kişisel bir belge gibi sakla.
- Bu verilerle seni kişisel olarak tanımlamaya çalışmayız.

## 3. Hizmet sağlayıcılar ve yurt dışına aktarım

Aşağıdaki hizmet sağlayıcılarla çalışıyoruz. Her biri verilerini kendi gizlilik politikasına ve sözleşmeye dayalı yükümlülüklere (veri işleme sözleşmesi gibi) göre korur.

| Alıcı | Amaç | Veriler | Yer · zaman · yöntem | Saklama süresi |
|---|---|---|---|---|
| PostHog, Inc. | Anonim kullanım verisini ve hataları saklamak ve analiz etmek | Kullanım verisi ve hata raporları (Bölüm 2) | Amerika Birleşik Devletleri · Uygulamayı kullanırken · internet üzerinden şifreli | Bölüm 4 |
| RevenueCat, Inc. | Satın alma durumunu doğrulamak ve geri yüklemek | Satın alma durumu (Bölüm 2) | Amerika Birleşik Devletleri · satın aldığında veya geri yüklediğinde · internet üzerinden şifreli | Bölüm 4 |
| Apple Inc. | Ödemeler, uygulama dağıtımı, değerlendirme isteği | Ödeme ve abonelik bilgileri (Apple Hesabına bağlı) | Amerika Birleşik Devletleri ve diğer ülkeler · ödeme yaptığında · Apple ödeme sistemi | Apple’ın politikasına göre |
| Google LLC (Gmail) | Destek e-postasını almak | Destek e-postası (Bölüm 2) | Amerika Birleşik Devletleri ve diğer ülkeler · bize yazdığında · e-posta | Bölüm 4 |
| Anthropic, PBC (Claude API) | Sonraki soruları, sahne metnini ve olumlamayı yazmak | Tanıtım sırasındaki cevaplar (Bölüm 2, adın asla), dil | Amerika Birleşik Devletleri ve diğer ülkeler · sorular veya sahne oluşturulurken · internet üzerinden şifreli | 30 gün içinde silinir (Bölüm 4) |
| Neosapience, Inc. (Typecast) | Sahne metninden ses oluşturmak | Sahne metni, dil | Kore Cumhuriyeti ve diğer ülkeler · sahne sesi oluşturulurken · internet üzerinden şifreli | Typecast’in politikasına göre |
| Cloudflare, Inc. | Uygulama ile Anthropic ve Typecast arasındaki aktarma sunucusu (bizim işlettiğimiz), günlük sınır | Tanıtım sırasındaki cevaplar ve sahne metni (aktarılır, saklanmaz); rastgele cihaz kimliğinin ve IP adresinin tek yönlü özetleri ve o günün sayımı | Amerika Birleşik Devletleri ve diğer ülkeler · sorular, sahne veya sahne sesi oluşturulurken · internet üzerinden şifreli | Sayımlar: 2 gün |

- Politikaları: PostHog <https://posthog.com/privacy>, RevenueCat <https://www.revenuecat.com/privacy>, Apple <https://www.apple.com/legal/privacy/>, Google <https://policies.google.com/privacy>, Anthropic <https://privacy.claude.com/en/articles/7996866>, Typecast <https://typecast.ai>, Cloudflare <https://www.cloudflare.com/privacypolicy/>
- Aktarma sunucumuz cevaplarını ve sahne metnini kaydetmez veya saklamaz; yalnızca Anthropic’e ve Typecast’e iletir. Geri gelen sahne ve ses yalnızca iPhone’unda saklanır.
- Bu verilerin cihazından çıkmasını istemiyorsan Ayarlar’da kullanım verisi anahtarını ve ses anahtarını kapat. Ücretli özellikler için satın alma durumu gereklidir.

## 4. Saklama ve silme

- Anonim kullanım verisi ve hata raporları: **1 yıl** saklanır, ardından PostHog’da otomatik olarak silinir.
- Satın alma durumu: satın alımın veya aboneliğin geçerli olduğu sürece ve kanunun gerektirdiği süre boyunca saklanır (ör. Kore Elektronik Ticarette Tüketicinin Korunması Kanunu’na göre ödeme kayıtları için 5 yıl).
- Destek e-postaları: yanıtımızdan sonra **1 yıl** saklanır, ardından silinir.
- Tanıtım sırasındaki cevaplar ve sahne metni: ne biz ne de aktarma sunucusu saklar. Anthropic, API girdi ve çıktılarını varsayılan olarak **30 gün içinde** otomatik olarak siler ve modellerini eğitmek için kullanmaz (otomatik sistemlerinin kullanım politikası ihlali olarak işaretlediği içerik 2 yıla kadar, kanunun gerektirdiği veriler daha uzun süre saklanabilir). Typecast için kendi politikası geçerlidir. Günlük sayımlar (özet değerler) **2 gün** sonra otomatik olarak silinir.
- Cihazındaki veriler (olumlama, sahne, kayıtlar, ses dosyaları, kendi ses kayıtların, izin seçimlerin) Uygulamayı sildiğinde silinir. Dışa aktardığın bir yedek, sen silene kadar kaydettiğin yerde kalır.
- Silme yöntemi: elektronik dosyalar geri getirilemeyecek şekilde silinir. Kâğıt kayıt tutmayız.

## 5. İzni geri çekme ve hakların

- **Kullanım verisi:** Uygulamada **Ayarlar > Anonim kullanım verisi gönder** seçeneğine git ve kapat. Gönderim hemen durur. Yeniden açarsan gönderim yeniden başlar. Her iki durumda da satın alımlar dahil her şey aynı çalışır.
- **Sahne yazımı ve ses:** Uygulamada **Ayarlar > Ses > Sesli sürüm oluştur** seçeneğine git ve kapat. Bundan sonra cevapların ve sahne metnin gönderilmez; yeni bir sahne cihazında oluşturulur ve ses olmadan metin olarak görünür. Satın alımlar dahil her şey aynı çalışır.
- Verilerine erişmeyi, düzeltilmesini, silinmesini veya işlenmesinin kısıtlanmasını e-postayla (Bölüm 7) isteyebilirsin. Gecikmeden (10 gün içinde) yanıt veririz. Veriler yalnızca rastgele bir anonim kimlikle saklandığı için seninle eşleştiremediğimiz verileri bulamayabiliriz. Uygulamayı silersen anonim kimlik cihazından kaldırılır, böylece sonraki veriler öncekilerle ilişkilendirilmez.
- Abonelik iptali ve geri ödeme talepleri Apple üzerinden yapılır (iPhone Ayarları > Apple Hesabı > Abonelikler ya da Uygulamada Ayarlar > Aboneliği yönet; geri ödeme için <https://reportaproblem.apple.com>).

## 6. Çerezler, çocuklar, güvenlik

- Uygulama çerez kullanmaz. Kullanım verisi, cihazında oluşturulan rastgele bir kimlikle gruplanır ve reddedersen gönderilmez.
- Uygulama 14 yaşın altındaki çocuklar (veya ülkendeki asgari yaş) için tasarlanmamıştır ve onların verilerini bilerek toplamayız.
- Güvenlik: şifreli aktarım (HTTPS), hizmet sağlayıcı hesaplarında en az yetkiyle erişim ve iki adımlı doğrulama; yalnızca ihtiyacımız olanı toplarız.

## 7. İletişim

- Gizlilik sorumlusu: Yuseung Jang, sahibi
- E-posta: <tomokijang30@gmail.com>
- İşleten: Ring (şahıs işletmesi) · Temsilci: Yuseung Jang

## 8. Değişiklikler

Bu politikayı değiştirirsek yeni sürümü yürürlük tarihiyle birlikte bu sayfada yayımlarız. Yeni türde veri toplamak gibi önemli değişikliklerde bunu en az 7 gün önceden bildiririz.
