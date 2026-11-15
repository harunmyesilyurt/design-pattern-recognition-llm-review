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

## Kaynakça (bu dosyada kullanılan)

Alon, U., Zilberstein, M., Levy, O., & Yahav, E. (2019). code2vec: Learning distributed representations of code. *Proceedings of the ACM on Programming Languages, 3*(POPL), 1–29. https://doi.org/10.1145/3290353

Barbudo, R., Ramírez, A., Servant, F., & Romero, J. R. (2021). GEML: A grammar-based evolutionary machine learning approach for design-pattern detection. *Journal of Systems and Software, 175*, Article 110919. https://doi.org/10.1016/j.jss.2021.110919

Chand, S., Pandey, S. K., Horkoff, J., Staron, M., Ochodek, M., & Durisic, D. (2023). Comparing word-based and AST-based models for design pattern recognition. In *Proceedings of the 19th International Conference on Predictive Models and Data Analytics in Software Engineering (PROMISE 2023)* (pp. 44–48). ACM. https://doi.org/10.1145/3617555.3617873

Feng, Z., Guo, D., Tang, D., Duan, N., Feng, X., Gong, M., Shou, L., Qin, B., Liu, T., Jiang, D., & Zhou, M. (2020). CodeBERT: A pre-trained model for programming and natural languages. In *Findings of the Association for Computational Linguistics: EMNLP 2020* (pp. 1536–1547). https://doi.org/10.18653/v1/2020.findings-emnlp.139

Gamma, E., Helm, R., Johnson, R., & Vlissides, J. (1995). *Design patterns: Elements of reusable object-oriented software*. Addison-Wesley.

Pandey, S. K., Chand, S., Horkoff, J., Staron, M., Ochodek, M., & Durisic, D. (2025). Design pattern recognition: A study of large language models. *Empirical Software Engineering, 30*, Article 69. https://doi.org/10.1007/s10664-025-10625-1

Tsantalis, N., Chatzigeorgiou, A., Stephanides, G., & Halkidis, S. T. (2006). Design pattern detection using similarity scoring. *IEEE Transactions on Software Engineering, 32*(11), 896–909. https://doi.org/10.1109/TSE.2006.112

Wang, Y., Wang, W., Joty, S., & Hoi, S. C. H. (2021). CodeT5: Identifier-aware unified pre-trained encoder-decoder models for code understanding and generation. In *Proceedings of the 2021 Conference on Empirical Methods in Natural Language Processing* (pp. 8696–8708). https://doi.org/10.18653/v1/2021.emnlp-main.685

Zanoni, M., Arcelli Fontana, F., & Stella, F. (2015). On applying machine learning techniques for design pattern detection. *Journal of Systems and Software, 103*, 102–117. https://doi.org/10.1016/j.jss.2015.01.037
