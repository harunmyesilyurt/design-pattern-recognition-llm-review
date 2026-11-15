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

## Kaynakça (bu dosyada kullanılan)

Bernardi, M. L., Cimitile, M., & Di Lucca, G. (2014). Design pattern detection using a DSL-driven graph matching approach. *Journal of Software: Evolution and Process, 26*(12), 1233–1266. https://doi.org/10.1002/smr.1674

Pandey, S. K., Chand, S., Horkoff, J., Staron, M., Ochodek, M., & Durisic, D. (2025). Design pattern recognition: A study of large language models. *Empirical Software Engineering, 30*, Article 69. https://doi.org/10.1007/s10664-025-10625-1
