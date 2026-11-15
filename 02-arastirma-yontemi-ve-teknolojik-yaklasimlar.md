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

## Kaynakça (bu dosyada kullanılan)

Barbudo, R., Ramírez, A., Servant, F., & Romero, J. R. (2021). GEML: A grammar-based evolutionary machine learning approach for design-pattern detection. *Journal of Systems and Software, 175*, Article 110919. https://doi.org/10.1016/j.jss.2021.110919

Bernardi, M. L., Cimitile, M., & Di Lucca, G. (2014). Design pattern detection using a DSL-driven graph matching approach. *Journal of Software: Evolution and Process, 26*(12), 1233–1266. https://doi.org/10.1002/smr.1674

Chand, S., Pandey, S. K., Horkoff, J., Staron, M., Ochodek, M., & Durisic, D. (2023). Comparing word-based and AST-based models for design pattern recognition. In *Proceedings of the 19th International Conference on Predictive Models and Data Analytics in Software Engineering (PROMISE 2023)* (pp. 44–48). ACM. https://doi.org/10.1145/3617555.3617873

Pandey, S. K., Chand, S., Horkoff, J., Staron, M., Ochodek, M., & Durisic, D. (2025). Design pattern recognition: A study of large language models. *Empirical Software Engineering, 30*, Article 69. https://doi.org/10.1007/s10664-025-10625-1

Tsantalis, N., Chatzigeorgiou, A., Stephanides, G., & Halkidis, S. T. (2006). Design pattern detection using similarity scoring. *IEEE Transactions on Software Engineering, 32*(11), 896–909. https://doi.org/10.1109/TSE.2006.112

Xiong, R., & Li, B. (2019). Accurate design pattern detection based on idiomatic implementation matching in Java language context. In *2019 IEEE 26th International Conference on Software Analysis, Evolution and Reengineering (SANER)* (pp. 163–174). IEEE. https://doi.org/10.1109/SANER.2019.8668031
