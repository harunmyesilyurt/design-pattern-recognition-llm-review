## 8. Sonuç

Bu raporda Pandey ve arkadaşlarının (2025) *Empirical Software Engineering* dergisinde yayımlanan "Design pattern recognition: A study of large language models" başlıklı makalesi incelenmiştir. Makalenin temel amacı, dil modellerinin Java kaynak kodundan ürettiği gömme vektörlerinin, desene özgü kurallar yazmadan ve ek ön eğitim yapmadan Gang of Four tasarım desenlerini tanımak için kullanılıp kullanılamayacağını araştırmaktır. Bu amaçla Code2Vec, CodeBERT, CodeGPT, CodeT5 ve RoBERTa modellerinin vektörleri P-MARt deposundaki beş yaratımsal desen üzerinde k-NN sınıflandırıcısıyla değerlendirilmiştir.

### 8.1. Araştırma sorularına verilen yanıtların özeti

**Tablo 15.** Araştırma soruları ve makalenin bulgularına dayanan yanıtlar

| Araştırma sorusu | Makalenin bulgularına dayanan yanıt |
| --- | --- |
| **AS1:** Hangi model en iyi performansı göstermektedir? | RoBERTa en yüksek ortalama F1 değerine sahiptir (özette ve tablolarda 0,91, 6.3. bölüm metninde 0,90). Onu CodeGPT (0,79) ve CodeBERT (0,77) izlemektedir. CodeBERT desenler arasında en istikrarlı modeldir. Modeller arasındaki farklar istatistiksel olarak anlamlı değildir. |
| **AS2:** Hangi desenler daha kolay tespit edilmektedir? | Factory Method ve Prototype en tutarlı tespit edilen desenlerdir. En yüksek tekil F1 değeri Builder'da elde edilmiştir (RoBERTa ile 1,00). Ancak bu değer yalnızca 9 örneğe dayanır. Singleton en düşük ortalamaya, Abstract Factory en yüksek değişkenliğe sahiptir. |
| **AS2.1:** Sonuçlar önceki yöntemlerle nasıl karşılaştırılmaktadır? | Dil modelleri beş desenin birinde (Builder) en iyi, üçünde ikinci en iyi sonucu vermiştir. Önceki yöntemlerle aradaki fark istatistiksel olarak anlamlı değildir. Yaklaşımın asıl avantajı desene özgü kural ve kapsamlı etiketli veri gerektirmemesidir. |
| **AS3:** Modeller aynı örnekleri tutarlı biçimde sınıflandırmakta mıdır? | Tutarlılık desene bağlıdır. Abstract Factory ve Prototype örnekleri büyük ölçüde tutarlı biçimde doğru sınıflandırılırken, Singleton örneklerinin yaklaşık yarısı tutarsız sonuç vermiştir. |
| **AS3.1:** Tutarsızlıklara hangi faktörler yol açmaktadır? | Dosya boyutu, desenin standart biçimde uygulanıp uygulanmadığı, desen adlarının ve anahtar sözcüklerin kullanımı ile yapısal karmaşıklık belirleyici faktörler olarak öne çıkmaktadır. |

### 8.2. Genel değerlendirme

İnceleme sonucunda çalışmanın ana mesajının "dil modelleri önceki yöntemlerden daha başarılıdır" değil, **"dil modelleri çok daha az kurulum emeğiyle önceki yöntemlere yakın sonuçlar verebilmektedir"** olduğu görülmüştür. Bu ayrım önemlidir. Çünkü tanımlayıcı düzeyde önceki yöntemler beş desenin dördünde önde olup, istatistiksel testler ise mevcut veriyle iki yaklaşım arasında bir fark gösterememektedir.

Eleştirel değerlendirme bölümünde, bu sonucun gücünü sınırlayan çeşitli etkenler tartışılmıştır. Bunların başlıcaları küçük ve eski bir veri kümesi, dosya düzeyinde etiketleme, düşük istatistiksel güce sahip testler, model sürümleri ve ince ayar sürecine ilişkin belirsizlikler ile metin ve tablolar arasındaki raporlama farklılıklarıdır. Dosya düzeyindeki analiz ise modellerin başarısının desen adları ve dosya boyutu gibi yüzeysel özelliklere duyarlı olduğunu göstermektedir. Bu bulgu, modellerin desen yapısını ne ölçüde öğrendiği sorusunu açık bırakmaktadır.

### 8.3. Yazılım mühendisliği alanına katkı

Çalışmanın yazılım mühendisliği alanına katkıları şöyle özetlenebilir:

1. **Yöntemsel katkı:** Hazır ön eğitimli modellerin vektörleri ile basit bir sınıflandırıcının birleştirilmesinin, tasarım deseni tanımada uygulanabilir bir başlangıç noktası olduğu gösterilmiştir. Bu yaklaşım kodun derlenmesini gerektirmediğinden sürekli entegrasyon ve kod inceleme süreçlerine uyarlanmaya elverişlidir.
2. **Karşılaştırmalı katkı:** Farklı mimarilere sahip beş model aynı koşullarda karşılaştırılmış ve sonuçlar yerleşik DPR yöntemleriyle aynı tabloda sunulmuştur.
3. **Uygulamaya yönelik katkı:** Model seçiminde başarı, istikrar ve hesaplama süresinin birlikte dikkate alınması gerektiği gösterilmiştir. RoBERTa hem en yüksek ortalamayı hem de en kısa ince ayar ve tahmin süresini sunarken, CodeBERT en istikrarlı model olmuştur.
4. **Nesneye dayalı programlama açısından katkı:** Çalışma, NDP'nin en bilinen ürünlerinden olan GoF yaratımsal desenlerini konu almaktadır. Bölüm 5'te gösterildiği gibi dosya düzeyindeki bulgular, desenlerin standart biçimlerine uygun, açık adlandırmalarla ve küçük, odaklı sınıflarda uygulanmasının hem insanlar hem de otomatik araçlar için kodun anlaşılırlığını artırdığını dolaylı olarak desteklemektedir. Aynı bulgular, dil modellerinin NDP'nin özünü oluşturan sınıflar arası rol ilişkilerini ancak sınırlı ölçüde yakalayabildiğini de düşündürmektedir.

### 8.4. Gelecek çalışmalar için öneriler

Yazarların önerileri ile bu raporda geliştirilen öneriler birlikte değerlendirildiğinde, alandaki öncelikli araştırma yönleri şunlardır:

- Çalışmanın davranışsal ve yapısal desenlere, başka programlama dillerine ve alana özgü desenlere genişletilmesi.
- Modellerin desen yapısını mı yoksa adlandırmayı mı öğrendiğini ayırt edecek tanımlayıcı maskeleme deneyleri yapılması.
- Ön eğitim verisinde bulunma olasılığı düşük kodlarla veri sızıntısı riskinin azaltılması.
- Tek dosya yerine birlikte çalışan sınıf gruplarını temsil eden yöntemlerin geliştirilmesi.
- Açıklanabilirlik tekniklerinin dil modeli tabanlı DPR araçlarına eklenmesi.
- Çapraz doğrulama, etki büyüklüğü ve eşdeğerlik testleriyle daha güçlü bir istatistiksel değerlendirme yapılması.

Sonuç olarak incelenen makale, tasarım deseni tanıma alanında dil modellerinin kullanımına ilişkin sistematik ve dürüst biçimde raporlanmış bir ilk adım niteliğindedir. Çalışmanın bulguları kesin bir üstünlük iddiasını desteklememekle birlikte, kural yazma maliyetini azaltan yeni bir araştırma yönünün uygulanabilir olduğunu göstermektedir. Bu yönün olgunlaşması için daha geniş veri kümeleri, daha çeşitli desenler ve açıklanabilir yöntemlerle yapılacak yeni çalışmalara ihtiyaç vardır.

## Kaynakça (bu dosyada kullanılan)

Pandey, S. K., Chand, S., Horkoff, J., Staron, M., Ochodek, M., & Durisic, D. (2025). Design pattern recognition: A study of large language models. *Empirical Software Engineering, 30*, Article 69. https://doi.org/10.1007/s10664-025-10625-1
