# Müşteri Segmentasyonu (K-means + PCA)

`Proje Listesi` — Hızlı Kazanımlar (~1 gün) bölümündeki ilk proje.

## Amaç

Etiketsiz müşteri verisinden (demografi + harcama davranışı) K-means kümeleme ve PCA ile anlamlı müşteri segmentleri çıkarmak.

## Kazandırdığı beceriler

- Unsupervised learning
- Clustering (K-means)
- PCA (boyut indirgeme)

## Kurulum

```bash
python -m venv venv
source venv/bin/activate  # Windows: venv\Scripts\activate
pip install -r requirements.txt
jupyter notebook notebooks/01_musteri_segmentasyonu.ipynb
```

## Veri

Bkz. [`data/README.md`](data/README.md). Önerilen veri seti: [Mall Customer Segmentation Data (Kaggle)](https://www.kaggle.com/datasets/vjchoudhary7/customer-segmentation-tutorial-in-machine-learning).

## Yapı

```
musteri-segmentasyonu/
├── data/                 # Ham veri (CSV) — Kaggle'dan indirip buraya koy
├── notebooks/
│   └── 01_musteri_segmentasyonu.ipynb   # Ana analiz notebook'u
├── requirements.txt
└── README.md
```

## Yöntem

1. Keşifsel veri analizi (EDA)
2. Özellik seçimi ve ölçeklendirme (`StandardScaler`)
3. PCA ile boyut indirgeme
4. Elbow method + silhouette score ile optimal küme sayısını bulma
5. K-means ile kümeleme
6. Kümelerin görselleştirilmesi ve yorumlanması

## Bulgular

K-means (k=5) + PCA (2 bileşen, açıklanan varyans ~%77.6) ile 5 net müşteri segmenti bulundu. PCA loadings'ine göre PC1 yaş-harcama skoru dengesini, PC2 ise neredeyse saf geliri temsil ediyor.

*(Buraya `notebooks/01_musteri_segmentasyonu.ipynb` içindeki PCA scatter plot görselini ekle — GitHub'a yüklerken görsel olarak da göstermek işverene daha çok şey anlatır.)*

- **Küme 1 — Tutumlu / Temkinli** (Yaş ~54, Gelir ~44k, Harcama ~39): Orta yaş üstü, geliri fena değil ama harcamaya isteksiz. Öneri: güven ve kalite odaklı iletişim; küçük adımlarla harcamayı teşvik eden sadakat/puan programı.
- **Küme 2 — Standart** (Yaş ~31, Gelir ~62k, Harcama ~53): Müşteri tabanının büyük kısmını oluşturan "ortalama" grup. Öneri: genel kampanyalar + çapraz satış (cross-sell) fırsatları.
- **Küme 3 — Mantıklı Yüksek Gelirli** (Yaş ~43, Gelir ~89k, Harcama ~19): Harcama potansiyeli yüksek ama mağazadan tatmin olmuyor. Öneri: neden harcamadıklarını anlamak, kişiselleştirilmiş teklif ve VIP davetiyle Küme 4'e taşımaya çalışmak.
- **Küme 4 — Hedef / VIP** (Yaş ~32, Gelir ~91k, Harcama ~83): En değerli segment. Öneri: sadakat programı, öncelikli erişim, kişiye özel hizmetle elde tutma önceliği.
- **Küme 5 — Dürtüsel Harcayıcı** (Yaş ~25, Gelir ~28k, Harcama ~74): Düşük gelir, yüksek harcama — riskli bir profil. Öneri: taksit/esnek ödeme seçenekleri, trend ve sosyal medya odaklı kampanyalar.

## Notlar

Proje Listesi'ndeki kurala uy: bu projeyi bitirip README'yi doldurmadan, görselleri eklemeden ve GitHub'a yüklemeden bir sonraki projeye geçme.
