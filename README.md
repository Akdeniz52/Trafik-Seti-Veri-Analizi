# Trafik Yoğunluğu Analizi (Saatlik Trafik Yoğunluk Veri Seti)

Bu proje, **İstanbul saatlik trafik yoğunluk verisi** üzerinden:

- **Sınıflandırma** (KNN ve SVM): Ortalama hıza göre “yoğun / orta / akıcı” sınıfları
- **Regresyon** (Random Forest ve Linear Regression): Ortalama hızı tahmin
- **Kümeleme** (KMeans ve Hiyerarşik Kümeleme): Benzer trafik noktalarını gruplama

işlemlerini gerçekleştirir.

> Kod dosyası: `trafik.py` (Google Colab ortamından export edilmiştir)

---

## Veri Seti

Veri seti, Ulaştırma ve Altyapı Bakanlığı’nın ULAŞAV portalından indirilmektedir:

- [34 Hourly Traffic Density Data Set](https://ulasav.csb.gov.tr/dataset/34-hourly-traffic-density-data-set)

Bu veri seti içerisindeki CSV dosyaları; tarih-saat, enlem-boylam, hız ölçümleri ve araç sayısı gibi alanları içerir.

---

## Proje Yapısı

Bu repoda temel olarak aşağıdaki dosya bulunur:

- `trafik.py`: Veri okuma, ön işleme, modelleme, değerlendirme ve görselleştirme adımlarını içerir.

> Not: Kod, Colab’da Google Drive’dan veri okumaya göre yazıldığı için yerel (Windows) çalıştırmada **dosya yolu ve Colab importu** ile ilgili küçük uyarlama gerekebilir (aşağıda anlatıldı).

---

## Kurulum

### Gerekli Kütüphaneler

`trafik.py` aşağıdaki kütüphaneleri kullanır:

- `pandas`
- `numpy`
- `matplotlib`
- `scikit-learn`

Kurulum:

```bash
pip install pandas numpy matplotlib scikit-learn
```

---

## Veri İndirme ve Hazırlama

1. Veri setini yukarıdaki linkten indirin.
2. İndirdiğiniz arşivi açın (varsa).
3. CSV dosyanızı bir klasöre koyun.

Kodun mevcut halinde veri yolu şuna sabitlenmiş durumda:

- `/content/drive/MyDrive/traffic_dataset/traffic_density_202501.csv`

Yani Colab + Google Drive üzerinde `MyDrive/traffic_dataset/` klasöründe `traffic_density_202501.csv` aranıyor.

---

## Çalıştırma

### Seçenek A — Google Colab (Önerilen, kod bu ortam için yazılmış)

1. Veri dosyanızı Google Drive’a şu yola koyun:
   - `MyDrive/traffic_dataset/traffic_density_202501.csv`
2. Colab’da `trafik.py` içeriğini bir hücrede çalıştırın ya da dosyayı Colab’a yükleyip çalıştırın.

Kod şu satırlarla Drive’ı bağlar:

- `drive.mount('/content/drive')`

ve ardından CSV’yi okur.

### Seçenek B — Yerel Windows’ta Çalıştırma (Uyarlama Gerekir)

Kod, yerelde doğrudan çalıştırılırsa şu nedenle hata verebilir:

- `from google.colab import drive` (Colab dışı ortamda yoktur)
- Dosya yolu `/content/drive/...` (yalnızca Colab dosya sistemi)

Yerelde çalıştırmak için `trafik.py` içinde şu kısımları uyarlayın:

1. **Colab importu ve Drive mount** satırlarını kaldırın veya yorum satırı yapın.
2. CSV okuma satırındaki glob yolunu yerel yolunuza göre değiştirin.

Örnek (Windows yolu mantığı):

```python
# csv_files = glob.glob("/content/drive/MyDrive/traffic_dataset/traffic_density_202501.csv")
csv_files = glob.glob(r"C:\veri\traffic_dataset\traffic_density_202501.csv")
```

Sonra çalıştırma:

```bash
python trafik.py
```

---

## Kod Ne Yapıyor? (Akış Özeti)

`trafik.py` içindeki ana adımlar:

1. **Veriyi okur ve birleştirir**
   - `glob` ile CSV(ler) bulunur, `pd.concat` ile birleştirilir.
2. **Örnekleme**
   - Performans için veri `sample(10000)` ile 10.000 satıra düşürülür.
3. **Temizlik ve özellik çıkarımı**
   - `dropna()`
   - `DATE_TIME` datetime’a çevrilir
   - Saat ve gün bilgisi türetilir:
     - `HOUR` (0–23)
     - `DAY` (0–6, Pazartesi=0)
4. **Model girdileri**
   - Kullanılan kolonlar:
     - `HOUR`, `DAY`, `LATITUDE`, `LONGITUDE`,
       `MINIMUM_SPEED`, `MAXIMUM_SPEED`, `AVERAGE_SPEED`, `NUMBER_OF_VEHICLES`
5. **Sınıf etiketleme (SPEED_CLASS)**
   - `AVERAGE_SPEED` değerine göre 3 sınıf üretilir:
     - `0`: yoğun (speed < 20)
     - `1`: orta (20 ≤ speed < 40)
     - `2`: akıcı (speed ≥ 40)
6. **Ölçekleme + özellik seçimi + PCA**
   - `StandardScaler`
   - `SelectKBest(k=5, f_classif)`
   - `PCA(n_components=3)`
7. **Sınıflandırma**
   - KNN için `GridSearchCV` ile hiperparametre araması
   - Ek olarak SVM (RBF kernel) ile karşılaştırma
   - Metrikler: Accuracy, Precision, Recall, F1 + Confusion Matrix
8. **Regresyon**
   - RandomForestRegressor ve LinearRegression ile MSE karşılaştırması
9. **Kümeleme**
   - KMeans (k=3) ve AgglomerativeClustering (k=3)
   - Küme özetleri + Silhouette Score + harita benzeri saçılım grafikleri
10. **Grafikler**
   - KNN vs SVM performans bar grafiği
   - Regresyon MSE bar grafiği
   - PCA saçılım grafiği (gerçek sınıflar)
   - (Longitude, Latitude) üzerinde küme görselleştirmeleri

---

## Üretilen Çıktılar

Çalıştırınca konsolda tipik olarak şunlar yazdırılır:

- Bulunan dosyalar ve satır sayısı
- Seçilen özellikler (SelectKBest sonucu)
- PCA explained variance oranları
- KNN metrikleri + confusion matrix
- SVM metrikleri + confusion matrix
- Cross-validation skorları (KNN)
- Regresyon MSE (RF ve LR)
- Küme özetleri ve silhouette skorları

Ayrıca `matplotlib` ile birden çok grafik penceresi/çıktısı üretilir.

---

## Notlar / İpuçları

- **Tek bir ay CSV** yerine birden fazla CSV ile çalışmak isterseniz `glob` desenini genişletebilirsiniz (ör. aynı klasördeki tüm CSV’ler).
- `df.sample(10000)` satırı, veri büyükse çok işe yarar; daha doğru sonuç için artırabilirsiniz (bellek/süre artar).
- `speed_class()` eşikleri (20 ve 40) proje varsayımıdır; farklı eşikler deneyerek sınıflandırma davranışını değiştirebilirsiniz.

---

## Kaynak

- Veri seti: “34 Hourly Traffic Density Data Set” — ULAŞAV: `https://ulasav.csb.gov.tr/dataset/34-hourly-traffic-density-data-set`


