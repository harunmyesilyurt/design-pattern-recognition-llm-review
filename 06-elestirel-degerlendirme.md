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

## Kaynakça (bu dosyada kullanılan)

Pandey, S. K., Chand, S., Horkoff, J., Staron, M., Ochodek, M., & Durisic, D. (2025). Design pattern recognition: A study of large language models. *Empirical Software Engineering, 30*, Article 69. https://doi.org/10.1007/s10664-025-10625-1
