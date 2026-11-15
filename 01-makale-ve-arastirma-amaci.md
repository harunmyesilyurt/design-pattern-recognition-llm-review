# Büyük Dil Modelleri ile Tasarım Desenlerinin Tanınması: Akademik Makale İncelemesi

**Rapor deposu:** https://github.com/harunmyesilyurt/design-pattern-recognition-llm-review

## 1. Makalenin Kimliği ve Seçilme Gerekçesi

**Makale adı:** Design Pattern Recognition: A Study of Large Language Models  
**Yazarlar:** Sushant Kumar Pandey, Sivajeet Chand, Jennifer Horkoff, Miroslaw Staron, Miroslaw Ochodek ve Darko Durisic  
**Yayın yılı:** 2025  
**Dergi:** *Empirical Software Engineering*  
**Cilt / makale numarası:** 30 / 69  
**Yayımlanma tarihi:** 18 Şubat 2025  
**DOI:** https://doi.org/10.1007/s10664-025-10625-1  
**Makale bağlantısı:** https://link.springer.com/article/10.1007/s10664-025-10625-1

Bu incelemede, Pandey ve arkadaşlarının (2025) büyük dil modelleri kullanılarak nesne yönelimli tasarım desenlerinin kaynak koddan tespit edilmesini konu alan çalışması ele alınmaktadır. Makale, nesneye dayalı programlamanın önemli yapı taşlarından biri olan tasarım desenlerini doğrudan incelemesi nedeniyle ders kapsamında belirlenen akademik makale incelemesi seçeneğiyle ilişkilidir. Çalışmanın odak noktası, geliştiricilerin kaynak kod üzerinde kullandığı tasarım desenlerini belirlemek için dil modellerinden elde edilen kod temsillerinin kullanılıp kullanılamayacağıdır.

Bu raporun amacı, incelenen çalışmanın araştırma problemini, yöntemini ve bulgularını sistematik biçimde değerlendirmek; kullanılan yaklaşımın nesne yönelimli programlama ile bağını açıklamak; önceki araştırmalarla ilişkisini ortaya koymak ve yöntemin geliştirilmesine yönelik öneriler sunmaktır. Rapor, yeni bir yazılım uygulaması geliştirmekten ziyade yayımlanmış bir bilimsel çalışmanın eleştirel incelemesine odaklanmaktadır.

> **İndeks bilgisi:** Makalenin yayımlandığı *Empirical Software Engineering* dergisi (ISSN 1382-3256, eISSN 1573-7616), Clarivate Journal Citation Reports'ta **Science Citation Index Expanded (SCIE)** kapsamında ve "Computer Science, Software Engineering" kategorisinde listelenmektedir. Bu bilgi, Sakarya Üniversitesi Kütüphanesi kampüs dışı erişimi üzerinden Journal Citation Reports'ta kontrol edilmiştir (JCR veri kümesi güncelleme tarihi: 14 Ekim 2026; en güncel JCR yılı: 2025).

## 2. Makalenin Temel Konusu, Amacı ve Araştırma Soruları

### 2.1. Temel konu ve araştırma problemi

Yazılım sistemlerinin büyümesi ve karmaşıklaşması, mevcut kaynak kodun yapısının anlaşılmasını ve bakımının sürdürülmesini zorlaştırmaktadır. Nesne yönelimli yazılım tasarımında tekrar eden problemlere çözüm sunan tasarım desenleri, kodun organizasyonunu açıklamada önemli rol oynar. Bununla birlikte, büyük kod tabanlarında hangi tasarım deseninin nerede kullanıldığını manuel olarak belirlemek zaman ve uzmanlık gerektirebilir (Pandey vd., 2025).

Makalenin çıkış noktası, **tasarım deseni tanıma** (*Design Pattern Recognition*, DPR) alanındaki mevcut otomatik yöntemlerin sınırlılıklarıdır. Yazarlar, bazı yöntemlerin her desen için özel olarak geliştirilmiş kurallara veya kapsamlı ön işlemeye ihtiyaç duyduğunu; makine öğrenmesi tabanlı yaklaşımların ise yeterli miktarda etiketli veri gerektirebildiğini belirtmektedir. Sözdizim ağacına (*Abstract Syntax Tree*, AST) dayanan bazı yöntemlerde derlenemeyen kod parçalarının analiz edilmesi de güçleşebilir (Pandey vd., 2025, Bölüm 1).

Bu bağlamda çalışmanın temel araştırma problemi şöyle özetlenebilir: **Büyük dil modellerinin kaynak koddan ürettiği sayısal temsiller, tasarım desenlerini yoğun desen-özel kural tanımları ve ek alan-özel ön eğitim gerektirmeden tespit etmek için kullanılabilir mi?** Bu ifade, makaledeki motivasyonun rapor kapsamında Türkçe olarak yeniden formüle edilmiş hâlidir; yazarların birebir alıntısı değildir.

### 2.2. Araştırmanın amacı

Araştırmanın temel amacı, farklı dil modellerinin Java kaynak kodlarında belirli Gang of Four (GoF) tasarım desenlerini tanımadaki performansını karşılaştırmaktır. Bu amaçla Code2Vec, CodeBERT, CodeGPT, CodeT5 ve RoBERTa modellerinin ürettiği kod gömme vektörleri (*embeddings*) değerlendirilmiş; söz konusu temsiller k-en yakın komşu (*k-nearest neighbors*, k-NN) sınıflandırıcısında kullanılmıştır (Pandey vd., 2025, Özet ve Bölüm 1).

Çalışma beş tasarım desenine odaklanmaktadır: Singleton, Builder, Prototype, Factory Method ve Abstract Factory. Yazarlar yalnızca hangi modelin daha yüksek performans gösterdiğini değil, farklı desenlerin hangi ölçüde tanınabildiğini ve yanlış sınıflandırmaları etkileyebilecek etmenleri de araştırmaktadır. Code2Vec önceki çalışmadan alınmış ön eğitimli sürümüyle kullanılırken, diğer dört model için bu göreve özel ilave ön eğitim yapılmamıştır. Dolayısıyla çalışma **bütün modellerin sıfırdan eğitildiği** bir deney olarak yorumlanmamalıdır.

### 2.3. Araştırma soruları

Makalenin giriş bölümünde belirtilen araştırma soruları aşağıda anlamları korunarak Türkçeleştirilmiştir:

**AS1 — Seçilen tasarım desenlerinin tanınmasında hangi büyük dil modeli en iyi performansı göstermektedir?**  
Bu soru, modellerin precision, recall ve F1 skoru gibi ölçütlerle karşılaştırılmasını amaçlar.

**AS2 — İncelenen tasarım desenlerinden hangileri büyük dil modelleri tarafından daha kolay tespit edilebilmektedir?**  
Bu soru, tespit başarısının tasarım desenine göre değişip değişmediğini inceler.

**AS2.1 — Elde edilen tasarım deseni tanıma sonuçları, alandaki önceki başarılı yöntemlerle nasıl karşılaştırılabilir?**  
Yazarlar, dil modeli tabanlı yaklaşımı mevcut yöntemlerle kıyaslayarak performans ve uygulama gereksinimlerini birlikte değerlendirmektedir.

**AS3 — Farklı büyük dil modelleri, aynı tasarım deseni örneklerini tutarlı biçimde doğru veya yanlış sınıflandırmakta mıdır?**  
Bu soru, yalnızca toplam başarı puanlarına değil, tek tek kod örnekleri üzerindeki sınıflandırmaların tutarlılığına odaklanır.

**AS3.1 — Modellerin sınıflandırma sonuçlarındaki tutarsızlıklara hangi faktörler yol açmaktadır?**  
Burada kodun anlamsal ve sözdizimsel özellikleri, uygulama bağlamı, anahtar sözcükler ve desenin kodlanış biçimi gibi etmenler değerlendirilmektedir.

### 2.4. Araştırmanın kapsamı ve ilk değerlendirme

Makale, Java kaynak kodları ve seçili beş GoF tasarım deseni üzerinde gerçekleştirilen deneysel bir karşılaştırmadır. Bu kapsam, sonuçların doğrudan bütün nesne yönelimli programlama dillerine veya bütün tasarım desenlerine genellenmesini sınırlar. Çalışmanın önemli yanı, tasarım desenlerini yalnızca açıkça tanımlanmış yapısal kurallarla aramak yerine dil modellerinin kaynak koddan çıkardığı temsiller aracılığıyla tespit etmeyi araştırmasıdır.

**İnceleme yazarının ön değerlendirmesi:** Bu yaklaşım, ileride tasarım desenlerinin tespitinin kod inceleme ve bakım süreçlerine entegre edilmesi bakımından anlamlı bir araştırma yönü sunmaktadır. Bununla birlikte deneylerin Java ile sınırlandırılması, farklı dillerde ve gerçek endüstriyel kod tabanlarında ek doğrulama yapılması gereğini gündeme getirmektedir. Bu değerlendirme, makalenin sonuçlarından hareketle geliştirilmiş bir yorumdur; çalışmanın doğrudan kanıtladığı evrensel bir başarı iddiası değildir.

## Kaynakça (bu dosyada kullanılan)

Pandey, S. K., Chand, S., Horkoff, J., Staron, M., Ochodek, M., & Durisic, D. (2025). Design pattern recognition: A study of large language models. *Empirical Software Engineering, 30*, Article 69. https://doi.org/10.1007/s10664-025-10625-1
