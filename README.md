# Brain Tumor MRI Classification (ResNet18)

Deep learning model that classifies brain MRI scans into four classes: **glioma**, **meningioma**, **no tumor** and **pituitary tumor**.
This was my graduation project. The follow-up study that compares three larger CNN backbones is in
[brain-tumor-mri-cnn-comparison](https://github.com/oakin03/brain-tumor-mri-cnn-comparison).

## Approach
- **Model:** ImageNet-pretrained ResNet18 used as a frozen feature extractor, with a new `512 → 128 → 4` fully connected head
- **Preprocessing:** resize to 224×224, random horizontal flip, random rotation (±10°), ImageNet normalisation
- **Training:** Adam (lr = 0.001), cross-entropy loss, batch size 16, 20 epochs. The best checkpoint is saved as `best_model.pth`
- **Evaluation:** accuracy and loss curves, confusion matrix, per-class precision / recall / F1

## Results
Recorded in the notebook on the 1,311-image Testing split:

| Metric | Value |
|---|---|
| Final validation accuracy (epoch 20) | **93.44%** |
| Best validation accuracy | **94.51%** |

## Dataset
[Brain Tumor MRI Dataset](https://www.kaggle.com/datasets/masoudnickparvar/brain-tumor-mri-dataset) (Kaggle), 7,023 images in 4 classes.
It is not included in this repository. Download it and place it as:

```
data/
├── Training/   glioma/ meningioma/ notumor/ pituitary/
└── Testing/    glioma/ meningioma/ notumor/ pituitary/
```

## Getting started
```bash
pip install -r requirements.txt
jupyter notebook notebooks/brain_tumor_classification_resnet18.ipynb
```

## Project structure
```
notebooks/brain_tumor_classification_resnet18.ipynb   training and evaluation notebook
requirements.txt                                       Python dependencies
```

---

# Beyin Tümörü MRI Sınıflandırma (ResNet18)

Beyin MRI görüntülerini dört sınıfa ayıran bir derin öğrenme modeli: **glioma**, **meningioma**, **tümör yok** ve **hipofiz tümörü**.
Bu proje benim bitirme projemdi. Üç farklı CNN mimarisini karşılaştıran devam çalışması
[brain-tumor-mri-cnn-comparison](https://github.com/oakin03/brain-tumor-mri-cnn-comparison) reposunda.

## Yöntem
- **Model:** ImageNet üzerinde önceden eğitilmiş ResNet18, dondurulmuş öznitelik çıkarıcı olarak kullanıldı. Üzerine yeni bir `512 → 128 → 4` sınıflandırıcı katmanı eklendi
- **Ön işleme:** 224×224 boyutlandırma, rastgele yatay çevirme, rastgele döndürme (±10°), ImageNet normalizasyonu
- **Eğitim:** Adam (lr = 0.001), cross-entropy kaybı, batch boyutu 16, 20 epoch. En iyi model `best_model.pth` olarak kaydediliyor
- **Değerlendirme:** doğruluk ve kayıp grafikleri, karmaşıklık matrisi, sınıf bazında precision / recall / F1

## Sonuçlar
Notebook'ta kayıtlı, 1.311 görsellik Testing bölümü üzerinde:

| Metrik | Değer |
|---|---|
| Son doğrulama doğruluğu (20. epoch) | **%93,44** |
| En iyi doğrulama doğruluğu | **%94,51** |

## Veri seti
[Brain Tumor MRI Dataset](https://www.kaggle.com/datasets/masoudnickparvar/brain-tumor-mri-dataset) (Kaggle), 4 sınıfta 7.023 görsel.
Veri seti repoya dahil değil. İndirip yukarıdaki `data/` yapısına yerleştirin.

## Çalıştırma
```bash
pip install -r requirements.txt
jupyter notebook notebooks/brain_tumor_classification_resnet18.ipynb
```
