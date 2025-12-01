Brain Tumor Classification

## 1. Yöntem

Bu çalışmada kullanılan veri seti, ön işleme adımları, derin öğrenme mimarileri (ResNet50 ve EfficientNet-B0), geliştirilmiş stratejiler (veri artırma, sınıf ağırlıklandırması, t-SNE görselleştirme, Triplet Loss) ve model değerlendirme süreçleri detaylı biçimde açıklanmıştır.

---

## 2. Veri Seti ve Sınıf Dağılımı

- Kullanılan veri seti: **Brain Tumor MRI Dataset** (Kaggle, Masoud Nickparvar)
- Sınıflar: Glioma, Meningioma, Pituitary, No Tumor
- Görüntü Sayısı: Her kategori için yaklaşık 1500 MR kesiti
- Klasör Yapısı:  
  Training/ (eğitim + doğrulama)
  Testing/ (test)

yaml
Kodu kopyala

- Training klasöründeki verilerin %80’i eğitim, %20’si doğrulama için ayrılmıştır.
- PyTorch `ImageFolder` yapısı ile veri yüklenmiştir.

---

## 3. Görüntü Ön İşleme ve Augmentasyon

- **Ölçeklendirme ve Kırpma:** 224×224 piksel
- **Normalize İşlemi:** ImageNet ortalama ve standart sapma değerleri
- **Artırma Teknikleri:**
  - RandomResizedCrop
  - RandomHorizontalFlip, RandomVerticalFlip
  - Döndürme ±15°
  - ColorJitter (parlaklık, kontrast, doygunluk)
  - CLAHE ile lokal kontrast iyileştirmesi

---

## 4. Kullanılan Derin Öğrenme Modelleri

### 4.1 ResNet50

- 50 katmanlı, residual block yapısı
- ImageNet ön eğitimli ağırlıklar
- Son katman 4 sınıfa uygun olarak yeniden düzenlendi
- ~25 milyon parametre

### 4.2 EfficientNet-B0

- Derinlik, genişlik ve çözünürlük optimize edilmiş CNN
- ImageNet ön eğitimli ağırlıklar
- Son katman 4 sınıfa uygun
- ~5.3 milyon parametre, daha hafif ve verimli

---

## 5. Eğitim Parametreleri

| Parametre     | ResNet50         | EfficientNet-B0  |
| ------------- | ---------------- | ---------------- |
| Optimizer     | Adam             | Adam             |
| Loss          | CrossEntropyLoss | CrossEntropyLoss |
| Epoch         | 15               | 20               |
| Batch         | 32               | 32               |
| Learning Rate | 0.001            | 0.0001           |
| Scheduler     | StepLR (7,0.1)   | StepLR (7,0.1)   |

- PyTorch kullanıldı, eğitim ve doğrulama doğruluk/kayıp izleme
- En iyi model ağırlıkları kaydedildi

---

## 6. Özellik Haritaları ve Açıklanabilirlik

- Grad-CAM ile layer4.2.conv2 ve conv1 aktivasyon haritaları
- Glioma sınıfına özel yorumlar

---

## 7. t-SNE ile Özellik Uzayı Görselleştirme

- Yüksek boyutlu özellik vektörleri t-SNE ile 2 boyuta indirildi
- Sınıflar arası ayrım görselleştirildi

---

## 8. Triplet Loss ile Derin Özellik Öğrenimi

- Anchor, positive, negative üçlüleri ile gömülü uzayda öğrenme
- EfficientNet-B0 embedding ağı
- k-NN ile sınıflandırma ve t-SNE görselleştirme

---

## 9. Model Değerlendirme

- Test veri seti üzerinde: Accuracy, Precision, Recall, F1-Score, Confusion Matrix, ROC ve AUC
- Triplet Loss + k-NN ile embedding temelli analiz
- Ensemble yöntemi ile test doğruluğu %99

| Metrik              | ResNet50 | EfficientNet-B0 (Triplet+kNN) |
| ------------------- | -------- | ----------------------------- |
| Accuracy            | 0.984    | 0.990                         |
| Macro Precision     | 0.98     | 0.99                          |
| Macro Recall        | 0.98     | 0.99                          |
| Macro F1-Score      | 0.98     | 0.99                          |
| Glioma F1-Score     | 0.98     | 0.99                          |
| Meningioma F1-Score | 0.97     | 0.99                          |
| No Tumor F1-Score   | 0.99     | 1.00                          |
| Pituitary F1-Score  | 1.00     | 1.00                          |
| Test Loss           | 0.0711   | -                             |
| Support             | 1311     | 1311                          |

---

## 10. Sonuç ve Öneriler

- EfficientNet-B0, ResNet50’ye göre daha yüksek doğruluk ve daha verimli
- CLAHE, Grad-CAM ve t-SNE teknikleri model açıklanabilirliğini artırdı
- Triplet Loss + kNN ile sınıflar arası ayrım güçlendirildi
- Mobil ve düşük kaynaklı klinik uygulamalar için EfficientNet-B0 uygun
