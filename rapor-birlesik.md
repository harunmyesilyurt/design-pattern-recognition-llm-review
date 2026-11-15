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

## 3. Araştırma Yöntemi ve Teknolojik Yaklaşımlar

Bu bölümde Pandey ve arkadaşlarının (2025) tasarım deseni tanıma deneyini nasıl kurguladığı ele alınmaktadır. Bölümde sırasıyla yaklaşımın genel mantığı, kullanılan veri kümesi, seçilen tasarım desenleri, karşılaştırılan modeller, sınıflandırma süreci, değerlendirme ölçütleri ve deney ortamı açıklanmaktadır. Bölümdeki tüm sayısal bilgiler makalenin 3., 4. ve 5. bölümlerinden ve ilgili tablolarından aktarılmıştır.

### 3.1. Yaklaşımın genel mantığı

Çalışmada büyük dil modellerine doğal dilde "Bu kodda hangi tasarım deseni var?" biçiminde bir soru yöneltilmemektedir. Başka bir ifadeyle modeller, tasarım desenini metin olarak üreten sohbet tabanlı birer asistan gibi kullanılmamaktadır. Yöntem iki aşamalıdır (Pandey vd., 2025, Bölüm 3.2 ve 4.1):

1. **Temsil üretimi:** Java kaynak kodu dil modeline verilir ve model, kodu yüksek boyutlu bir sayı vektörüne, yani bir **gömme vektörüne** (*embedding*) dönüştürür. Bu vektörün, kodun sözdizimsel ve anlamsal özelliklerini taşıdığı varsayılır.
2. **Sınıflandırma:** Elde edilen vektörler **k-en yakın komşu** (*k-nearest neighbors*, k-NN) sınıflandırıcısına verilir. k-NN, yeni bir programın vektörüne Öklid uzaklığı bakımından en yakın k adet etiketli programı bulur ve bu komşuların çoğunluk etiketine göre karar verir.

Yazarlar bu tasarımı, ön eğitimli modelin ürettiği temsillerin göreve özgü ayrı bir modele girdi olarak verildiği bir ince ayar (*fine-tuning*) biçimi olarak tanımlamaktadır. Yazarlara göre bu yol, küçük veri kümelerinde aşırı öğrenme (*overfitting*) riskini azaltmakta ve göreve uygun bir model mimarisi seçmeye esneklik tanımaktadır (Pandey vd., 2025, Bölüm 3.2). k-NN'nin seçilme gerekçeleri arasında yöntemin basitliği, anlamsal arama mantığıyla uyumu ve bir kararın hangi benzer örneklere dayandığının geri getirilebilmesi sayılmaktadır (Pandey vd., 2025, Bölüm 4.2.1).

Bu ayrım raporun geri kalanı açısından önemlidir. Makalede "büyük dil modeli" ifadesi, metin üreten bir modelden çok **kod temsili üreten bir kodlayıcı** anlamında kullanılmaktadır. Dolayısıyla bulgular, modellerin "tasarım desenini bilip söyleyebilmesi" olarak değil, **ürettikleri vektörlerin desenleri ayırt etmeye yetecek bilgiyi taşıyıp taşımadığı** olarak okunmalıdır.

### 3.2. Önceki çalışmayla bağlantı ve ön eğitim tercihi

Makale, aynı araştırma grubunun önceki bir çalışmasının devamı niteliğindedir. Chand ve arkadaşları (2023), Code2Vec ve Word2Vec modellerini iki otomotiv kod tabanı (AndroidAuto ve GENIVI) üzerinde ön eğitime tabi tutmuş ve Singleton, Prototype ve Builder desenlerinde Code2Vec için 0,78, Word2Vec için 0,69 ortalama F1 skoru raporlamıştır (Pandey vd., 2025, Bölüm 1 ve 3.2).

İncelenen çalışmada bu sonuçtan hareketle yalnızca Code2Vec önceki çalışmadaki ön eğitimli hâliyle kullanılmıştır. Yazarlar Code2Vec'in ön eğitim olmadan kullanılamayacağını belirtmektedir. Diğer dört model (CodeBERT, CodeGPT, CodeT5 ve RoBERTa) için göreve özgü ek bir ön eğitim yapılmamış, Hugging Face üzerinden erişilen hazır ön eğitimli sürümleri kullanılmıştır (Pandey vd., 2025, Tablo 1).

### 3.3. Veri kümesi: P-MARt

Deneylerde, tasarım deseni tanıma çalışmalarında sıkça kullanılan **P-MARt** (*Pattern-like Micro-Architecture Repository*) deposundaki dokuz açık kaynak Java projesi kullanılmıştır. P-MARt, hangi dosyaların hangi tasarım desenini içerdiğini gösteren bir XML dosyasıyla birlikte gelmekte, bu nedenle doğruluğu kabul edilmiş bir etiket kaynağı (*ground truth*) sunmaktadır. Depodaki dokuz proje toplam 4.374 dosya ve yaklaşık 482.896 satır koddan oluşmaktadır (Pandey vd., 2025, Bölüm 5.2 ve Tablo 2).

**Tablo 1.** Çalışmada kullanılan desen örneklerinin sayısı (Pandey vd., 2025, Tablo 3'ten derlenmiştir)

| Tasarım deseni | Pozitif örnek (dosya) sayısı |
| --- | :---: |
| Abstract Factory | 16 |
| Builder | 9 |
| Factory Method | 10 |
| Prototype | 34 |
| Singleton | 24 |
| **Toplam** | **93** |

Not: Makaledeki Tablo 3, örneklerin hangi P-MARt projesinden geldiğini de proje bazında göstermektedir. Bu raporda yalnızca desen başına toplamlar aktarılmıştır. Bu toplamlar makale metninde de ayrıca doğrulanmaktadır.

Tablo 1, veri kümesinin küçük ve dengesiz olduğunu göstermektedir. En az örnek Builder (9), en fazla örnek ise Prototype (34) desenine aittir. Toplam pozitif örnek sayısı 93'tür. Bu sayı, makalenin t-SNE görsellerinde belirtilen "93 program" ifadesiyle de örtüşmektedir (Pandey vd., 2025, Şekil 3).

**Negatif örnekler.** Her desen için yalnızca o deseni içeren dosyalar pozitif örnek kabul edilmiştir. Negatif grup iki kaynaktan oluşturulmuştur: (i) XML dosyasında hiçbir desen veya anti-desen ile ilişkilendirilmemiş 50 Java dosyası ve (ii) incelenen desen dışındaki başka desenleri içeren dosyalar. Örneğin Singleton deneyinde bir Prototype dosyası negatif örnek sayılmaktadır. Desensiz 50 dosyanın büyük bölümü JRefactory (35) ve QuickUML (8) projelerinden gelmekte ve dosya uzunlukları 21 ile 399 satır arasında değişmektedir (Pandey vd., 2025, Bölüm 5.3).

**Sınıf dengesizliği.** Yazarlar, her deneyin eğitim kümesinde negatif örneklerin oranını %40 ile %60 arasında tutarak sınıf dengesizliğinin sonuçları yapay biçimde yükseltmesini önlemeye çalışmıştır. Negatif örnekler her deneyde rastgele seçilmiştir (Pandey vd., 2025, Bölüm 5.3).

Bu tasarımın önemli bir sonucu vardır: Sınıflandırma görevi, beş desenin tek bir modelde birbirinden ayrıldığı çok sınıflı bir problem olarak değil, **her desen için ayrı yürütülen ikili bir problem** ("bu dosya Singleton mı, değil mi?") olarak kurulmuştur.

### 3.4. Tasarım desenlerinin seçimi

Çalışma, Gang of Four kataloğundaki **yaratımsal** (*creational*) desenlerle sınırlandırılmıştır: Singleton, Builder, Prototype, Abstract Factory ve Factory Method. Yazarlar bu tercihi üç gerekçeye dayandırmaktadır (Pandey vd., 2025, Bölüm 5.3):

- Bu desenler yazılım mühendisliği topluluğunda yaygın olarak tanınmaktadır ve SparT, DBF, RaM, DPD ve GEML gibi önceki yöntemlerde de kullanılmıştır. Bu durum sonuçların literatürle karşılaştırılmasını mümkün kılmaktadır.
- Rahman ve arkadaşlarının (2023, akt. Pandey vd., 2025) bulgusuna göre yaratımsal desenlerin yazılım kalitesine olumlu etkisi davranışsal ve yapısal desenlere göre daha belirgindir.
- Çalışmanın amacı ilk aşamada yaklaşımın umut verici olup olmadığını görmektir. Bu nedenle karmaşıklığı yönetmek için desen türleri bir tür ile sınırlandırılmıştır.

Yazarlar seçilen desenlerin farklı soyutlama düzeylerini temsil ettiğini de vurgulamaktadır. Singleton özel kurucu (*private constructor*) ve statik örnek alanı gibi belirgin işaretleri olan basit bir desendir. Builder ve Prototype nesne oluşturmayı soyutlayan orta düzey desenlerdir. Abstract Factory ve Factory Method ise daha yüksek soyutlama içerdiklerinden tanınmaları daha güç kabul edilmektedir.

### 3.5. Karşılaştırılan modeller

Model seçiminde 2018'den yeni olma, Java kodu ve/veya belgeleri üzerinde eğitilmiş olma, yazılım mühendisliği görevlerinde başarılı kullanım geçmişi, açık kaynak olma ve ileride ön eğitime uygun olma ölçütleri kullanılmıştır. Yalnızca kullanıcı arayüzü üzerinden erişilebilen modeller, örneğin GPT-4, kapsam dışında bırakılmıştır (Pandey vd., 2025, Bölüm 5.1).

**Tablo 2.** Çalışmada kullanılan modeller (Pandey vd., 2025, Bölüm 5.1, Tablo 1 ve Tablo 4'ten derlenmiştir)

| Model | Temel mimari / yaklaşım | Bu çalışmadaki kullanım biçimi |
| --- | --- | --- |
| Code2Vec | Soyut sözdizim ağacındaki (AST) yolları vektöre dönüştüren model | Önceki çalışmada AndroidAuto ve GENIVI üzerinde ön eğitilmiş sürüm |
| CodeBERT | BERT tabanlı, maskeli dil modeli hedefiyle kod ve doğal dil üzerinde eğitilmiş kodlayıcı | Ek ön eğitim yok; ön eğitimli sürüm |
| CodeGPT | GPT tabanlı, kod üretimi için geliştirilmiş üretici model | Ek ön eğitim yok; ön eğitimli sürüm |
| CodeT5 | T5 tabanlı, metinden metne çalışan kodlayıcı-çözücü model | Ek ön eğitim yok; ön eğitimli sürüm |
| RoBERTa | BERT'in iyileştirilmiş sürümü; kod için değil genel doğal dil için eğitilmiş model | Ek ön eğitim yok; `roberta-base` sürümü |

Bu modeller arasında RoBERTa'nın özel bir yeri vardır. RoBERTa, kaynak koda özgü bir model değil, genel amaçlı bir doğal dil modelidir. Yazarlar, bu modelin en yüksek başarıyı göstermesini kendileri de "beklenmedik" olarak nitelendirmektedir (Pandey vd., 2025, Bölüm 6.1). Bu durum Bölüm 4'te ayrıca tartışılmaktadır.

### 3.6. Sınıflandırma süreci

Makaledeki Algoritma 1 ve Şekil 1, süreci üç evrede özetlemektedir (Pandey vd., 2025, Bölüm 4):

1. **Evre A, girdi:** Desen içerip içermediği sorgulanan Java programları alınır. Değerlendirme aşamasında bu programların P-MARt etiketleri bilinmektedir. Pratik kullanımda ise etiket bilinmez.
2. **Evre B, gömme vektörü çıkarımı:** Her program ilgili modelin belirteçleyicisiyle (*tokenizer*) belirteçlere ayrılır. Model bu belirteçlerden program düzeyinde bir vektör üretir. Yazarlar, büyük dosyalarda satır gömmelerinin ortalaması alınırken bağlamsal bilgi kaybı yaşanabileceğini ayrıca belirtmektedir (Pandey vd., 2025, Bölüm 6.4).
3. **Evre C, k-NN ile karar:** Programlar arasındaki Öklid uzaklıkları bir uzaklık matrisinde hesaplanır. Her program için en yakın k komşu bulunur ve çoğunluk etiketi tahmin olarak atanır.

Deney ayarlarında **k = 3** seçilmiştir. Yazarlar bu tercihi yanlılık-varyans dengesi, az sayıda pozitif ve negatif örnek bulunması ve hesaplama verimliliği ile gerekçelendirmektedir. Veri az olduğu için eğitim ve test kümeleri **%80/%20** oranında ayrılmıştır. Her deney, rastlantısal etkileri azaltmak amacıyla **on kez** tekrarlanmış ve ölçütlerin ortalaması alınmıştır (Pandey vd., 2025, Bölüm 5.6). Aynı paragrafta ortalamanın "beş çalıştırma üzerinden" alındığı da yazılmaktadır. Tekrar sayısına ilişkin bu tutarsızlık makalede açıklanmamaktadır.

### 3.7. Değerlendirme ölçütleri

Makalede iki tür değerlendirme yapılmaktadır. Birincisi, gömme vektörlerinin desenlere göre kendiliğinden kümelenip kümelenmediğini inceleyen **kümeleme odaklı** değerlendirmedir. İkincisi, k-NN sınıflandırıcısının başarısını ölçen **sınıflandırma odaklı** değerlendirmedir (Pandey vd., 2025, Bölüm 5.4).

**Tablo 3.** Çalışmada kullanılan değerlendirme ölçütleri ve yorumları

| Ölçüt | Ne ölçer? | Yorum |
| --- | --- | --- |
| t-SNE görselleştirmesi | Yüksek boyutlu vektörlerin iki boyuta indirgenmiş görüntüsü | Görsel kümeleşme sezgisi verir; sayısal bir başarı ölçütü değildir |
| Silhouette skoru | Kümelerin ne kadar ayrık ve kendi içinde ne kadar sıkı olduğu | −1 ile +1 arasındadır; +1'e yaklaştıkça kümeler daha belirgindir |
| Davies-Bouldin indeksi | Her kümenin kendisine en benzer kümeyle ortalama benzerlik oranı | 0'dan başlar; düşük değer daha iyi ayrışma demektir |
| Kesinlik (*precision*) | "Bu desen var" denen dosyaların ne kadarının gerçekten o deseni içerdiği | Yanlış alarmları (yanlış pozitif) cezalandırır |
| Duyarlılık (*recall*) | Gerçekte deseni içeren dosyaların ne kadarının yakalandığı | Kaçırılan örnekleri (yanlış negatif) cezalandırır |
| F1 skoru | Kesinlik ve duyarlılığın harmonik ortalaması | İki hata türünü tek bir sayıda dengeler |
| Eşleştirilmiş t-testi | İki ilişkili grubun ortalamaları arasındaki farkın anlamlılığı | α = 0,05; p < 0,05 ise fark istatistiksel olarak anlamlı kabul edilir |
| Standart sapma ve değişkenlik oranı | Bir modelin desenler arasında ne kadar tutarlı olduğu | Değişkenlik oranı (F1_max − F1_min) / F1_ortalama ile hesaplanmıştır |

Bu ölçütlerin birbirine karıştırılmaması gerekir. t-SNE, Silhouette ve Davies-Bouldin değerleri yalnızca vektör uzayının **genel yapısı** hakkında bilgi verir ve k-NN'nin başarısını doğrudan ölçmez. Kesinlik, duyarlılık ve F1 ise sınıflandırıcının **tahmin başarısını** ölçer. t-testi ise bir başarı ölçütü değildir. Gözlenen farkların rastlantısal değişkenlikle açıklanıp açıklanamayacağını sınar.

Tutarlılık sorusunu (AS3) yanıtlamak için yazarlar, farklı negatif örnek kümeleri seçildiğinde her bir dosyanın beş model tarafından tutarlı biçimde doğru ya da yanlış sınıflandırılıp sınıflandırılmadığını da incelemiştir (Pandey vd., 2025, Bölüm 5.4).

### 3.8. Karşılaştırma için seçilen önceki yöntemler

Dil modeli tabanlı sonuçlar, Moreira ve arkadaşlarının (2022, akt. Pandey vd., 2025) derlemesinden de yararlanılarak seçilen beş yöntemle karşılaştırılmıştır (Pandey vd., 2025, Bölüm 5.5):

- **SparT** (Xiong & Li, 2019): Java'ya özgü deyimsel uygulama kalıplarının eşleştirilmesine dayanır.
- **DPD** (Tsantalis vd., 2006): Grafik köşeleri arasındaki benzerlik puanlamasına dayanır.
- **DBF** (Bernardi vd., 2014): Alana özgü bir dil ile tanımlanan grafik eşleştirmesine dayanır. Makalede bu yöntem bazı yerlerde "DPF" olarak da anılmaktadır.
- **RaM** (Rasool & Mäder, 2014, akt. Pandey vd., 2025): Özellik türlerine dayalı, özelleştirilebilir bir tanıma yaklaşımıdır.
- **GEML** (Barbudo vd., 2021): Dilbilgisi tabanlı evrimsel makine öğrenmesiyle kural üretir.

Makalede bu yöntemlerin aynı deney düzeneğinde yeniden çalıştırıldığına ilişkin bir ifade yer almamaktadır. Karşılaştırma tablolarında bazı hücrelerin "N/A" olarak bırakılması da değerlerin ilgili çalışmalarda raporlanan sonuçlardan aktarıldığını düşündürmektedir. Bu nokta Bölüm 7'de eleştirel açıdan değerlendirilmektedir.

### 3.9. Deney ortamı ve yeniden üretilebilirlik

Deneyler Python ile PyTorch çerçevesi ve Transformers, Pandas, NumPy ve Scikit-learn kütüphaneleri kullanılarak yürütülmüştür. Ortam olarak Google Colab'ın ücretsiz sürümü kullanılmıştır. Ortamda 16 GB belleğe sahip NVIDIA Tesla T4 GPU ve 12 GB sistem belleği bulunmaktadır (Pandey vd., 2025, Bölüm 5.6). Makalede bu donanım "CPU" olarak da anılmaktadır. Ancak Tesla T4 bir GPU'dur ve bu ifade yazım hatası olarak değerlendirilmelidir.

Yazarlar, desen içeren ve içermeyen programları ve betikleri içeren bir yeniden üretim paketini GitHub üzerinde paylaşmıştır (Pandey vd., 2025, Veri Erişilebilirliği bölümü). Ücretsiz ve yaygın bir ortamın kullanılması ve paketin açık olması, çalışmanın tekrarlanabilirliğini destekleyen olumlu bir unsurdur.

### 3.10. Bölüm değerlendirmesi

Yöntem, yoğun kural tanımı gerektiren klasik yaklaşımlara kıyasla sade bir hat kurmaktadır: hazır bir modelden vektör al, az sayıda etiketli örnekle k-NN uygula. Bu sadelik, yaklaşımın farklı modellere kolayca uygulanabilmesini sağlamaktadır. Öte yandan veri kümesinin küçüklüğü (özellikle 9 Builder ve 10 Factory Method örneği), %80/%20 ayrımında test kümesine yalnızca birkaç pozitif örnek düşmesine yol açmaktadır. Bu durum, sonraki bölümde sunulan F1 değerlerinin yüksek standart sapmalarla birlikte okunmasını gerektirmektedir.

## 4. Bulguların ve Sonuçların Değerlendirilmesi

Bu bölümde makalenin 6. bölümünde (Sonuçlar) raporlanan bulgular araştırma sorularına göre ele alınmaktadır. Her alt bölümde önce makalenin verdiği sayısal sonuçlar aktarılmakta, ardından bu sonuçların ilgili araştırma sorusuna ne ölçüde yanıt verdiği tartışılmaktadır. Makaleden aktarılan veriler ile inceleme yazarının yorumları birbirinden ayrılmıştır. Yorumlar "**Değerlendirme**" başlığı altında verilmiştir.

Makale incelenirken metin, tablolar ve araştırma sorusu özet kutuları arasında bazı sayısal farklılıklar tespit edilmiştir. Bu farklılıklar ilgili yerlerde açıkça belirtilmiş ve toplu olarak Bölüm 4.6'da listelenmiştir.

### 4.1. Gömme vektörlerinin kümelenme yapısı

Sınıflandırma sonuçlarından önce yazarlar, modellerin ürettiği vektörlerin desenlere göre kendiliğinden ayrışıp ayrışmadığını incelemiştir. t-SNE görsellerine göre Code2Vec vektörleri belirgin kümeler oluşturmamaktadır. CodeBERT, CodeGPT, CodeT5 ve RoBERTa'da ise bazı desenler için görece belirgin gruplar gözlenmektedir (Pandey vd., 2025, Şekil 3).

**Tablo 4.** Modellerin kümeleme ölçütleri (Pandey vd., 2025, Tablo 5)

| Model | Silhouette skoru | Davies-Bouldin indeksi |
| --- | :---: | :---: |
| Code2Vec | −0,0479 | 3,1738 |
| CodeBERT | −0,11 | 6,83 |
| CodeGPT | −0,04 | 2,89 |
| CodeT5 | 0,05 | 2,6611 |
| RoBERTa | 0,0023 | 3,3818 |

Silhouette skorlarının tamamı sıfıra çok yakındır ve üç model için negatiftir. En iyi değer CodeT5'e (0,05), en kötü değer ise CodeBERT'e (−0,11) aittir. Davies-Bouldin indeksi de aynı sıralamayı desteklemektedir: CodeT5 en düşük (en iyi), CodeBERT en yüksek (en kötü) değeri almıştır (Pandey vd., 2025, Bölüm 6.1).

**Değerlendirme:** Bu sonuçlar, beş desenin vektör uzayında birbirinden açıkça ayrılan kümeler **oluşturmadığını** göstermektedir. Ancak bu durum sınıflandırma başarısıyla çelişmez. Kümeleme ölçütleri vektör uzayının bütününe bakar. k-NN ise yalnızca her örneğin en yakın üç komşusuna bakar ve her desen için ayrı bir ikili karar verir. Nitekim kümeleme açısından en zayıf görünen CodeBERT, F1 açısından en istikrarlı modeldir (bkz. Bölüm 4.2). Bu nedenle kümeleme ölçütleri ile F1 skorları aynı şeyi ölçen göstergeler gibi okunmamalıdır.

### 4.2. AS1: Hangi model en iyi performansı göstermektedir?

**Tablo 5.** Modellerin beş desen üzerindeki ortalama kesinlik, duyarlılık ve F1 değerleri (Pandey vd., 2025, Tablo 6 ve 7)

| Model | Ortalama kesinlik | Ortalama duyarlılık | Ortalama F1 |
| --- | :---: | :---: | :---: |
| Code2Vec | 0,68 | 0,72 | 0,70 |
| CodeBERT | 0,77 | 0,78 | 0,77 |
| CodeGPT | 0,79 | 0,79 | 0,79 |
| CodeT5 | 0,81 | 0,73 | 0,76 |
| **RoBERTa** | **0,92** | **0,89** | **0,91** |

Tablo 5'e göre RoBERTa üç ölçütte de en yüksek ortalamaya sahiptir. CodeGPT ikinci, CodeBERT üçüncü sıradadır. Makalenin özetinde verilen 0,91 (RoBERTa), 0,79 (CodeGPT) ve 0,77 (CodeBERT) değerleri bu tabloyla örtüşmektedir. CodeT5'in kesinliği yüksek (0,81) fakat duyarlılığı düşüktür (0,73). Bu durum, modelin "desen var" dediğinde çoğunlukla haklı olduğunu, ancak deseni içeren dosyaların önemli bir kısmını kaçırdığını göstermektedir. Code2Vec ise tüm ölçütlerde en düşük değerleri almıştır.

**RoBERTa'nın F1 değerine ilişkin raporlama farkı.** RoBERTa'nın ortalama F1 değeri makalenin özetinde, 6.1. bölümünde ve Tablo 7, 8 ve 12'sinde **0,91** olarak verilmektedir. Buna karşılık önceki yöntemlerle karşılaştırmanın yapıldığı 6.3. bölümün metninde aynı değer **0,90** olarak yazılmıştır. Bu bölümde değerin "Tablo 2'nin son satırında" gösterildiği belirtilmektedir. Oysa makalenin Tablo 2'si veri kümesini tanıtan tablodur ve bu atıf da bir yazım hatası olarak görünmektedir. İnceleme sırasında yapılan basit bir hesaplama farkın kaynağına ilişkin bir ipucu vermektedir. Makalenin Tablo 7'sindeki desen bazlı RoBERTa F1 değerlerinin aritmetik ortalaması yaklaşık 0,90'dır (0,92 + 1 + 0,82 + 0,86 + 0,91 = 4,51; 4,51 / 5 ≈ 0,90). Makalenin Tablo 8 ve 12'sindeki desen değerlerinin ortalaması ise yaklaşık 0,89'dur. Makale "ortalama" değerinin desen ortalamalarından mı yoksa tekrarlar üzerinden mi hesaplandığını açıklamamaktadır. Bu nedenle bu raporda RoBERTa için **makalenin ana bulgusu olarak 0,91** kullanılmakta, ancak 0,90 değerinin de makalede raporlandığı not edilmektedir.

**Değişkenlik.** En yüksek ortalama tek başına yeterli bir ölçüt değildir. Makalede her modelin desenler arasındaki F1 standart sapması da raporlanmıştır (Pandey vd., 2025, Tablo 6 ve 8).

**Tablo 6.** Modellerin desen bazında F1 skorları ve desenler arası standart sapma (Pandey vd., 2025, Tablo 8)

| Desen | Code2Vec | CodeBERT | CodeGPT | CodeT5 | RoBERTa | Desen ort. | Std. sapma |
| --- | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| Abstract Factory | 0,61 | 0,81 | 0,88 | 0,88 | 0,92 | 0,81 | 0,111 |
| Builder | 0,81 | 0,77 | 0,77 | 0,72 | 1,00 | 0,80 | 0,043 |
| Factory Method | 0,77 | 0,78 | 0,79 | 0,70 | 0,78 | 0,76 | 0,014 |
| Prototype | 0,67 | 0,78 | 0,87 | 0,85 | 0,84 | 0,80 | 0,032 |
| Singleton | 0,62 | 0,73 | 0,70 | 0,68 | 0,91 | 0,71 | 0,043 |
| **Model ort.** | 0,70 | 0,77 | 0,79 | 0,76 | 0,91 | – | – |
| **Std. sapma** | 0,081 | **0,025** | 0,066 | 0,082 | 0,074 | – | – |

Desenler arası en düşük standart sapma CodeBERT'e (0,025), en yüksek değer ise CodeT5'e (0,082) ve Code2Vec'e (0,081) aittir. Yazarlar bu nedenle CodeBERT'i "en güvenilir" model olarak nitelendirmektedir (Pandey vd., 2025, Bölüm 6.1). RoBERTa'nın tekrarlar arasındaki standart sapmaları da dikkat çekicidir. Makalenin Tablo 7'sinde RoBERTa'nın Builder için F1 değeri 1 ± 0,19, Factory Method için 0,82 ± 0,31 olarak verilmektedir. Yani ortalaması en yüksek model, deneyden deneye en fazla dalgalanan modellerden biridir.

**İstatistiksel anlamlılık.** Yazarlar modellerin F1 skorlarını t-testleriyle karşılaştırmış ve anlamlılık düzeyini α = 0,05 olarak belirlemiştir.

**Tablo 7.** Modellerin performansına ilişkin t-testi sonuçları (Pandey vd., 2025, Tablo 9)

| Model | t istatistiği | p değeri | Makaledeki sonuç |
| --- | :---: | :---: | --- |
| Code2Vec | 0,6809 | 0,5027 | Anlamlı fark yok |
| CodeBERT | 0,8969 | 0,3791 | Anlamlı fark yok |
| CodeGPT | −0,0519 | 0,9591 | Anlamlı fark yok |
| CodeT5 | 0,3118 | 0,7580 | Anlamlı fark yok |
| RoBERTa | −1,9610 | 0,0621 | Anlamlı fark yok |

Tüm p değerleri 0,05'in üzerindedir. Bu nedenle sıfır hipotezi reddedilememekte ve yazarlar modeller arasında istatistiksel olarak anlamlı bir fark bulunmadığı sonucuna varmaktadır. RoBERTa'nın p değeri (0,0621) eşiğe en yakın değerdir. Makale, kendi Tablo 9'undaki her satırda bir modelin tam olarak neyle karşılaştırıldığını açık biçimde belirtmemektedir. Bu belirsizlik Bölüm 7'de tartışılmaktadır.

**AS1'in yanıtı.** Makalenin bulgularına göre tanımlayıcı istatistikler açısından **en iyi model RoBERTa'dır** (ortalama F1 = 0,91). Ancak iki önemli kayıt vardır:

1. Modeller arasındaki farklar istatistiksel olarak anlamlı değildir. Yazarların ifadesiyle beş model istatistiksel açıdan "eşit derecede iyi" kabul edilmektedir (Pandey vd., 2025, Bölüm 7).
2. En iyi model seçimi, başarı ile istikrar arasındaki dengeye bağlıdır. RoBERTa en yüksek ortalamayı verirken CodeBERT desenler arasında en istikrarlı modeldir. Yazarların AS1 özetinde de model seçiminin kullanıcının bu iki özellik arasında yapacağı tercihe bağlı olabileceği belirtilmektedir.

**Değerlendirme:** "Anlamlı fark bulunamadı" ifadesi, "modeller aynı performansı gösteriyor" anlamına gelmez. Bu ifade yalnızca mevcut veriyle farkın rastlantıdan ayırt edilemediğini gösterir. Az sayıda desen (beş) ve az sayıda örnek üzerinde yapılan testlerin istatistiksel gücü düşük olabileceğinden, gerçek farklar da gözden kaçmış olabilir. RoBERTa'nın 0,0621'lik p değeri bu açıdan dikkatle yorumlanmalıdır.

### 4.3. AS2: Hangi desenler daha kolay tespit edilmektedir?

Bu soru, aynı sonuçlara desen açısından bakmaktadır. Tablo 6'nın son sütunu ve makaledeki kutu grafikleri (Şekil 4b) birlikte değerlendirildiğinde şu tablo ortaya çıkmaktadır (Pandey vd., 2025, Bölüm 6.2):

- **Factory Method** desenler arasında en düşük standart sapmaya sahiptir (0,014). Kutu grafiğindeki F1 aralığı da en dardır (0,77 ile 0,88 arası). Yazarlara göre bu desen modellerin çoğu tarafından farklı deney ayarlarında **tutarlı biçimde** tespit edilmektedir.
- **Prototype** ikinci en düşük standart sapmaya sahiptir (0,032). En fazla örneğe sahip desen olması (34 dosya) bu istikrarın bir nedeni olabilir.
- **Abstract Factory** en yüksek standart sapmayı göstermektedir (0,111). F1 aralığı 0,61 ile 0,92 arasındadır. Bu yüksek değişkenliğin büyük kısmı Code2Vec'in bu desendeki düşük başarısından (0,61) kaynaklanmaktadır.
- **Singleton** geniş bir aralığa (0,62 ile 0,91 arası) ve en düşük desen ortalamasına (0,71) sahiptir. Singleton genellikle "en basit" desen olarak kabul edilmesine rağmen modeller için en zor desenlerden biri olmuştur.

**Kolaylık iki farklı anlamda okunabilir.** Makalede "kolay tespit" kavramı iki farklı biçimde kullanılmaktadır. Bu durum makalenin farklı bölümlerinde farklı yanıtlar verilmesine yol açmaktadır:

**Tablo 8.** Makalenin farklı bölümlerinde AS2 için verilen yanıtlar

| Makaledeki yer | Verilen yanıt |
| --- | --- |
| Giriş bölümü (AS2 açıklaması) | Abstract Factory, Builder ve Prototype tüm modellerde yüksek F1 ile tespit edilmiştir. Builder ve Singleton yüksek, Factory Method en düşük değişkenliğe sahiptir. |
| Bölüm 6.2 (sonuçlar) | Factory Method en düşük, Abstract Factory en yüksek değişkenliğe sahiptir. Abstract Factory ve Singleton'ı doğru sınıflandırmak zordur. |
| AS2 özet kutusu | Builder, Abstract Factory ve Singleton %90'ın üzerinde F1 ile kolayca tespit edilmiştir. Factory Method ve Abstract Factory sırasıyla en yüksek ve en düşük değişkenliğe sahiptir. |
| Sonuç bölümü (Pandey vd., 2025, Bölüm 9) | Abstract Factory tutarlı biçimde tespit edilebilmektedir. Abstract Factory ve Singleton yüksek, Factory Method en düşük varyansa sahiptir. |

Bu tablodan iki tutarsızlık çıkmaktadır. Birincisi, AS2 özet kutusundaki "%90'ın üzerinde F1" ifadesi yalnızca RoBERTa'nın değerleri için geçerlidir. Örneğin Singleton'ın beş model üzerindeki ortalaması 0,71'dir. İkincisi, özet kutusu değişkenlik sıralamasını makalenin 6.2. bölümündeki tablo ve grafiğin tersi biçiminde vermektedir. Bu raporun Tablo 6'sında (makalede Tablo 8) verilen standart sapmalar Factory Method'un **en düşük**, Abstract Factory'nin **en yüksek** değişkenliğe sahip olduğunu açıkça göstermektedir.

**AS2'nin yanıtı.** Makalenin tablolarına dayanarak şu yanıt verilebilir: Desenlerin tespit kolaylığı "en yüksek F1" ve "en tutarlı F1" açısından farklı sonuç vermektedir. **En tutarlı tespit edilen desen Factory Method, ardından Prototype'tır.** **En yüksek tekil F1 değeri Builder desenindedir** (RoBERTa ile 1,00). Ancak bu değer yalnızca 9 örneğe dayanır ve ±0,19 standart sapmaya sahiptir. **En zor desenler ise Singleton** (en düşük ortalama) **ve Abstract Factory'dir** (en yüksek değişkenlik).

**Değerlendirme:** Singleton'ın düşük başarısı sezgiye aykırıdır, çünkü bu desenin özel kurucu ve statik örnek alanı gibi belirgin işaretleri vardır. Bölüm 4.5'te görüleceği gibi yazarların dosya düzeyindeki analizi buna bir açıklama sunmaktadır. Gerçek projelerdeki Singleton sınıfları çoğu zaman büyük ve çok sorumluluklu sınıflardır. Desene ait birkaç satır, binlerce satırlık bir dosyanın ortalama vektöründe kaybolabilmektedir.

### 4.4. AS2.1: Sonuçlar önceki yöntemlerle nasıl karşılaştırılmaktadır?

Yazarlar dil modeli tabanlı sonuçları SparT, DBF, RaM, DPD ve GEML yöntemleriyle karşılaştırmıştır. Kesinlik, duyarlılık ve F1 karşılaştırmaları makalenin Tablo 10, 11 ve 12'sinde ayrı ayrı verilmektedir.

**Tablo 9.** Desen bazında en iyi F1 değerleri: dil modelleri ile önceki yöntemlerin karşılaştırması (Pandey vd., 2025, Tablo 12)

| Desen | En iyi dil modeli (F1) | En iyi önceki yöntem (F1) | Önde olan yaklaşım |
| --- | --- | --- | --- |
| Abstract Factory | RoBERTa (0,92) | DBF (0,97) | Önceki yöntem |
| Builder | RoBERTa (1,00) | DBF (0,73) | **Dil modeli** |
| Factory Method | CodeGPT (0,79) | DBF (0,88); GEML (0,84) | Önceki yöntem |
| Prototype | CodeGPT (0,87) | SparT (0,89) | Önceki yöntem (küçük farkla) |
| Singleton | RoBERTa (0,91) | GEML (0,94) | Önceki yöntem (küçük farkla) |

Tablo 9'a göre dil modelleri beş desenden yalnızca birinde (Builder) en yüksek F1 değerine ulaşmıştır. Abstract Factory, Prototype ve Singleton desenlerinde ise ikinci sıradadır. Factory Method'da dil modellerinden hiçbiri ilk iki arasında yer almamaktadır. Kesinlik açısından DPD, Prototype ve Singleton için 1,00 değeri ile en iyi sonucu vermektedir. Duyarlılıkta da DPD aynı iki desende 1,00 değerine ulaşmaktadır (Pandey vd., 2025, Tablo 10 ve 11). Yazarlar kesinlik ve duyarlılık ayrı ayrı incelendiğinde dil modelleri lehine ya da aleyhine belirgin bir eğilim görülmediğini belirtmektedir (Pandey vd., 2025, Bölüm 6.3).

**Tablo 10.** Önceki yöntemler ile dil modeli tabanlı yöntemlerin eşleştirilmiş t-testi sonuçları (Pandey vd., 2025, Tablo 13)

| Ölçüt | t istatistiği | p değeri | Sonuç |
| --- | :---: | :---: | --- |
| Kesinlik | −0,306 | 0,771 | Anlamlı fark yok |
| Duyarlılık | 0,434 | 0,682 | Anlamlı fark yok |
| F1 skoru | −0,160 | 0,878 | Anlamlı fark yok |

Bu testte her desen için önceki yöntemlerin en iyi değeri ile dil modellerinin en iyi değeri eşleştirilmiştir. Üç ölçütte de p > 0,05 olduğundan yazarlar önceki yöntemlerle dil modelleri arasında anlamlı bir fark bulunmadığı sonucuna varmaktadır (Pandey vd., 2025, Bölüm 6.3).

**Makale içindeki tutarsızlık.** AS2.1'in özet kutusunda iki ifade makalenin geri kalanıyla çelişmektedir. Kutuda dil modellerinin "beş desenin ikisinde" daha yüksek F1 verdiği yazılmaktadır. Oysa hem makalenin Tablo 12'si hem de 6.3. bölümün metni bu sayıyı **bir** olarak vermektedir. Aynı kutu, istatistiksel analizin farkın "anlamlı" olduğunu gösterdiğini söylemektedir. Oysa makalenin Tablo 13'ü ve metin farkın **anlamlı olmadığını** açıkça raporlamaktadır. Ayrıca 6.3. bölümün metninde dil modellerinin "kalan dört desende" ikinci sırada olduğu yazılmaktadır. Ancak aynı bölümde Factory Method için dil modellerinin ilk ikiye giremediği de belirtilmektedir. Makalenin Tablo 12'sine göre doğru sayı üçtür. Bu raporda tablolar ve ayrıntılı metin esas alınmıştır.

**AS2.1'in yanıtı.** Dil modeli tabanlı yaklaşım, bu beş desen için önceki en iyi yöntemlerle **istatistiksel olarak ayırt edilemeyen** bir performans göstermektedir. Tanımlayıcı düzeyde ise önceki yöntemler beş desenin dördünde öndedir. Dil modelleri yalnızca Builder deseninde açık bir üstünlük sağlamaktadır. Yazarlar yaklaşımın asıl avantajını performanstan çok **uygulama kolaylığında** görmektedir: Desene özgü kurallara, kapsamlı etiketli veriye ve kodun derlenebilir olmasına gerek duyulmamaktadır (Pandey vd., 2025, Bölüm 1 ve 7).

**Hesaplama maliyeti.** Makale, karşılaştırmayı tamamlayan bir bilgi olarak hesaplama sürelerini de raporlamaktadır. RoBERTa, ince ayar süresi en kısa olan modeldir (desen başına yaklaşık 5 ile 7 saniye). CodeGPT ve CodeT5 ise bazı desenlerde 90 ile 106 saniyeye kadar çıkmaktadır (Pandey vd., 2025, Tablo 15). Görülmemiş bir örnek için tahmin süresi RoBERTa ve CodeT5'te bir saniyenin altında, CodeGPT'de ise 6,81 ile 9,37 saniye arasındadır (Pandey vd., 2025, Tablo 16). Yazarlar, Bernardi ve arkadaşlarının (2014) yöntemlerinde tespit sürelerinin yaklaşık 78 ile 1.402 saniye arasında olduğunu aktararak dil modeli yaklaşımının pratikte daha hızlı olabileceğini belirtmektedir (Pandey vd., 2025, Bölüm 6.5).

### 4.5. AS3 ve AS3.1: Sınıflandırma tutarlılığı ve etkileyen faktörler

AS3, toplam skorlar yerine **tek tek dosyalara** odaklanmaktadır. Yazarlar, farklı negatif örnek kümeleriyle yapılan tüm deneylerde her dosyanın beş model tarafından nasıl sınıflandırıldığını incelemiştir.

**Tablo 11.** Desen içeren dosyaların beş model genelinde sınıflandırma tutarlılığı (Pandey vd., 2025, Tablo 14)

| Desen | Toplam dosya | Her zaman doğru | Her zaman yanlış | Kısmen tutarlı doğru (≥ %80 doğru) | Kısmen tutarlı yanlış (≥ %80 yanlış) |
| --- | :---: | :---: | :---: | :---: | :---: |
| Abstract Factory | 16 | 5 | 0 | 9 | 1 |
| Builder | 9 | 0 | 0 | 7 | 2 |
| Factory Method | 10 | 2 | 2 | 6 | 0 |
| Prototype | 34 | 5 | 0 | 21 | 8 |
| Singleton | 24 | 3 | 1 | 10 | 10 |

Tablo 11'den çıkan başlıca sonuçlar şunlardır:

- **Builder** dosyalarının hiçbiri beş modelin tamamı tarafından her deneyde doğru sınıflandırılmamıştır. Ancak 9 dosyanın 7'si en az %80 oranında doğru sınıflandırılmıştır.
- **Abstract Factory** her zaman yanlış sınıflandırılan dosyası olmayan desenlerden biridir ve 16 dosyanın 14'ü ya her zaman ya da çoğunlukla doğru sınıflandırılmıştır.
- **Singleton**, tutarlılık açısından en sorunlu desendir. 24 dosyanın 11'i her zaman ya da çoğunlukla yanlış sınıflandırılmıştır (1 + 10). Yazarlar da Singleton örneklerinin yaklaşık yarısının tutarsız veya kısmen tutarsız sınıflandırıldığını belirtmektedir (Pandey vd., 2025, Bölüm 7).
- **Factory Method**'da 2 dosya her zaman doğru, 2 dosya her zaman yanlış sınıflandırılmıştır.

Makale metninde Abstract Factory için her zaman doğru sınıflandırılan dosya sayısı bir yerde "16'da 6" olarak verilmektedir. Makalenin Tablo 14'ü ve aynı bölümün ilerleyen kısmı ise bu sayıyı 5 olarak vermektedir (Abstract Factory (7) ile (11) arası). Bu raporda tablodaki değer esas alınmıştır.

**AS3.1: Tutarsızlığa yol açan faktörler.** Yazarlar her zaman doğru ya da her zaman yanlış sınıflandırılan dosyaları tek tek inceleyerek şu faktörleri belirlemiştir (Pandey vd., 2025, Bölüm 6.4 ve 7):

1. **Dosya boyutu:** Her zaman doğru sınıflandırılan dosyalar genellikle küçüktür. Örneğin Singleton (8) 54 satır, Abstract Factory örnekleri 80 ile 304 satır arasındadır. Her zaman yanlış sınıflandırılan Singleton (1) ise 1.226 satırlık bir dosyadır. Yazarlara göre büyük dosyalarda satır gömmelerinin ortalaması alınırken bağlamsal bilgi kaybolmaktadır.
2. **Uygulamanın standart kalıba uygunluğu:** Desenin ders kitabı biçimine ne kadar yakın uygulandığı belirleyicidir. Örneğin `createDefaultResponder()` gibi adlandırma kurallarını izleyen Factory Method dosyaları tutarlı biçimde tanınmıştır. QuickUML projesinden gelen ve nesne oluşturmayı basit kalıtımla yapan iki küçük Factory Method dosyası ise her zaman yanlış sınıflandırılmıştır.
3. **Anahtar sözcükler:** Dosyada desen adının geçmesi tanımayı kolaylaştırıyor görünmektedir. Her zaman doğru tanınan üç Singleton dosyasında "Singleton" sözcüğü üç ile sekiz kez geçmektedir. Prototype dosyalarında ise `clone` ve `copy` gibi terimler tutarlı biçimde kullanılmaktadır.
4. **Yapısal karmaşıklık:** Birden fazla sınıf, karmaşık kalıtım hiyerarşileri ve arayüzler içeren dosyalar modelleri yanıltabilmektedir.
5. **Anlamsal ve sözdizimsel bilgi ile uygulama bağlamı:** Yazarlar bu faktörlerin anlam, sözdizimi ve uygulama bağlamıyla birlikte etkili olduğunu belirtmektedir.

**AS3 ve AS3.1'in yanıtı.** Modellerin aynı örnekleri tutarlı biçimde sınıflandırıp sınıflandırmadığı **desen türüne bağlıdır**. Abstract Factory ve Prototype örnekleri büyük ölçüde tutarlı biçimde doğru sınıflandırılırken, Singleton örneklerinin yaklaşık yarısı tutarsız sonuç vermektedir. Tutarsızlığı açıklayan başlıca faktörler dosya boyutu, uygulama biçimi, anahtar sözcükler ve yapısal karmaşıklıktır.

**Değerlendirme:** Bu analiz makalenin en öğretici bölümlerinden biridir. Ancak bulgular, modellerin desenin **yapısını** mı yoksa **adlandırmasını** mı öğrendiği sorusunu da gündeme getirmektedir. Desen adının dosyada geçmesinin başarıyı artırması, modellerin bir kısmının yapısal ilişkilerden çok sözcük düzeyindeki ipuçlarına dayanıyor olabileceğini düşündürmektedir. Yazarlar da LLM'lerin "Singleton" anahtar sözcüklerinden yararlanmış olabileceğini kabul etmektedir (Pandey vd., 2025, Bölüm 6.4). Bu olasılık Bölüm 5'te NDP açısından, Bölüm 7'de ise genellenebilirlik açısından ele alınmaktadır. Ayrıca faktör analizi az sayıda dosyanın nitel incelemesine dayanmaktadır ve bu faktörlerin etkisi istatistiksel olarak sınanmamıştır.

### 4.6. Makaledeki raporlama tutarsızlıklarının özeti

İnceleme sırasında makalenin metni, tabloları ve özet kutuları arasında aşağıdaki farklılıklar tespit edilmiştir. Bu farklılıkların çoğu ana sonucu (RoBERTa'nın en yüksek ortalamaya sahip olması ve farkların anlamlı olmaması) değiştirmemektedir. Ancak bir akademik incelemede belirtilmeleri gerekir.

**Tablo 12.** Makalede tespit edilen raporlama farklılıkları

Bu tablodaki bölüm ve tablo numaralarının tamamı makaleye aittir.

| Konu | Bir yerde | Başka bir yerde |
| --- | --- | --- |
| RoBERTa ortalama F1 | 0,91 (Özet, Bölüm 6.1, Tablo 7, 8, 12) | 0,90 (Pandey vd., 2025, Bölüm 6.3 metni) |
| CodeGPT ortalama F1 | 0,79 (Özet, Tablo 7, 8) | 0,77 (Pandey vd., 2025, Bölüm 9, Sonuç) |
| RoBERTa Factory Method F1 | 0,82 (Tablo 7) | 0,78 (Tablo 8 ve 12) |
| CodeGPT Singleton F1 | 0,70 (Tablo 7 ve 8) | 0,64 (Tablo 12) |
| CodeT5'in en iyi ve en kötü deseni | Prototype 0,83 ve Singleton 0,68 (Pandey vd., 2025, Bölüm 6.1 metni) | Abstract Factory 0,88 en yüksek değer (Tablo 7 ve 8) |
| CodeGPT standart sapması | 0,66 (Pandey vd., 2025, Bölüm 6.1 metni) | 0,066 (Tablo 8) |
| Değişkenlik sıralaması | Factory Method en düşük, Abstract Factory en yüksek (Pandey vd., 2025, Bölüm 6.2, Tablo 8) | Tersi (AS2 özet kutusu) |
| Önceki yöntemlerden üstün olunan desen sayısı | 1 (Pandey vd., 2025, Bölüm 6.3, Tablo 12) | 2 (AS2.1 özet kutusu) |
| Önceki yöntemlerle farkın anlamlılığı | Anlamlı değil (Tablo 13) | Anlamlı (AS2.1 özet kutusu) |
| Her zaman doğru sınıflandırılan Abstract Factory dosyası | 5 (Tablo 14) | 6 (Pandey vd., 2025, Bölüm 6.4 metni) |
| Deney tekrar sayısı | 10 (Pandey vd., 2025, Bölüm 5.6) | 5 (aynı paragraf) |

### 4.7. Bölüm değerlendirmesi

Makalenin bulguları toplu olarak değerlendirildiğinde, kod gömme vektörleri ile k-NN'nin birleştirilmesinin yaratımsal desenleri tanımada **umut verici fakat kesin olmayan** sonuçlar verdiği görülmektedir. RoBERTa'nın en yüksek ortalamaya ulaşması dikkat çekicidir. Ancak modeller arasında ve dil modelleri ile önceki yöntemler arasında istatistiksel olarak anlamlı bir fark bulunamamıştır. Bu nedenle çalışmanın en güçlü iddiası "dil modelleri önceki yöntemlerden daha iyidir" değil, **"dil modelleri desene özgü kural yazmadan önceki yöntemlerle karşılaştırılabilir sonuçlar verebilmektedir"** biçiminde özetlenebilir. Dosya düzeyindeki analiz ise modellerin başarısının dosya boyutu, adlandırma ve uygulama biçimi gibi faktörlere duyarlı olduğunu göstermektedir.

## 5. Makaledeki Fikirlerin Nesneye Dayalı Programlama Konseptiyle İlişkisi

İncelenen makale bir yapay zekâ çalışması gibi görünse de, araştırmanın nesnesi doğrudan nesneye dayalı programlamanın (NDP) ürünü olan tasarım desenleridir. Bu bölümde önce tasarım desenlerinin NDP ilkeleriyle bağı açıklanmakta, ardından makalede incelenen beş desen NDP açısından ele alınmakta ve makalenin bulguları bu çerçevede yorumlanmaktadır. Desenlerin tanımları Gamma ve arkadaşlarının (1995) kataloğuna dayanmaktadır. Kod örnekleri inceleme yazarı tarafından açıklama amacıyla hazırlanmıştır ve makaleden alınmamıştır.

### 5.1. Tasarım desenleri ve NDP'nin temel ilkeleri

Gang of Four kataloğundaki desenler, NDP'nin dört temel ilkesi üzerine kuruludur:

- **Kapsülleme (*encapsulation*):** Bir nesnenin iç durumunun ve oluşturulma ayrıntılarının dışarıdan gizlenmesidir. Örneğin Singleton, kurucusunu `private` yaparak nesne oluşturmayı sınıfın içine kapatır.
- **Soyutlama (*abstraction*):** İstemcinin somut sınıflar yerine arayüzlere ve soyut sınıflara bağımlı olmasıdır. Abstract Factory ve Factory Method bu ilkenin doğrudan uygulamalarıdır.
- **Kalıtım (*inheritance*):** Alt sınıfların üst sınıfın davranışını devralıp özelleştirmesidir. Factory Method'da hangi nesnenin oluşturulacağına alt sınıflar karar verir.
- **Çok biçimlilik (*polymorphism*):** Aynı arayüz üzerinden farklı somut nesnelerle çalışılabilmesidir. Prototype'ta istemci, nesnenin somut türünü bilmeden `clone()` çağrısıyla kopyasını alabilir.

Makalede incelenen beş desenin tamamı **yaratımsal** (*creational*) desenlerdir. Yaratımsal desenlerin ortak amacı, `new` anahtar sözcüğüyle doğrudan nesne oluşturmanın yarattığı sıkı bağımlılığı azaltmaktır. Başka bir ifadeyle bu desenler, "hangi nesnenin, ne zaman ve nasıl oluşturulacağı" sorumluluğunu kapsüllemeye yöneliktir. Makalenin yaratımsal desenlerle sınırlandırılması (Pandey vd., 2025, Bölüm 5.3), çalışmayı NDP'nin özellikle nesne oluşturma boyutuna odaklamaktadır.

### 5.2. İncelenen desenlerin NDP açısından karşılaştırılması

**Tablo 13.** Makalede incelenen desenlerin NDP ilkeleri, koddaki ayırt edici işaretleri ve makaledeki tanınma başarısı

| Desen | Amacı | Öne çıkan NDP ilkeleri | Koddaki tipik işaretler | Beş modelin ortalama F1 değeri* |
| --- | --- | --- | --- | :---: |
| Singleton | Bir sınıfın tek bir örneğinin olmasını ve bu örneğe tek bir erişim noktası sağlanmasını güvence altına almak | Kapsülleme | `private` kurucu, `private static` örnek alanı, `getInstance()` benzeri statik yöntem | 0,71 |
| Builder | Karmaşık bir nesnenin oluşturulma adımlarını nesnenin temsilinden ayırmak | Kapsülleme, sorumlulukların ayrılması | Adım adım değer atayan yöntemler, `build()` yöntemi, iç içe sınıflar | 0,80 |
| Prototype | Yeni nesneleri var olan bir nesneyi kopyalayarak oluşturmak | Çok biçimlilik | `clone()` veya `copy()` yöntemi, `Cloneable` arayüzü | 0,80 |
| Factory Method | Hangi sınıfın örnekleneceği kararını alt sınıflara bırakmak | Kalıtım, çok biçimlilik, soyutlama | Soyut `create...()` yöntemi, bu yöntemi geçersiz kılan (*override*) alt sınıflar | 0,76 |
| Abstract Factory | Birbiriyle ilişkili nesne ailelerini somut sınıflarını belirtmeden oluşturmak | Soyutlama, çok biçimlilik | Fabrika arayüzü, birden fazla `create...()` yöntemi, somut fabrika sınıfları | 0,81 |

\* Ortalama F1 değerleri makalenin Tablo 8'inden alınmıştır (bkz. bu raporun Tablo 6'sı). Diğer sütunlar Gamma ve arkadaşlarının (1995) desen tanımlarına dayanarak inceleme yazarı tarafından hazırlanmıştır.

Tablo 13 ilginç bir karşıtlık ortaya koymaktadır. Koddaki işaretleri en belirgin ve en standart olan Singleton, beş model genelinde en düşük ortalama F1 değerini almıştır. Soyutlama düzeyi en yüksek desenlerden biri olan Abstract Factory ise en yüksek ortalamaya sahiptir. Bu karşıtlık Bölüm 5.4'te tartışılmaktadır.

### 5.3. Örnek kodlarla desenlerin yapısı

**Kod 1.** Singleton deseninin standart Java uygulaması

```java
public class Configuration {
    // Kapsülleme: tek örnek sınıfın içinde gizlenir
    private static Configuration instance;

    // Kapsülleme: dışarıdan "new Configuration()" yazılamaz
    private Configuration() { }

    // Tek erişim noktası
    public static Configuration getInstance() {
        if (instance == null) {
            instance = new Configuration();
        }
        return instance;
    }
}
```

Kod 1'deki desen yalnızca üç satırlık bir yapı ile tanımlanmaktadır: `private` kurucu, `private static` alan ve statik erişim yöntemi. Makalenin dosya düzeyindeki analizinde her zaman doğru tanınan Singleton dosyalarının da 54 ile 293 satır arasında olduğu ve bu yapıyı açıkça içerdiği belirtilmektedir (Pandey vd., 2025, Bölüm 6.4). 1.226 satırlık bir sınıfta ise aynı üç satır dosyanın çok küçük bir parçası olarak kalmaktadır.

**Kod 2.** Factory Method deseninin standart Java uygulaması

```java
// Soyutlama: istemci yalnızca Document arayüzünü bilir
interface Document { void open(); }

class PdfDocument implements Document {
    public void open() { System.out.println("PDF açıldı"); }
}

abstract class Application {
    // Factory Method: hangi nesnenin oluşturulacağına alt sınıf karar verir
    protected abstract Document createDocument();

    public void newDocument() {
        Document doc = createDocument();   // çok biçimlilik
        doc.open();
    }
}

// Kalıtım: alt sınıf, oluşturma kararını özelleştirir
class PdfApplication extends Application {
    @Override
    protected Document createDocument() { return new PdfDocument(); }
}
```

Kod 2'deki desen, tek bir sınıfta değil **birden fazla sınıfın birlikte oynadığı rollerde** ortaya çıkmaktadır: bir ürün arayüzü, somut bir ürün, soyut bir oluşturucu ve somut bir oluşturucu. Bu yapı NDP'de kalıtım ve çok biçimliliğin birlikte kullanılmasının tipik bir örneğidir. Ancak makaledeki yaklaşım her dosyayı tek başına sınıflandırmaktadır (bkz. Bölüm 3.3). Dolayısıyla Kod 2'deki sınıflar farklı dosyalarda bulunduğunda, desenin anlamını veren sınıflar arası ilişki modele bütün olarak sunulmamaktadır.

### 5.4. Makalenin bulgularının NDP açısından yorumlanması

**İnceleme yazarının değerlendirmesi:** Makalenin bulguları NDP açısından okunduğunda üç önemli sonuç ortaya çıkmaktadır.

**1. Modeller desenin adlandırmasına ve yerel yapısına duyarlıdır.** Makalenin AS3.1 analizine göre her zaman doğru tanınan dosyalarda `createDefaultResponder()` gibi Factory Method adlandırma kuralları, "Singleton" sözcüğü veya `clone` ve `copy` gibi Prototype terimleri bulunmaktadır (Pandey vd., 2025, Bölüm 6.4). QuickUML projesinden gelen ve nesne oluşturmayı yalnızca basit kalıtımla yapan iki Factory Method dosyası ise her zaman yanlış sınıflandırılmıştır. Bu bulgu, modellerin bir deseni NDP'deki **rol ilişkileri** üzerinden değil, büyük ölçüde **dosya içindeki adlandırma ve yerel yapı** üzerinden tanıdığını düşündürmektedir.

**2. Singleton ile Abstract Factory arasındaki karşıtlık bu durumla açıklanabilir.** Singleton'ın yapısı küçüktür ve gerçek projelerde genellikle büyük, çok sorumluluklu bir sınıfın içine gömülür. Makaledeki 1.226 satırlık `EditorActionManager` örneği bu durumu göstermektedir. Abstract Factory ise genellikle yalnızca fabrika arayüzünü ve `create...()` yöntemlerini içeren küçük ve odaklı dosyalarda yer alır. Makalede her zaman doğru tanınan beş Abstract Factory dosyasının 80 ile 304 satır arasında olduğu ve `DatabaseSpecificationFactory` gibi açıklayıcı adlar taşıdığı belirtilmektedir (Pandey vd., 2025, Bölüm 6.4). Dolayısıyla tanıma başarısı desenin soyutlama düzeyinden çok, desenin dosyada **ne kadar baskın ve ne kadar açık adlandırılmış** olduğuyla ilişkili görünmektedir.

**3. Dosya düzeyinde sınıflandırma, NDP'nin ilişkisel doğasını tam olarak yakalayamaz.** NDP'de bir tasarım deseni, sınıfların kalıtım, birleştirme (*composition*) ve bağımlılık ilişkileriyle tanımlanır. Tsantalis ve arkadaşlarının (2006) grafik tabanlı yöntemi bu ilişkileri doğrudan modellemektedir (bkz. Bölüm 6.2). İncelenen makaledeki gömme vektörü yaklaşımı ise her dosyayı bir metin parçası gibi ele almaktadır. Bu, yaklaşımın kurulum kolaylığının bedelidir. Davranışsal desenler gibi ilişkilerin daha belirleyici olduğu desenlerde bu sınırlılığın daha belirgin hâle gelmesi beklenebilir.

### 5.5. SOLID ilkeleriyle bağlantı

**İnceleme yazarının değerlendirmesi:** Makale SOLID ilkelerini doğrudan ele almamaktadır. Ancak incelenen desenler bu ilkelerle yakından ilişkilidir:

- **Açık/Kapalı İlkesi (*Open/Closed*):** Factory Method ve Abstract Factory, yeni ürün türlerinin mevcut istemci kodunu değiştirmeden yeni alt sınıflarla eklenmesini sağlar.
- **Bağımlılığın Tersine Çevrilmesi İlkesi (*Dependency Inversion*):** Abstract Factory'de istemci somut sınıflara değil fabrika ve ürün arayüzlerine bağımlıdır.
- **Tek Sorumluluk İlkesi (*Single Responsibility*):** Builder, karmaşık bir nesnenin oluşturulma sorumluluğunu nesnenin kendisinden ayırır. Singleton ise bir sınıfa hem kendi işini hem de kendi örnek sayısını denetleme sorumluluğu yüklediği için bu ilkeyle gerilim içinde olduğu sıkça tartışılan bir desendir.

Bu bağlantı makalenin bulgularıyla da ilişkilendirilebilir. Makalede tanınması en zor desen olan Singleton'ın, büyük ve çok sorumluluklu sınıfların içine gömülü olduğu durumlarda yanlış sınıflandırıldığı görülmektedir. Tek Sorumluluk İlkesi'ne uygun, küçük ve odaklı sınıflar ise hem insanlar hem de otomatik araçlar tarafından daha kolay anlaşılmaktadır.

### 5.6. NDP eğitimi ve uygulaması açısından çıkarımlar

**İnceleme yazarının değerlendirmesi:** Makalenin bulgularından NDP uygulamasına yönelik şu çıkarımlar yapılabilir:

1. **Desenlerin açık adlandırılması anlaşılırlığı artırır.** Makalenin bulguları, desenin standart adlandırma kurallarıyla (örneğin `createX()`, `getInstance()`, `clone()`) uygulanmasının otomatik araçların da işini kolaylaştırdığını göstermektedir. Makalenin girişinde de desenlerin belgelenmesinin iletişimi ve bakımı iyileştirdiği vurgulanmaktadır (Pandey vd., 2025, Bölüm 1).
2. **Küçük ve odaklı sınıflar desenleri görünür kılar.** Desenin büyük bir sınıfın içinde kaybolması hem okuyucu hem de araç için tanımayı zorlaştırmaktadır.
3. **Otomatik desen tanıma, NDP kod incelemesine destek olabilir.** Yazarların önerdiği gibi bu tür bir aracın geliştirme ortamına (IDE) eklenmesi (Pandey vd., 2025, Bölüm 7), belgelenmemiş desenlerin bulunmasına ve eski kodun yeniden düzenlenmesine (*refactoring*) yardımcı olabilir. Ancak mevcut başarı düzeyi ve açıklanabilirlik eksikliği, bu tür bir aracın geliştiricinin yerini almaktan çok ona öneri sunan bir yardımcı olarak kullanılmasını gerektirmektedir.

### 5.7. Bölüm değerlendirmesi

Makale, NDP'nin en bilinen ürünlerinden biri olan GoF yaratımsal desenlerini otomatik olarak tanımaya çalışmaktadır. Bu nedenle çalışmanın konusu doğrudan NDP ile ilişkilidir. Makalenin bulguları, dil modellerinin desenleri büyük ölçüde dosya içindeki adlandırma ve yerel yapı üzerinden tanıdığını, NDP'nin özünü oluşturan sınıflar arası rol ilişkilerini ise dolaylı olarak yakalayabildiğini düşündürmektedir. Bu sonuç, desenlerin standart biçimde ve açık adlandırmalarla uygulanmasının NDP'deki önemini de yeniden göstermektedir.

## 6. Literatür ve Alanın Gelişimi

Bu bölümde, incelenen makalenin dayandığı tasarım deseni tanıma (DPR) literatürü kronolojik ve yöntemsel açıdan ele alınmaktadır. Ders yönergesinde istenen en az üç temel kaynak olarak ana makalenin kaynakçasından şu çalışmalar seçilmiştir:

1. **Tsantalis ve arkadaşları (2006):** Grafik ve benzerlik puanlamasına dayalı yaklaşım (DPD).
2. **Barbudo ve arkadaşları (2021):** Dilbilgisi tabanlı evrimsel makine öğrenmesi yaklaşımı (GEML).
3. **Chand ve arkadaşları (2023):** Kelime tabanlı ve AST tabanlı kod temsillerinin karşılaştırıldığı, ana makalenin doğrudan öncülü olan çalışma.

Bu üç temel kaynağın yanında alanın gelişimini tamamlamak için Zanoni ve arkadaşlarının (2015) makine öğrenmesi çalışmasına ve kod temsili modellerine (Alon vd., 2019; Feng vd., 2020) de kısaca değinilmektedir. Tüm kaynakların künyeleri ana makalenin kaynakçasıyla karşılaştırılmış ve DOI kayıtları üzerinden doğrulanmıştır.

Bölümün amacı kaynakları tek tek özetlemek değil, yöntemlerin hangi sorunu çözmeye çalıştığını, neyi varsaydığını ve hangi sınırlılığı bir sonraki yaklaşıma devrettiğini göstermektir.

### 6.1. Başlangıç noktası: Tasarım desenleri ve tanıma problemi

Tasarım desenleri, Gamma ve arkadaşlarının (1995) "Gang of Four" kataloğuyla nesne yönelimli yazılım geliştirmede ortak bir dil hâline gelmiştir. Katalogdaki 23 desen yaratımsal, yapısal ve davranışsal olmak üzere üç gruba ayrılmaktadır. Bir desenin kodda nasıl uygulandığı ise geliştiriciden geliştiriciye değişebilir. Aynı Singleton deseni tembel (*lazy*) ya da erken (*eager*) başlatmayla, iş parçacığı güvenli ya da güvensiz biçimde yazılabilir.

Tasarım deseni tanıma problemi bu çeşitlilikten doğar. Desenler çoğu zaman belgelenmemiştir ve büyük kod tabanlarında elle aranmaları zaman alır. Otomatik tanıma, kodun anlaşılmasını ve bakımını kolaylaştırmayı amaçlar (Pandey vd., 2025, Bölüm 1). Alandaki temel zorluk, **desenin soyut tanımı ile kodda aldığı somut biçimler arasındaki boşluğu** kapatmaktır. Aşağıda ele alınan yaklaşımlar bu boşluğu farklı yollarla kapatmaya çalışmaktadır.

### 6.2. Birinci dönem: Yapısal ve grafik tabanlı yaklaşımlar (Tsantalis vd., 2006)

**Çalışmanın özü.** Tsantalis ve arkadaşları (2006), tasarım deseni tespitini bir **grafik benzerliği problemi** olarak ele almıştır. Hem incelenen sistem hem de aranan desen, sınıflar arasındaki ilişkileri (kalıtım, ilişkilendirme, soyut sınıf olma, nesne oluşturma gibi) gösteren matrislerle temsil edilmektedir. Ardından grafik köşeleri arasındaki benzerlik puanlaması kullanılarak sistemdeki hangi sınıfların desendeki hangi rollere karşılık geldiği hesaplanmaktadır. Bu yaklaşımın önemli bir özelliği, desenin tam olarak ders kitabındaki biçimiyle uygulanmadığı, değiştirilmiş örnekleri de belirli ölçüde yakalayabilmesidir.

**Ana makaledeki yeri.** Pandey ve arkadaşları (2025, Bölüm 2.1) bu çalışmanın P-MARt'tan üç projeyle Singleton, Factory Method ve Prototype desenleri üzerinde değerlendirildiğini ve Java projelerinde %95,9 F1 skoruna ulaştığını aktarmaktadır. Yazarlara göre yöntem birçok desen için %100 duyarlılık sağlamakta, ancak kapsamlı bir ön işleme gerektirmektedir (Pandey vd., 2025, Bölüm 1). Karşılaştırma tablolarında DPD, Prototype ve Singleton desenlerinde 1,00 kesinlik ve 1,00 duyarlılık ile en iyi sonucu veren yöntemdir (Pandey vd., 2025, Tablo 10 ve 11).

**Bıraktığı sınırlılık.** Grafik tabanlı yaklaşım, programın yapısının eksiksiz biçimde çıkarılabilmesine dayanır. Bu da genellikle kodun ayrıştırılabilir, çoğu durumda derlenebilir olmasını ve her desen için yapısal bir tanımın elle hazırlanmasını gerektirir. Pandey ve arkadaşları (2025) tam da bu noktayı hedef almaktadır: Sürekli entegrasyon süreçlerinde derlenemeyen kod parçalarından AST çıkarmak güçtür.

### 6.3. İkinci dönem: Metrik ve makine öğrenmesi tabanlı yaklaşımlar

Kural ve grafik tabanlı yöntemlerin katılığı, araştırmacıları desen örneklerinden **öğrenen** sistemlere yöneltmiştir. Zanoni ve arkadaşları (2015) bu dönemin temsilcilerinden biridir. Ana makalenin aktarımına göre çalışma, MARPLE-DPD aracında grafik eşleştirmeyi makine öğrenmesiyle birleştirmiş, beş desen ve on açık kaynak proje üzerinde on yedi sınıflandırıcı denemiş ve Singleton için 0 ile 0,91 arasında değişen F1 değerleri elde etmiştir (Pandey vd., 2025, Bölüm 2.1).

Bu yaklaşımlar desene özgü kuralları bir ölçüde veriden öğrenmektedir. Ancak çoğunlukla elle tanımlanmış kaynak kod metriklerine ve yeterli miktarda etiketli eğitim verisine ihtiyaç duyarlar (Pandey vd., 2025, Bölüm 1). Sonuçların sınıflandırıcıya göre bu kadar geniş bir aralıkta değişmesi, bu dönemin yöntemlerinin hassasiyetini de göstermektedir.

### 6.4. Üçüncü dönem: Açıklanabilir kural öğrenimi (Barbudo vd., 2021)

**Çalışmanın özü.** Barbudo ve arkadaşları (2021), GEML adını verdikleri **dilbilgisi tabanlı evrimsel makine öğrenmesi** yaklaşımını önermiştir. Bu yaklaşımda evrimsel bir algoritma, yazılımın çeşitli özelliklerinden yararlanarak desenleri tanımlayan kuralları üretmektedir. Üretilen kurallar daha sonra kural tabanlı bir sınıflandırıcıda kullanılmaktadır (Pandey vd., 2025, Bölüm 2.1). Böylece kurallar insan tarafından yazılmamakta, veriden öğrenilmektedir. Bununla birlikte kurallar okunabilir biçimde kalmaktadır.

**Ana makaledeki yeri.** GEML, P-MARt'taki Java programlarında yaygın 15 desen üzerinde 0,56 ile 1 arasında F1 skorlarına ulaşmıştır. Pandey ve arkadaşları (2025) desen seçiminde kısmen bu çalışmadan esinlendiklerini belirtmektedir. Karşılaştırma tablolarında GEML, Singleton (0,94) ve Factory Method (0,84) desenlerinde en yüksek iki F1 değeri arasında yer almaktadır (Pandey vd., 2025, Tablo 12).

**Bıraktığı sınırlılık ve devraldığı güç.** GEML'in en önemli üstünlüğü **açıklanabilirliktir**. Ürettiği kurallar bir sınıflandırma kararının gerekçesini kullanıcıya gösterebilmektedir. Pandey ve arkadaşları (2025, Bölüm 7) da kendi yaklaşımlarının bu özelliği taşımadığını açıkça kabul etmektedir. Öte yandan GEML de etiketli veriye ve yazılımın yapısal özelliklerinin çıkarılmasına dayanmaktadır.

### 6.5. Dördüncü dönem: Kod temsilleri ve ön eğitimli dil modelleri

2010'ların ikinci yarısında doğal dil işlemedeki gelişmeler kaynak koda taşınmıştır. Bu dönemin iki önemli aşaması vardır:

- **Yapı bilgisi taşıyan temsiller:** Alon ve arkadaşları (2019), kodu AST üzerindeki yollar aracılığıyla sabit uzunlukta bir vektöre dönüştüren code2vec modelini önermiştir. Bu model, kod parçalarını metin olarak değil yapısal yollar üzerinden temsil etmektedir.
- **Dönüştürücü (Transformer) tabanlı modeller:** Feng ve arkadaşları (2020) tarafından geliştirilen CodeBERT, doğal dil ve programlama dilleri üzerinde birlikte ön eğitilmiş bir kodlayıcıdır. Bu modeli CodeGPT ve CodeT5 (Wang vd., 2021) gibi farklı mimarilere sahip modeller izlemiştir.

Bu modellerin DPR açısından önemi, desene özgü özellikleri elle tanımlama gereğini azaltmalarıdır. Model, kodu genel amaçlı bir vektöre dönüştürmekte, desen bilgisi bu vektörden çıkarılmaya çalışılmaktadır.

### 6.6. Beşinci dönem: Dil modelleriyle tasarım deseni tanıma (Chand vd., 2023 ve sonrası)

Dil modellerinin DPR'de kullanılması oldukça yenidir. Parthasarathy ve arkadaşları (2022, akt. Pandey vd., 2025), C++ ile yazılmış endüstriyel denetleyici-işleyici desenlerinde ön eğitimli bir modelle 0,473 ile 0,85 arasında F1 değerleri elde etmiştir. Aynı araştırma grubunun 2023 ve 2024 çalışmaları da otomotiv alanındaki C++ kodları ve küçük Singleton örnekleri üzerinde yapılmıştır (Pandey vd., 2025, Bölüm 2.1).

**Chand ve arkadaşları (2023): Doğrudan öncül.** Bu çalışma, incelenen makalenin doğrudan öncülüdür ve iki makalenin yazar kadrosu büyük ölçüde aynıdır. Chand ve arkadaşları (2023), kelime tabanlı bir model olan Word2Vec ile AST tabanlı bir model olan Code2Vec'i iki otomotiv kod tabanında (AndroidAuto ve GENIVI) ön eğitime tabi tutmuştur. Ardından modeller k-means kümeleme ile Singleton, Prototype ve Builder desenlerini içeren küçük açık kaynak örnekler üzerinde değerlendirilmiştir. Code2Vec ortalama 0,78 F1 skoruyla Word2Vec'i (0,69) geride bırakmıştır (Pandey vd., 2025, Bölüm 1 ve 3.2).

**2025 makalesi bu çalışmayı dört yönden genişletmektedir:**

1. **Model yelpazesi:** İki modelden beş modele geçilmiş, dönüştürücü tabanlı modeller (CodeBERT, CodeGPT, CodeT5, RoBERTa) eklenmiştir.
2. **Desen kapsamı:** Üç desenden beş yaratımsal desene geçilmiştir.
3. **Öğrenme yöntemi:** Gözetimsiz k-means kümelemesi yerine etiketli örneklere dayanan gözetimli k-NN sınıflandırması kullanılmıştır.
4. **Ön eğitim varsayımı:** Önceki çalışmada alana özgü ön eğitim yapılırken, yeni çalışmada dört model ek ön eğitim olmadan kullanılmıştır. Böylece "ek ön eğitim olmadan da yeterli sonuç alınabilir mi?" sorusu doğrudan sınanmıştır.

### 6.7. Yaklaşımların karşılaştırmalı değerlendirmesi

**Tablo 14.** Tasarım deseni tanıma yaklaşımlarının karşılaştırılması (temel kaynaklar ve Pandey vd., 2025'teki aktarımlardan derlenmiştir)

| Ölçüt | Tsantalis vd. (2006), DPD | Barbudo vd. (2021), GEML | Chand vd. (2023) | Pandey vd. (2025) |
| --- | --- | --- | --- | --- |
| Temel fikir | Grafik köşeleri arasında benzerlik puanlaması | Evrimsel algoritmayla kural öğrenme | Kod gömme vektörleri + kümeleme | Kod gömme vektörleri + k-NN |
| Desen bilgisinin kaynağı | Elle tanımlanan yapısal desen tanımları | Veriden öğrenilen, okunabilir kurallar | Alana özgü ön eğitimli model | Hazır ön eğitimli modeller + az sayıda etiketli örnek |
| Kodun derlenmesi / tam ayrıştırma ihtiyacı | Var (yapı çıkarımı) | Var (yazılım özellikleri) | Code2Vec için AST gerekir | Dönüştürücü modellerde gerekmez |
| Etiketli veri ihtiyacı | Düşük | Yüksek | Düşük (kümeleme) | Düşük-orta (k-NN için örnekler) |
| Açıklanabilirlik | Yüksek (rol eşleşmeleri) | Yüksek (kurallar) | Düşük | Düşük (yalnızca en yakın örnekler gösterilebilir) |
| Desen kapsamı | Farklı türlerden birçok GoF deseni | 15 desen | 3 desen | 5 yaratımsal desen |

Tablo 14'teki "Desen kapsamı" satırında DPD için verilen bilgi, Tsantalis ve arkadaşlarının (2006) çalışmasının genel kapsamını yansıtmaktadır. Ana makaledeki karşılaştırmada bu yöntemin yalnızca bazı desenlerdeki sonuçları kullanılmıştır.

Tablo 14, alanın gelişiminde iki eğilimin birbirine zıt yönde ilerlediğini göstermektedir:

- **Kurulum maliyeti azalmaktadır.** Elle yazılan yapısal tanımlardan öğrenilen kurallara, oradan da hazır modellerin ürettiği genel amaçlı vektörlere geçildikçe, yeni bir desen için gereken uzman emeği azalmaktadır.
- **Açıklanabilirlik azalmaktadır.** DPD hangi sınıfın hangi role karşılık geldiğini, GEML ise hangi kuralın sağlandığını gösterebilirken, gömme vektörü tabanlı yaklaşımlar bir kararın gerekçesini ancak dolaylı olarak, en yakın örnekleri göstererek sunabilmektedir.

### 6.8. Ana makalenin literatüre katkısı

Literatür bağlamında değerlendirildiğinde Pandey ve arkadaşlarının (2025) katkısı üç noktada toplanmaktadır:

1. **Sistematik model karşılaştırması:** Çalışma, farklı mimarilere (AST tabanlı, kodlayıcı, çözücü, kodlayıcı-çözücü ve genel doğal dil modeli) sahip beş modeli aynı veri kümesi ve aynı sınıflandırıcıyla karşılaştırmaktadır. Bu sayede model seçiminin DPR başarısını ne ölçüde etkilediği görülebilmektedir.
2. **Literatürle karşılaştırılabilirlik:** P-MARt ve yaygın yaratımsal desenler kullanıldığı için sonuçlar DPD, GEML, DBF, SparT ve RaM gibi yerleşik yöntemlerle aynı tabloda gösterilebilmiştir. Önceki LLM tabanlı DPR çalışmaları ise çoğunlukla kapalı endüstriyel C++ kodlarıyla yapıldığından bu tür bir karşılaştırmaya elverişli değildi.
3. **Dosya düzeyinde hata analizi:** Toplam skorların ötesine geçilerek dosya boyutu, adlandırma ve uygulama biçimi gibi faktörlerin tanıma başarısını nasıl etkilediği incelenmiştir.

**Değerlendirme:** Çalışmanın literatüre katkısı, performans açısından bir sıçramadan çok **yeni bir yaklaşımın uygulanabilirliğini göstermesinde** yatmaktadır. Dil modelleri önceki en iyi yöntemleri genel olarak geçememiş, ancak çok daha az kurulum emeğiyle istatistiksel olarak ayırt edilemeyen sonuçlar vermiştir. Literatürdeki "kural yazma maliyeti" ile "açıklanabilirlik" arasındaki gerilim ise bu çalışmayla çözülmemiş, aksine daha görünür hâle gelmiştir. Yazarların gelecek çalışma önerileri arasında açıklanabilirliğin yer alması (Pandey vd., 2025, Bölüm 9) bu gerilimin farkında olduklarını göstermektedir.

## 7. Eleştirel Değerlendirme

Bu bölümde makalenin güçlü yönleri ve sınırlılıkları bilimsel açıdan değerlendirilmektedir. Değerlendirmede iki tür bilgi birbirinden ayrılmıştır:

- **Yazarların kabul ettiği sınırlılıklar:** Makalenin 7. (Tartışma) ve 8. (Geçerlilik Tehditleri) bölümlerinde yazarların kendilerinin dile getirdiği noktalardır. Bunlar ilgili bölüme atıfla verilmiştir.
- **İnceleme yazarının eleştirileri:** Makalede yer almayan, bu raporun yazarına ait değerlendirmelerdir. Bunlar "**İnceleme yazarının değerlendirmesi**" ifadesiyle açıkça belirtilmiştir.

### 7.1. Çalışmanın güçlü yönleri

**İnceleme yazarının değerlendirmesi:** Çalışmanın aşağıdaki yönleri bilimsel açıdan olumlu bulunmuştur:

1. **Açık ve sınanabilir araştırma soruları:** Araştırma soruları aynı sonuç kümesine farklı açılardan (model, desen, literatür ve tekil dosya) bakmaktadır. Bu yapı, bulguların tek bir ortalama skora indirgenmesini önlemektedir.
2. **Yerleşik bir veri kümesinin kullanılması:** P-MARt'ın kullanılması sonuçların önceki DPR yöntemleriyle karşılaştırılmasını mümkün kılmaktadır.
3. **Yalnızca ortalamaların değil değişkenliğin de raporlanması:** Standart sapmaların, kutu grafiklerinin ve tekrarlı deneylerin raporlanması, okuyucunun sonuçların ne kadar kararlı olduğunu görebilmesini sağlamaktadır.
4. **İstatistiksel sınama:** Yazarlar tanımlayıcı farkları doğrudan üstünlük olarak sunmamış, t-testleriyle sınamış ve "anlamlı fark yok" sonucunu açıkça raporlamıştır. Bu, abartılı başarı iddialarından kaçınan dürüst bir yaklaşımdır.
5. **Dosya düzeyinde nitel analiz:** AS3 kapsamında tekil dosyaların incelenmesi, modellerin hangi koşullarda başarısız olduğunu somut örneklerle göstermektedir.
6. **Yeniden üretilebilirlik:** Ücretsiz bir ortamın (Google Colab) kullanılması ve verilerle betiklerin GitHub'da paylaşılması çalışmanın tekrarlanabilirliğini desteklemektedir.

### 7.2. Veri kümesinin kapsamı ve temsil gücü

**Yazarların kabul ettiği sınırlılık.** Yazarlar P-MARt'ta her desen için az sayıda örnek bulunmasının bulguların başka Java projelerine genellenmesini sınırladığını belirtmektedir (Pandey vd., 2025, Bölüm 8, Dış Geçerlilik). Ayrıca P-MARt kodlarının dil modellerinin ön eğitim verisinde bulunmuş olabileceğini ve bunun **veri sızıntısına** (*data leakage*) yol açabileceğini kabul etmektedir. Yazarlar bu riski, desen etiketlerinin dosyaların dışında tutulduğunu ve modellerin bu etiketlerle eşleşmediğini belirterek sınırlamaya çalışmaktadır (Pandey vd., 2025, Bölüm 8, İç Geçerlilik).

**İnceleme yazarının değerlendirmesi:**

- **Örnek sayısı ve test kümesinin büyüklüğü:** Builder için 9, Factory Method için 10 pozitif örnek bulunmaktadır. %80/%20 ayrımında bu, test kümesine Builder için yalnızca iki civarında pozitif örnek düşmesi anlamına gelir. Bu koşullarda tek bir dosyanın doğru ya da yanlış sınıflandırılması F1 skorunu büyük ölçüde değiştirebilir. RoBERTa'nın Builder'daki 1,00 F1 değerinin ±0,19, Factory Method'daki değerinin ise ±0,31 standart sapmayla raporlanması bu kırılganlığı yansıtmaktadır. Daha küçük örneklemlerde çapraz doğrulama (örneğin birini dışarıda bırak) daha güvenilir bir değerlendirme sunabilirdi.
- **Veri sızıntısı riski için ek bir gerekçe:** Yazarların sızıntıya karşı ileri sürdüğü gerekçe kısmen ikna edicidir. Ancak AS3.1'deki bulgular, desen adlarının dosya içinde geçmesinin (örneğin "Singleton" sözcüğü) tanımayı kolaylaştırdığını göstermektedir. Bu durumda etiketin dosya dışında tutulması yeterli bir güvence olmayabilir. Çünkü desen bilgisi kısmen dosyanın kendi içindeki adlandırmalarda bulunmaktadır. JUnit, JHotDraw ve NetBeans gibi tanınmış açık kaynak projelerin, desen adlarını da içeren tartışma ve belgelerle birlikte ön eğitim verisinde yer almış olması olasıdır. Bu risk, sızıntı olasılığı düşük yeni veya özel kodlarla yapılacak bir doğrulamayla azaltılabilir.
- **Projelerin yaşı:** P-MARt projeleri büyük ölçüde 2000'li yılların başına ait sürümlerdir (örneğin JUnit 3.7, QuickUML 2001). Modern Java kodunda yaygın olan lambda ifadeleri, bağımlılık enjeksiyonu çerçeveleri ve enum tabanlı Singleton gibi uygulamalar bu veri kümesinde temsil edilmemektedir.

### 7.3. Yalnızca Java ve beş yaratımsal desenle sınırlı kapsam

**Yazarların kabul ettiği sınırlılık.** Yazarlar yalnızca Java'da yazılmış beş desenin incelenmesinin bulguların başka desen türlerine ve programlama dillerine genellenmesini sınırladığını açıkça belirtmektedir. C++ ve Python gibi dillerde desenlerin farklı yapı ve davranış gösterebileceğini vurgulamaktadırlar (Pandey vd., 2025, Bölüm 8). Ayrıca otomotiv gibi alana özgü desenlerin, kamuya açık kod tabanı bulunmadığı için değerlendirilemediğini kabul etmektedirler (Pandey vd., 2025, Bölüm 7).

**İnceleme yazarının değerlendirmesi:**

- **Karşılaştırmanın seçici kapsamı:** Önceki yöntemlerin bazıları (örneğin GEML 15 desen) çok daha geniş bir desen yelpazesinde değerlendirilmiştir. Bu yöntemlerle yapılan karşılaştırma yalnızca beş yaratımsal deseni kapsamaktadır. Yazarlar bunu bir sınırlılık olarak kabul etmektedir (Pandey vd., 2025, Bölüm 8, Sonuç Geçerliliği). Ancak bu durum, "önceki yöntemlerle karşılaştırılabilir" sonucunun yalnızca bu beş desen için geçerli olduğunu, yapısal ve davranışsal desenler için bir şey söylemediğini göstermektedir.
- **Davranışsal desenlerin ek zorluğu:** Observer veya Strategy gibi davranışsal desenler, çalışma zamanındaki etkileşimlerle tanımlanır ve genellikle birden fazla dosyaya yayılır. Tek bir dosyanın gömme vektörüne bakan mevcut yaklaşımın bu desenlerde yetersiz kalması beklenebilir. Yazarlar da Visitor ve Mediator gibi daha karmaşık desenlerin incelenmesini gelecek çalışma olarak önermektedir (Pandey vd., 2025, Bölüm 9).
- **Dosya düzeyinde etiketleme:** Bir tasarım deseni genellikle birden fazla sınıfın birlikte oynadığı rollerden oluşur. Örneğin Abstract Factory'de soyut fabrika, somut fabrikalar ve ürün sınıfları vardır. Çalışmada ise her dosya tek başına "deseni içeriyor" ya da "içermiyor" olarak sınıflandırılmaktadır. Bu, desenin sınıflar arası ilişki boyutunun modele hiç sunulmadığı anlamına gelir.

### 7.4. Model seçimi ve "büyük dil modeli" kavramı

**İnceleme yazarının değerlendirmesi:**

- **Terim kullanımı:** Çalışmada kullanılan modellerin büyük kısmı, bugünkü anlamıyla "büyük dil modeli" olarak adlandırılan modellerden çok daha küçüktür (yaklaşık 100 ile 125 milyon parametre). Code2Vec ise dönüştürücü tabanlı bir dil modeli bile değildir. Yazarlar GPT-4 gibi yalnızca arayüz üzerinden erişilebilen modelleri ölçütlerine uymadığı için dışarıda bırakmıştır (Pandey vd., 2025, Bölüm 5.1). Bu gerekçe deney tasarımı açısından anlaşılırdır. Ancak makalenin başlığı okuyucuda sohbet tabanlı modern büyük dil modellerinin değerlendirildiği izlenimini uyandırabilir. Sonuçlar, bu tür modellerin DPR başarısı hakkında doğrudan bilgi vermemektedir.
- **Model sürümlerinde raporlama tutarsızlığı:** Makalenin dipnotlarında modeller `microsoft/codebert-base`, `AISE-TUDelft/CodeGPT-Multilingual` ve `Salesforce/codet5-base` olarak verilmektedir. Deney ayarlarını gösteren makalenin Tablo 4'ünde ise CodeBERT için `roberta-base`, CodeT5 için `t5-small` ve CodeGPT için `gpt2` sürümleri yazılmaktadır. Bu fark yalnızca bir yazım hatası olabilir. Ancak makalenin Tablo 4'ü doğruysa CodeBERT ile RoBERTa aynı temel modeli kullanıyor demektir. Bu da "genel amaçlı RoBERTa, koda özgü CodeBERT'ten daha iyi" yorumunu doğrudan etkiler. Makaledeki bilgilerle hangi sürümlerin kullanıldığı kesin olarak belirlenememektedir. Yeniden üretim paketinin incelenmesi bu belirsizliği giderebilir.
- **RoBERTa'nın üstünlüğünün açıklanması:** Yazarlar RoBERTa'nın başarısını "beklenmedik" olarak nitelendirmekte ve bunu modelin geniş metin verisinde tasarım desenleri hakkında bilgi edinmiş olmasıyla açıklamaya çalışmaktadır (Pandey vd., 2025, Bölüm 6.1 ve 7). Bu açıklama bir varsayım olarak kalmakta, deneysel olarak sınanmamaktadır. AS3.1'in bulgularıyla birlikte düşünüldüğünde, genel amaçlı bir doğal dil modelinin desen adlarına ve tanımlayıcı isimlere dayanarak başarılı olması da olası bir açıklamadır. Tanımlayıcı adlarının anlamsız adlarla değiştirildiği bir kontrol deneyi bu iki açıklamayı birbirinden ayırabilirdi.

### 7.5. Gömme vektörü + k-NN yaklaşımının avantajları ve sınırlılıkları

**Yaklaşımın avantajları (yazarlara göre).** k-NN basit, kolay uygulanabilir ve küçük veri kümelerinde aşırı öğrenme riski düşük bir yöntemdir. Bir kararın hangi benzer dosyalara dayandığının gösterilebilmesi, sınırlı da olsa bir açıklanabilirlik sağlamaktadır. Yaklaşım desene özgü kural, kapsamlı etiketli veri ve kodun derlenebilir olmasını gerektirmemektedir (Pandey vd., 2025, Bölüm 4.2.1 ve 7).

**Yazarların kabul ettiği sınırlılıklar.** k-NN'nin yüksek boyutlu vektörlerde başarımı düşebilir. Az sayıda örnekte sınıf dengesizliğinin etkisi artabilir. Her yeni örnek için tüm uzaklıkların hesaplanması gerektiğinden yöntem hesaplama açısından pahalıdır. Yazarlar gelecekte yaklaşık en yakın komşu (*approximate nearest neighbor*) algoritmalarının ve farklı sınıflandırıcıların denenmesini önermektedir (Pandey vd., 2025, Bölüm 7 ve 9). Ayrıca yaklaşımın açıklanabilirlik eksikliğini açıkça kabul etmektedirler (Pandey vd., 2025, Bölüm 7 ve 9).

**İnceleme yazarının değerlendirmesi:**

- **"İnce ayar" kavramının belirsizliği:** Makalede k-NN uygulaması "ince ayar" olarak adlandırılmaktadır. Algoritma 1'de modelin parametrelerinin yanlış sınıflandırma hatasını en aza indirecek biçimde gradyan ile güncellendiği yazılmaktadır (Pandey vd., 2025, Bölüm 4.2.1). Makalenin Tablo 4'ünde ise öğrenme oranı ve yığın boyutu gibi hiperparametreler verilmektedir. Oysa k-NN parametrik olmayan bir yöntemdir ve gradyan tabanlı bir eğitim içermez. Eğer dil modelinin ağırlıkları gerçekten güncellendiyse bu, yöntemin "ek eğitim olmadan" kullanıldığı iddiasıyla tam olarak örtüşmez. Eğer güncellenmediyse öğrenme oranlarının neden verildiği açık değildir. Bu belirsizlik, yöntemin tam olarak yeniden üretilebilmesini güçleştirmektedir.
- **Dosya vektörünün ortalama ile oluşturulması:** Yazarlar, büyük dosyalarda satır gömmelerinin ortalaması alınırken bilginin kaybolabileceğini belirtmektedir (Pandey vd., 2025, Bölüm 6.4). Bu, yöntemin yapısal bir sınırlılığıdır. Dönüştürücü modellerin genellikle 512 belirteçlik bir girdi sınırı vardır. Binlerce satırlık bir dosyada desene ait birkaç satır, ortalama vektörde neredeyse görünmez hâle gelebilir. Singleton'daki düşük başarının bir kısmı bu durumla açıklanabilir. Desenle ilgili sınıf veya yöntemlerin seçilerek temsil edilmesi bu sorunu azaltabilir.
- **Yalnızca k = 3'ün denenmesi:** Yazarlar k = 3 seçimini gerekçelendirmiştir. Ancak farklı k değerleriyle bir duyarlılık analizi yapılmamıştır. Az sayıda örnekle çalışırken k değerinin sonuçlar üzerindeki etkisi büyük olabilir.

### 7.6. İstatistiksel anlamlılık ve performans farklarının yorumlanması

**İnceleme yazarının değerlendirmesi:** Bu başlık çalışmanın sonuçlarının yorumlanması açısından en önemli eleştirel noktadır.

- **Anlamlı fark olmaması eşdeğerlik anlamına gelmez:** Yazarlar modeller arasında anlamlı fark bulunamamasını "beş model istatistiksel olarak eşit derecede iyi" biçiminde yorumlamaktadır (Pandey vd., 2025, Bölüm 7). Benzer biçimde önceki yöntemlerle anlamlı fark bulunamaması "performans karşılaştırılabilirdir" sonucuna bağlanmaktadır. Oysa bir sıfır hipotezinin reddedilememesi, iki grubun eşit olduğunu kanıtlamaz. Bu yalnızca mevcut verinin farkı göstermeye yetmediği anlamına gelir. Eşdeğerliği göstermek için eşdeğerlik testleri (örneğin TOST) veya etki büyüklüğü ve güven aralıkları gerekir.
- **Düşük istatistiksel güç:** Önceki yöntemlerle karşılaştırma beş desen üzerinden yapılmaktadır. Yani eşleştirilmiş t-testi en fazla beş çift gözlemle yürütülmektedir. Bu kadar az gözlemle yapılan bir testin gerçek farkları yakalama olasılığı düşüktür. Bu koşullarda "anlamlı fark yok" sonucu beklenen bir sonuçtur ve güçlü bir kanıt sayılmamalıdır.
- **"En iyiyle en iyi" karşılaştırması:** Her desen için dil modelleri içinden en iyi değer ile önceki yöntemler içinden en iyi değer karşılaştırılmıştır (Pandey vd., 2025, Bölüm 6.3). Beş dil modeli arasından her desende en iyisinin seçilmesi, dil modeli tarafının sonucunu iyimser yönde etkiler. Çünkü pratikte tek bir model seçilir ve bu model her desende en iyi olmayabilir. Örneğin RoBERTa Factory Method'da 0,78 F1 değeri almıştır.
- **Karşılaştırılan sonuçların farklı deney koşullarından gelmesi:** Makalede önceki yöntemlerin aynı veri ayrımıyla yeniden çalıştırıldığına ilişkin bir ifade yoktur. Değerler büyük olasılıkla ilgili yayınlardan aktarılmıştır. Bu durumda karşılaştırılan sonuçlar farklı proje alt kümeleri, farklı etiketleme kararları ve farklı değerlendirme protokolleriyle elde edilmiş olabilir. Ayrıca bazı yöntemler için bazı desenlerde değer bulunmamaktadır (N/A). Bu koşullar karşılaştırmanın dikkatle yorumlanmasını gerektirir.
- **Makalenin Tablo 9'undaki testin belirsizliği:** Modeller arası karşılaştırmayı gösteren tabloda her model için tek bir t istatistiği ve p değeri verilmektedir. Ancak her modelin neyle karşılaştırıldığı açıkça belirtilmemektedir. Çoklu karşılaştırma için bir düzeltme (örneğin Bonferroni) yapılıp yapılmadığı da açıklanmamıştır. Bu bilgiler olmadan testin tam olarak neyi sınadığını değerlendirmek güçtür.
- **Raporlama tutarsızlıkları:** Bölüm 4.6'da listelenen farklılıklar (RoBERTa için 0,91 ve 0,90, CodeGPT için 0,79 ve 0,77, özet kutusunda farkın "anlamlı" olarak verilmesi gibi) ana sonuçları değiştirmemektedir. Ancak özellikle AS2.1 özet kutusundaki çelişki, yalnızca özet kutularını okuyan bir okuyucuyu yanıltabilecek niteliktedir.

### 7.7. Sonuçların genellenebilirliği

**İnceleme yazarının değerlendirmesi:** Yukarıdaki noktalar birlikte değerlendirildiğinde, makalenin bulguları en güvenilir biçimde şu çerçevede genellenebilir: **P-MARt'taki eski Java projelerinde, dosya düzeyinde etiketlenmiş beş yaratımsal desen için, kod gömme vektörleri ile k-NN birleştirildiğinde önceki yöntemlere yakın sonuçlar elde edilebilmektedir.** Bu çerçevenin dışına çıkan genellemeler, örneğin modern Java kodu, başka diller, davranışsal desenler, alana özgü desenler veya modern sohbet tabanlı LLM'ler, ek deneysel kanıt gerektirmektedir. Yazarlar da bu sınırlılıkların büyük kısmının farkındadır ve bunları geçerlilik tehditleri bölümünde açıkça belirtmiştir.

### 7.8. Gelecekte yapılabilecek araştırmalar

**Yazarların önerileri** (Pandey vd., 2025, Bölüm 9): RoBERTa ve CodeGPT ile alana özgü ön eğitim yapılması, çalışmanın Python ve C++ dillerine genişletilmesi, dosya boyutu ve uygulama karmaşıklığının etkisinin incelenmesi, k-NN'ye alternatif sınıflandırıcıların denenmesi, Visitor ve Mediator gibi karmaşık desenlerin ele alınması ve dikkat görselleştirmesi, belirginlik haritaları veya kural çıkarımı gibi tekniklerle açıklanabilirliğin sağlanması.

**İnceleme yazarının ek önerileri:**

1. **Tanımlayıcı maskeleme deneyi:** Sınıf, yöntem ve değişken adlarının anlamsız adlarla değiştirildiği bir deney, modellerin desen yapısını mı yoksa adlandırmayı mı öğrendiğini ayırt edebilir.
2. **Sızıntı riski düşük veri:** Dil modellerinin eğitim tarihinden sonra yazılmış veya özel kod tabanlarından alınmış örneklerle bir doğrulama yapılabilir.
3. **Modern üretici modellerle karşılaştırma:** Açık ağırlıklı güncel kod modelleriyle hem gömme vektörü hem de doğrudan soru yöneltme (*prompting*) yaklaşımı karşılaştırılabilir.
4. **Sınıflar arası ilişkilerin modellenmesi:** Tek dosya yerine birlikte çalışan sınıf gruplarının temsil edildiği, örneğin grafik sinir ağlarıyla dil modeli vektörlerini birleştiren yaklaşımlar denenebilir.
5. **Daha güçlü istatistiksel değerlendirme:** Çapraz doğrulama, etki büyüklükleri, güven aralıkları ve eşdeğerlik testleri kullanılabilir. Önceki yöntemler aynı veri ayrımı üzerinde yeniden çalıştırılabilir.

### 7.9. Bölüm değerlendirmesi

**İnceleme yazarının genel değerlendirmesi:** Makale, dil modeli tabanlı tasarım deseni tanımanın uygulanabilirliğini gösteren, deney tasarımını ve sınırlılıklarını açıkça paylaşan değerli bir ampirik çalışmadır. Yazarların istatistiksel sınama yapması ve "anlamlı fark yok" sonucunu gizlememesi çalışmanın bilimsel dürüstlüğünü güçlendirmektedir. Bununla birlikte küçük örneklem, dosya düzeyinde etiketleme, model sürümleri ve ince ayar sürecine ilişkin belirsizlikler ile metin ve tablolar arasındaki tutarsızlıklar sonuçların gücünü sınırlamaktadır. Çalışma bu nedenle kesin bir yöntem karşılaştırmasından çok, alan için **umut verici bir başlangıç noktası** olarak değerlendirilmelidir.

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

## Kaynakça

Kaynaklar APA 7 biçiminde, yazar soyadına göre alfabetik olarak sıralanmıştır. DOI bilgisi bulunan tüm kaynakların künyeleri Crossref kayıtları üzerinden doğrulanmıştır.

### Ana makale

Pandey, S. K., Chand, S., Horkoff, J., Staron, M., Ochodek, M., & Durisic, D. (2025). Design pattern recognition: A study of large language models. *Empirical Software Engineering, 30*, Article 69. https://doi.org/10.1007/s10664-025-10625-1

### Alanın gelişimini incelemek için kullanılan temel kaynaklar

Barbudo, R., Ramírez, A., Servant, F., & Romero, J. R. (2021). GEML: A grammar-based evolutionary machine learning approach for design-pattern detection. *Journal of Systems and Software, 175*, Article 110919. https://doi.org/10.1016/j.jss.2021.110919

Chand, S., Pandey, S. K., Horkoff, J., Staron, M., Ochodek, M., & Durisic, D. (2023). Comparing word-based and AST-based models for design pattern recognition. In *Proceedings of the 19th International Conference on Predictive Models and Data Analytics in Software Engineering (PROMISE 2023)* (pp. 44–48). ACM. https://doi.org/10.1145/3617555.3617873

Tsantalis, N., Chatzigeorgiou, A., Stephanides, G., & Halkidis, S. T. (2006). Design pattern detection using similarity scoring. *IEEE Transactions on Software Engineering, 32*(11), 896–909. https://doi.org/10.1109/TSE.2006.112

### Destekleyici kaynaklar

Alon, U., Zilberstein, M., Levy, O., & Yahav, E. (2019). code2vec: Learning distributed representations of code. *Proceedings of the ACM on Programming Languages, 3*(POPL), 1–29. https://doi.org/10.1145/3290353

Bernardi, M. L., Cimitile, M., & Di Lucca, G. (2014). Design pattern detection using a DSL-driven graph matching approach. *Journal of Software: Evolution and Process, 26*(12), 1233–1266. https://doi.org/10.1002/smr.1674

Feng, Z., Guo, D., Tang, D., Duan, N., Feng, X., Gong, M., Shou, L., Qin, B., Liu, T., Jiang, D., & Zhou, M. (2020). CodeBERT: A pre-trained model for programming and natural languages. In *Findings of the Association for Computational Linguistics: EMNLP 2020* (pp. 1536–1547). https://doi.org/10.18653/v1/2020.findings-emnlp.139

Gamma, E., Helm, R., Johnson, R., & Vlissides, J. (1995). *Design patterns: Elements of reusable object-oriented software*. Addison-Wesley.

Wang, Y., Wang, W., Joty, S., & Hoi, S. C. H. (2021). CodeT5: Identifier-aware unified pre-trained encoder-decoder models for code understanding and generation. In *Proceedings of the 2021 Conference on Empirical Methods in Natural Language Processing* (pp. 8696–8708). https://doi.org/10.18653/v1/2021.emnlp-main.685

Xiong, R., & Li, B. (2019). Accurate design pattern detection based on idiomatic implementation matching in Java language context. In *2019 IEEE 26th International Conference on Software Analysis, Evolution and Reengineering (SANER)* (pp. 163–174). IEEE. https://doi.org/10.1109/SANER.2019.8668031

Zanoni, M., Arcelli Fontana, F., & Stella, F. (2015). On applying machine learning techniques for design pattern detection. *Journal of Systems and Software, 103*, 102–117. https://doi.org/10.1016/j.jss.2015.01.037

### Ana makale üzerinden aktarılan çalışmalar

Aşağıdaki çalışmalara raporda yalnızca Pandey ve arkadaşlarının (2025) aktarımı üzerinden değinilmiştir. APA 7 kuralına uygun olarak metin içinde "akt. Pandey vd., 2025" biçiminde ikincil kaynak olarak gösterilmişlerdir ve kaynakçaya ayrıca eklenmemişlerdir: Moreira vd. (2022), Parthasarathy vd. (2022), Rahman vd. (2023), Rasool ve Mäder (2014).
