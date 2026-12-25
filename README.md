# YSA-Enerji-Tahmin-Quiz

## Proje Amacı
Akıllı ev ortam sıcaklığı, kişi sayısı, aktif cihaz sayısı ve ortalama kullanım süresine göre günlük enerji tüketimini (kWh) tahmin eden yapay sinir ağı regresyon modeli geliştirmek ve kayıp fonksiyonlarını karşılaştırmak[cite: 5].

## Model Mimarisi
- Giriş katmanı (4 özellik)[cite: 5, 7, 10]
- Gizli katmanlar: `Dense(64, relu)` -> `Dense(32, relu)` -> `Dense(16, relu)`[cite: 7, 10]
- Çıkış katmanı: `Dense(1, linear)`[cite: 7, 10]
- Toplam parametre sayısı: **2.945** (eğitilebilir)[cite: 10]
- Eğitim ayarları: Adam (`lr=0.001`), 20 epoch, batch size 32, validation split 0.20, %80/%20 train-test split[cite: 3, 6, 10]

## Kullanılan Kayıp Fonksiyonları
- Mean Squared Error (`mse`)[cite: 3, 10]
- Mean Absolute Error (`mae`)[cite: 3, 10]

## Model Karşılaştırma Sonuçları
| Model | MSE | MAE | RMSE | R² |
| :--- | :---: | :---: | :---: | :---: |
| MSE_Model | 8.2882 | 2.1734 | 2.8789 | 0.7284 |
| **MAE_Model** | **5.3613** | **1.7904** | **2.3155** | **0.8243**[cite: 10]

Bu çalıştırmada **MAE_Model** tüm test metriklerinde daha iyi sonuç verdiği için `enerji_tahmin_modeli.keras` olarak kaydedildi[cite: 4, 10].

### Senaryo Tahminleri (`MAE_Model`)
- Senaryo 1: **12.49 kWh**[cite: 10]
- Senaryo 2: **15.32 kWh**[cite: 10]
- Senaryo 3: **32.74 kWh**[cite: 10]

## Repo İçeriği
- `Untitled6.ipynb`[cite: 11, 13, 18]
- `enerji_veri_seti.csv`[cite: 6, 12, 18]
- `enerji_tahmin_modeli.keras`[cite: 4, 12, 18]
- `scaler.joblib`[cite: 12, 18]
- `kayip_grafikleri.png`[cite: 12, 18]
- `gercek_vs_tahmin.png`[cite: 12, 18]
- `degerlendirme_cevaplari.md`[cite: 2, 8]
