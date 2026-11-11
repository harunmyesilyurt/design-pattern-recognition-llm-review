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

## Kaynakça (bu dosyada kullanılan)

Gamma, E., Helm, R., Johnson, R., & Vlissides, J. (1995). *Design patterns: Elements of reusable object-oriented software*. Addison-Wesley.

Pandey, S. K., Chand, S., Horkoff, J., Staron, M., Ochodek, M., & Durisic, D. (2025). Design pattern recognition: A study of large language models. *Empirical Software Engineering, 30*, Article 69. https://doi.org/10.1007/s10664-025-10625-1

Tsantalis, N., Chatzigeorgiou, A., Stephanides, G., & Halkidis, S. T. (2006). Design pattern detection using similarity scoring. *IEEE Transactions on Software Engineering, 32*(11), 896–909. https://doi.org/10.1109/TSE.2006.112

