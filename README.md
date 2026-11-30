# Haberlerin sosyal medyada popülerliği: yayından önce öngörülebilir mi?

> BIL545 · Veri Madenciliğinde İleri Konular · 2026–2027 Güz · Üsküdar Üniversitesi
## Grup

| Üye | Öğrenci no |
|---|---|
| Muhammed Yıldıray Sürmen | 254329041 |

- **Grup adı:** Grup 19
- **İletişim sorumlusu:** Muhammed Yıldıray Sürmen, yildiraysurmenn@gmail.com
- **Grup tipi:** 1–3 kişi (tek kişilik grup; temel kapsam: Bölüm 1, 2 ve 3)
- **Konu:** 9.22 Haberlerin sosyal medyada popülerliği

## Soru

Yayından önce bilinen özelliklerle (kanal, yayın günü, uzunluk, görsel/video sayısı, konu ve duygu skorları) bir haberin popüler olup olmayacağı (paylaşım sayısı ≥ medyan = 1.400) öngörülebilir mi? Soru, bir editörün hangi haberi öne çıkaracağına karar vermesine yarar.

## Veri

| | |
|---|---|
| **Veri kümesi** | Online News Popularity (Mashable, 2013–2014) |
| **Kaynak** | https://archive.ics.uci.edu/dataset/332/online+news+popularity |
| **Lisans** | CC BY 4.0 (UCI sayfasında belirtilen; orijinal haber içeriğinin hakları Mashable'a aittir) |
| **Boyut** | 39.644 satır × 61 sütun (1 imkânsız satır silindikten sonra 39.643) |
| **Hedef değişken** | `shares ≥ 1400` (= medyan): haber popüler mi? (%53,4 popüler). Hedef gerçek popülerliğin *vekilidir* (paylaşım sayısı). |

**Verinin indirilmesi:** Veri bu depoda **yoktur**. Defter ilk çalıştığında UCI'den zip dosyasını kendisi indirir (≈7,5 MB) ve `OnlineNewsPopularity.csv` olarak defterin yanına kaydeder. İndirme başarısız olursa dosyayı yukarıdaki UCI sayfasından elle indirip Colab'ın sol panelinden (Dosyalar) yükleyin. Weka'nın jar dosyaları (`weka_araclar/`) da defter tarafından Maven Central'dan indirilir.

## Depo yapısı

```
.
├── README.md
├── .gitignore
├── proje1/
│   └── BIL545_Proje1_Grup19.ipynb
└── proje2/            (Proje 2 tesliminde eklenecek)
```

## Çalıştırma

1. Defteri Colab'da açın: https://colab.research.google.com/drive/1zz0d8wdKkpV2XrvncM-t40P2wk4Jh1Ym
2. Veri defter tarafından indirilir (yukarıya bakın).
3. **Çalışma Zamanı → Tümünü çalıştır.** Kütüphane sürümleri defterin ilk hücresinde yazdırılır. `mlxtend` sürümü 0.25.0'a sabitlenmelidir (STIX duyurusu: hazır sürümde `fpgrowth` çok yavaş); Colab'da sürüm farklıysa ilk hücre `pip install -q --no-deps mlxtend==0.25.0` komutunu kendisi çalıştırır; çıktıda sürüm hâlâ 0.25.0 görünmüyorsa çalışma zamanını yeniden başlatıp baştan çalıştırın. Tahmini süre 10–25 dakika.

## Sonuç özeti

### Proje 1 (vize)
Tüm sonuçlar ortalama ± standart sapma, tekrarlı katmanlı 5×3 çapraz doğrulama (15 değerlendirme), ön işleme Pipeline içinde; birincil ölçüt AUC.

- **Baseline (en sık sınıf):** AUC 0,5000 ± 0,0000; dengeli doğruluk 0,5000; doğruluk 0,5336.
- **En iyi model (Proje 2'ye aktarılan):** gradyan artırma (`HistGradientBoostingClassifier`), AUC **0,7038 ± 0,0061**, dengeli doğruluk 0,6486 ± 0,0040, doğruluk 0,6526 ± 0,0039. Rastgele orman 0,7048 ± 0,0066; ikisi arasındaki fark anlamlı değil (McNemar p = 0,54; 5×2 cv t-testi p = 0,35). Lojistik regresyon 0,6807 ± 0,0063.
- **Sızıntı deneyi:** Hedef kodlamayı *bütün veride* yapmak AUC'yi 0,688'den **0,707**'ye şişiriyor (yanlış). Küçük örneklem + gürültü sütunlarında bütün veride seçim **0,806 ± 0,049**, Pipeline içinde **0,590 ± 0,060**. Gerçek veride (n = 39 bin) ön işleme sızıntısı ölçülemeyecek kadar küçük.
- **Önemli bulgular:**
  - `kw_*` ve `self_reference_*` öznitelikleri toplama anına dayandığı için ana hattan çıkarıldı; eklenince AUC ≈ +0,03 (0,7355), ama bu şüpheli bir kazançtır. `timedelta` zamansal bölmede hiçbir şey katmıyor.
  - Hafta sonu yayımlanan haberler **her kanalda** daha sık popüler (+0,08 ile +0,33 puan); toplamda +0,21. Simpson tersine dönmesi bulunmadı (33 çift tarandı).
  - Eksiklik mekanizması MAR: `kw_min_min` yayın tarihine, `self_reference_*` iç bağlantı sayısına bağlı.
  - Birliktelik (Seçenek B): en güçlü popüler kuralları nadir kombinasyonlardır (destek %3–4, lift ≈ 1,5, Kulczynski ≈ 0,43, IR ≈ 0,9); ilgisiz kayıt eklenince lift 1,5 → 7,6 olurken Kulczynski sabit kalıyor.
  - Weka (ZeroR, J48, Apriori) ile Python tutarlı.
- **Video:** https://drive.google.com/file/d/1_GUciGi5OG2_pBV3IpSe1MYPnh0tA0-v/view?usp=sharing

### Proje 2 (final)
Proje 2 tesliminde doldurulacak.

## Katkı beyanı

| Üye | Çalıştığı alt başlıklar ve işler | Sunumda anlattığı alt başlık |
|---|---|---|
| Muhammed Yıldıray Sürmen | Bölüm 1 (1.1–1.7), Bölüm 2 (2.1–2.6), Bölüm 3 (3.1–3.3). İşler: konunun ve kapsamın belirlenmesi; defterin Colab'da baştan sona çalıştırılıp çıktılarının kontrolü; sunum videosunun hazırlanması ve anlatımı. Yapay zekâ kullanımının ayrıntısı 6. bölümdedir. | Tümü (1.1–1.7, 2.1–2.6, 3.1–3.3) |

## Yapay zekâ beyanı

Yapay zekâ aracı **kullanıldı**: Claude (Anthropic). Aşamalar: ders tekrarı ve konu anlatımı; programlama (Python); veri analizi desteği; kaynakça tarama; sunum, video metni ve README taslağı. Ayrıntı: defterin 6. bölümü.

## Kaynaklar

- Fernandes, K., Vinagre, P. ve Cortez, P. (2015). A proactive intelligent decision support system for predicting the popularity of online news. EPIA 2015. Veri: UCI Machine Learning Repository, Online News Popularity (332).
- Kaufman, S., Rosset, S., Perlich, C. ve Stitelman, O. (2012). Leakage in data mining: Formulation, detection, and avoidance. ACM TKDD, 6(4).
- Dietterich, T. G. (1998). Approximate statistical tests for comparing supervised classification learning algorithms. Neural Computation, 10(7), 1895–1923.
- Wu, T., Chen, Y. ve Han, J. (2010). Re-examination of interestingness measures in pattern mining: A unified framework. DMKD, 21(3), 371–397.
- Han, J., Kamber, M. ve Pei, J. (2012). Data Mining: Concepts and Techniques (3. bs.).
