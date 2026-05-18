# Makine Öğrenmesi Tabanlı Sınıflandırma Analizi ve Performans Karşılaştırması

Bu proje; denetimli öğrenme (supervised learning) kapsamındaki popüler sınıflandırma algoritmalarının, farklı karakteristiklere sahip iki ayrı veri seti (**Iris** ve **Breast Cancer**) üzerindeki başarılarını, veri keşfi (EDA) süreçlerini ve performans metriklerini akademik düzeyde analiz etmek amacıyla geliştirilmiştir.

---

## 🛠️ Teknolojik Altyapı ve Kütüphaneler
Projenin geliştirme sürecinde Python veri bilimi ekosisteminin en güçlü kütüphanelerinden yararlanılmıştır:
* **Veri Manipülasyonu:** `Pandas` (DataFrame yönetimi) ve `NumPy` (Vektörel matris işlemleri)
* **Veri Görselleştirme:** `Seaborn` ve `Matplotlib` (İleri düzey istatistiksel grafik üretimi)
* **Makine Öğrenmesi:** `Scikit-learn` (Model eğitme, veri bölme ve metrik analizi)

---

## 🔬 Proje Uygulama Adımları ve Teknik Analiz

### 1. Keşifçi Veri Analizi (Exploratory Data Analysis - EDA)
Modelleme aşamasına geçmeden önce verinin yapısal bütünlüğünü ve öznitelik dağılımlarını anlamak adına şu işlemler uygulanmıştır:
* `df.head()` ile veri çerçevesinin ilk satırları incelenerek öznitelik yapısı doğrulanmıştır.
* `df.info()` fonksiyonu ile veri setinde eksik (null/missing) değerlerin bulunmadığı ve tüm özniteliklerin sayısal veri tipinde (float64) olduğu teyit edilmiştir.
* `df.describe()` ile verinin merkezi eğilimleri (ortalama, medyan) ve varyansı (standart sapma, çeyreklikler) incelenerek uç değer (outlier) analizi yapılmıştır.
* **Görselleştirme:** `Seaborn` kütüphanesinin `pairplot` fonksiyonu kullanılarak özniteliklerin çok boyutlu uzaydaki korelasyonları görselleştirilmiştir. Iris veri setinde sınıfların (özellikle Setosa türünün) öznitelik uzayında doğrusal olarak kolayca ayrışabildiği grafiksel olarak kanıtlanmıştır.

### 2. Sınıflandırma Modellerinin Kurulumu
Veri setleri `%80 Eğitim` ve `%20 Test` olmak üzere ikiye bölünmüş ve şu üç farklı matematiksel yaklaşıma sahip algoritma eğitilmiştir:
* **Lojistik Regresyon (Logistic Regression):** Doğrusal sınıf sınırları çizerek olasılıksal tahminleme yapan temel ve güçlü bir parametrik model.
* **Karar Ağaçları (Decision Tree):** Veriyi bilgi kazancına (Information Gain / Gini Impurity) göre kurallara ayırarak dallandıran, yorumlanabilirliği yüksek parametrik olmayan model.
* **Rastgele Orman (Random Forest):** Birden fazla karar ağacını topluluk öğrenmesi (Ensemble Learning) mantığıyla bir araya getirerek varyansı azaltan ve aşırı öğrenme (overfitting) riskini minimize eden algoritma.

---

## 📈 Deney Sonuçları ve Kritik Metrik Değerlendirmesi

### 📋 Model Başarı Karşılaştırmaları
* **Iris Veri Seti Sonuçları:** Öznitelik uzayında sınıflar birbirlerinden çok keskin hatlarla ayrıldığı için Lojistik Regresyon, Karar Ağacı ve Random Forest modellerinin tamamı test verisinde **%100 (1.0) Doğruluk (Accuracy)** oranına ulaşmıştır.
* **Breast Cancer Veri Seti Sonuçları:** Gerçek dünya verisi niteliğindeki bu karmaşık tıbbi veri setinde modeller değişken başarılar göstermiştir. Yapılan çoklu ağaç analizleri sonucunda **Random Forest** modeli, varyansı en iyi yöneten algoritma olarak **en yüksek Accuracy** değerini yakalamıştır.

### 🔍 Sağlık Çalışmalarında Metrik Seçiminin Önemi
Bu projenin en kritik çıktılarından biri, makine öğrenmesinde sadece genel doğruluğa (Accuracy) odaklanmanın yanıltıcı olabileceğinin anlaşılmasıdır. 
* Meme kanseri gibi medikal teşhis projelerinde, **Tip II Hata (False Negative / Yanlış Negatif)** yani hasta olan bir bireye sistemin "sağlıklı" teşhisi koyması hayati risk taşır.
* Bu doğrultuda, model başarısı değerlendirilirken karmaşıklık matrisi (confusion matrix) üzerinden üretilen **Recall (Duyarlılık)** metriğinin makine öğrenmesindeki hayati önemi vurgulanmış ve model optimizasyonunda odak noktası haline getirilmiştir.
