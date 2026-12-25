# YSA-Enerji-Tahmin-Quiz

## Proje Amacı
Akıllı ev ortam sıcaklığı, kişi sayısı, aktif cihaz sayısı ve ortalama kullanım süresine göre günlük enerji tüketimini (kWh) tahmin eden yapay sinir ağı regresyon modeli geliştirmek ve kayıp fonksiyonlarını karşılaştırmak.

## Model Mimarisi
- Giriş katmanı (4 özellik)
- Gizli katmanlar: `Dense(64, relu)` -> `Dense(32, relu)` -> `Dense(16, relu)`
- Çıkış katmanı: `Dense(1, linear)`
- Toplam parametre sayısı: **2.945** (eğitilebilir)
- Eğitim ayarları: Adam (`lr=0.001`), 20 epoch, batch size 32, validation split 0.20, %80/%20 train-test split

## Kullanılan Kayıp Fonksiyonları
- Mean Squared Error (`mse`)
- Mean Absolute Error (`mae`)

## Model Karşılaştırma Sonuçları
| Model | MSE | MAE | RMSE | R² |
| :--- | :---: | :---: | :---: | :---: |
| MSE_Model | 8.2882 | 2.1734 | 2.8789 | 0.7284 |
| **MAE_Model** | **5.3613** | **1.7904** | **2.3155** | **0.8243** |

Bu çalıştırmada sentetik verideki gürültü ve 20 epoch'luk eğitim altında **MAE_Model** tüm metriklerde daha düşük hata ve daha yüksek R² ürettiği için `enerji_tahmin_modeli.keras` olarak kaydedildi.

### Yeniden Yüklenen Model ile Senaryo Tahminleri (`MAE_Model`)
- Senaryo 1: **12.49 kWh**
- Senaryo 2: **15.32 kWh**
- Senaryo 3: **32.74 kWh**

## Repo İçeriği
- `Untitled6.ipynb` (veya `ysa_enerji_tahmin.ipynb`)
- `enerji_veri_seti.csv`
- `enerji_tahmin_modeli.keras`
- `scaler.joblib`
- `kayip_grafikleri.png`
- `gercek_vs_tahmin.png`
- `degerlendirme_cevaplari.md`
```[cite: 3, 4, 5, 6, 7, 8, 10, 11, 13]

Kaydedip GitHub'daki `YSA-Enerji-Tahmin-Quiz` reposuna yükledikten sonra bağlantıyı Google Classroom'a yapıştırıp teslim edebilirsin[cite: 1, 2, 8, 14].