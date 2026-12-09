# Türkçe Yazılım Gereksinimi ve Görev Başlıklarının Sınıflandırılması

**BİL482 Doğal Dil İşleme Dersi Dönem Projesi**  
**Hazırlayan:** Abdülhalık Enes Bakkal (22120205008)  
**Ders Sorumlusu:** Dr. Öğr. Üyesi Ertürk ERDAĞI  
**Kurum:** İstanbul Medeniyet Üniversitesi – Bilgisayar Mühendisliği Bölümü  

---

## Proje Özeti

Bu projede, çevik yazılım geliştirme süreçlerinde kullanılan görev takip sistemlerindeki (Jira, GitHub Issues, GitLab, Azure DevOps vb.) Türkçe görev başlıklarının **Bug**, **Improvement**, **New Feature** ve **Task** olmak üzere dört sınıfa otomatik olarak sınıflandırılması hedeflenmiştir.

Açık erişimli Apache Jira veri setinden her sınıftan 1.000 adet olmak üzere toplam 4.000 dengeli kayıt örneklenmiş, `Helsinki-NLP/opus-mt-tc-big-en-tr` makine çevirisi modeli ile Türkçeye aktarılmıştır. Temizlik sonrası elde edilen **3.999 geçerli kayıt** (`SEED=42`, katmanlı `%80 Eğitim / %10 Doğrulama / %10 Test`) üzerinde üç geleneksel makine öğrenmesi modeli ile üç ön-eğitimli Transformer mimarisi karşılaştırmalı olarak değerlendirilmiştir.

---

## Deneysel Sonuçlar (Test Kümesi — 400 Kayıt)

| Sıra | Model | Accuracy | Macro Precision | Macro Recall | Macro F1 | Weighted F1 | MCC | Cohen Kappa | Eğitim Süresi |
| :---: | :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| **1** | **DistilBERTurk (~66M)** | **0,5950** | **0,6127** | **0,5950** | **0,5957** | **0,5957** | **0,4638** | **0,4600** | **136,8 sn** |
| **2** | **BERTurk (~110M)** | 0,5875 | 0,6020 | 0,5875 | 0,5824 | 0,5824 | 0,4572 | 0,4500 | 193,3 sn |
| **3** | **XLM-RoBERTa (~270M)** | 0,5725 | 0,5725 | 0,5725 | 0,5675 | 0,5675 | 0,4321 | 0,4300 | 431,0 sn |
| **4** | **TF-IDF + Logistic Regression** | 0,5700 | 0,5690 | 0,5700 | 0,5654 | 0,5654 | 0,4286 | 0,4267 | < 1 sn |
| **5** | **TF-IDF + Linear SVM** | 0,5600 | 0,5580 | 0,5600 | 0,5548 | 0,5548 | 0,4153 | 0,4133 | < 1 sn |
| **6** | **TF-IDF + Multinomial NB** | 0,5300 | 0,5282 | 0,5300 | 0,5279 | 0,5279 | 0,3739 | 0,3733 | < 1 sn |

### Öne Çıkan Bulgular
- **Transformer Üstünlüğü:** İnce ayar yapılan üç Transformer mimarisi, geleneksel TF-IDF tabanlı modelleri tüm metriklerde geride bırakmıştır.
- **Doğruluk ve Verimlilik Lideri:** 6 katmanlı damıtılmış Türkçe mimari **DistilBERTurk**, %59,50 doğruluk ve 0,5957 Macro F1 ile birinci olurken, en yakın rakibi BERTurk'ten daha hızlı ve XLM-RoBERTa'dan ~3,15 kat daha kısa sürede eğitilmiştir.
- **Yorumlanabilirlik ve Canlı Test:** T-SNE `[CLS]` görselleştirmesi, karışıklık matrisleri, N-gram ağırlıkları ve WordPiece vs. SentencePiece tokenizer karşılaştırması ile karar mekanizmaları incelenmiş; sıfırdan yazılan 8 özgün Türkçe Jira başlığında DistilBERTurk **8/8 (%100)** tam isabet sağlamıştır.

---

## Depo Yapısı

```text
nlp-software-issue-classification-tr/
├── jira_en_4000.csv                # Örneklenen İngilizce Apache Jira başlıkları
├── jira_tr_4000.csv                # OPUS-MT ile Türkçeye çevrilmiş ana veri seti
├── notebooks/
│   ├── 01_data_preparation.ipynb   # Örnekleme ve makine çevirisi defteri
│   └── 02_nlp_classification.ipynb # EDA, 6 model eğitimi, T-SNE ve hata analizi
├── reports/
│   ├── figures/                    # EDA, model karşılaştırma, loss, confusion matrix ve T-SNE grafikleri
│   ├── rapor.pdf                   # Dönem projesi final raporu (IEEE formatı)
│   ├── sunum.pdf                   # 10 dakikalık proje sunumu (PDF)
│   └── sunum.pptx                  # Proje sunumu (PowerPoint)
├── LICENSE                         # Apache License 2.0
└── README.md
```

---

## Tekrarlanabilirlik

- Tüm deneyler Google Colab **NVIDIA Tesla T4 GPU** ortamında `SEED=42`, `batch_size=16`, `max_length=128` ve `FP16` karma duyarlılık ayarlarıyla yürütülmüştür.
- `notebooks/02_nlp_classification.ipynb` defteri, `jira_tr_4000.csv` dosyasını doğrudan bu deponun Raw URL'sinden çekerek Google Colab üzerinde baştan sona çalıştırılabilir.
