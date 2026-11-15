# Büyük Dil Modelleri ile Tasarım Desenlerinin Tanınması: Akademik Makale İncelemesi

Bu depo, Sakarya Üniversitesi Bilgisayar Mühendisliği yüksek lisans programındaki **Nesneye Dayalı Programlama** dersi kapsamında hazırlanan akademik makale incelemesini içermektedir. Çalışma, ödev seçeneklerinden **B seçeneği (Akademik Makale İncelemesi)** kapsamında bireysel olarak hazırlanmıştır.

**Depo bağlantısı:** https://github.com/harunmyesilyurt/design-pattern-recognition-llm-review

## İncelenen makale

Pandey, S. K., Chand, S., Horkoff, J., Staron, M., Ochodek, M., & Durisic, D. (2025). Design pattern recognition: A study of large language models. *Empirical Software Engineering, 30*, Article 69. https://doi.org/10.1007/s10664-025-10625-1

Makale, Code2Vec, CodeBERT, CodeGPT, CodeT5 ve RoBERTa modellerinin Java kaynak kodundan ürettiği gömme vektörlerinin, k-en yakın komşu (k-NN) sınıflandırıcısıyla birlikte beş Gang of Four yaratımsal tasarım desenini (Singleton, Builder, Prototype, Abstract Factory, Factory Method) tanımada ne ölçüde başarılı olduğunu araştırmaktadır.

## Depo yapısı

```
design-pattern-recognition-llm-review/
├── README.md
├── 01-makale-ve-arastirma-amaci.md
├── 02-arastirma-yontemi-ve-teknolojik-yaklasimlar.md
├── 03-bulgular-ve-sonuclar.md
├── 04-nesneye-dayali-programlama-iliskisi.md
├── 05-literatur-ve-alanin-gelisimi.md
├── 06-elestirel-degerlendirme.md
├── 07-sonuc.md
├── rapor-birlesik.md
└── references.md
```

## Rapor bölümleri

| Dosya | Rapordaki bölüm | İçerik |
| --- | --- | --- |
| `01-makale-ve-arastirma-amaci.md` | 1–2 | Makalenin künyesi, araştırma problemi, amacı ve araştırma soruları |
| `02-arastirma-yontemi-ve-teknolojik-yaklasimlar.md` | 3 | Veri kümesi, modeller, gömme vektörü + k-NN süreci, değerlendirme ölçütleri |
| `03-bulgular-ve-sonuclar.md` | 4 | Araştırma sorularının makalenin sonuçlarına göre yanıtlanması |
| `04-nesneye-dayali-programlama-iliskisi.md` | 5 | Makaledeki fikirlerin NDP ilkeleri, örnek kodlar ve SOLID ile ilişkisi |
| `05-literatur-ve-alanin-gelisimi.md` | 6 | Tsantalis vd. (2006), Barbudo vd. (2021) ve Chand vd. (2023) üzerinden alanın gelişimi |
| `06-elestirel-degerlendirme.md` | 7 | Yöntem, veri, istatistik ve genellenebilirlik açısından eleştirel değerlendirme |
| `07-sonuc.md` | 8 | Genel sonuç, alana katkı ve gelecek çalışma önerileri |
| `rapor-birlesik.md` | Tümü | Tüm bölümlerin ve birleşik kaynakçanın tek dosyada toplandığı teslim sürümü |
| `references.md` | Kaynakça | Ana makale ve kullanılan tüm kaynakların APA 7 biçimindeki künyeleri |

## Makalenin indeks bilgisi

*Empirical Software Engineering* dergisi Clarivate Journal Citation Reports'ta Science Citation Index Expanded (SCIE) kapsamında, "Computer Science, Software Engineering" kategorisinde listelenmektedir.

## Kaynaklar

Ana makaleye ek olarak alanın gelişimini incelemek için üç temel kaynak kullanılmıştır: Tsantalis ve arkadaşları (2006), Barbudo ve arkadaşları (2021) ve Chand ve arkadaşları (2023). Tüm künyeler APA 7 biçiminde `references.md` dosyasında yer almaktadır.

## Yöntem notu

Raporda makaleden aktarılan bilgiler ile inceleme yazarının yorumları birbirinden ayrılmıştır. Makalenin metni, tabloları ve özet kutuları arasında tespit edilen sayısal farklılıklar (örneğin RoBERTa için özette 0,91, 6.3. bölümde 0,90 olarak verilen ortalama F1 değeri) raporun 4.6. bölümünde ayrıca listelenmiştir.
