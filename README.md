# OpenCV ile Bilgisayarlı Görü Uygulamaları

Bu depo, **IYC Tech Workshop - OpenCV ile Bilgisayarlı Görü** eğitim serisi kapsamında geliştirilen Python ve OpenCV uygulamalarını içermektedir.

## 📂 İçerik ve Ders Örnekleri

| Dosya Adı | İçerik / Konu |
| :--- | :--- |
| `ders1.py` | OpenCV kurulumu, görüntü okuma, boyutlandırma ve temel pencere işlemleri |
| `ders2.py` | Renk uzayları (BGR, RGB, Gri Tonlama) ve temel piksel manipülasyonları |
| `_3_Ders.py` | ROI (İlgi Alanı) seçimi, sadece seçili alanı bulanıklaştırma (`GaussianBlur`), döndürme (`warpAffine`) ve 2x dijital zoom |
| `_4_Ders.py` | NumPy taşma vs. `cv2.add` doyma aritmetiği, canlı filigran (watermark) ekleme, saydamlık ve parlaklık ayarı |
| `_5_Ders.py` | Canlı/video görüntüde Canny kenar algılama ve renkli kenar bindirme, `VideoWriter` ile `mp4v` video kaydı |
| `_6_Ders.py` | Histogram çizimi ve istatistiksel analiz (ortalama ve standart sapma ile karanlık, parlak, düşük kontrast, normal teşhisi) |
| `_7_Ders.py` | Kontrast iyileştirme yöntemleri: germe (`normalize`), histogram eşitleme (`equalizeHist`), `CLAHE` ve renkli görüntüde LAB + CLAHE uygulaması |
| `_8_Ders.py` | Canlı/video görüntüde orijinal, germe, eşitleme ve CLAHE yöntemlerinin canlı histogram ile interaktif karşılaştırması |
| `_9_Ders.py` | Gaussian ve tuz-biber gürültüsü üretimi, Ortalama/Gauss/Medyan filtrelerinin `PSNR` (dB) metriği ile karşılaştırılması |
| `_10_ders.py` | Canlı/video görüntüde gürültü temizleme (blur, Gauss, medyan, bilateral), çekirdek boyutu ayarı ve Laplacian keskinlik ölçümü |
| `_11_ders.py` | Görüntü bulanıklaştırmanın gürültü üzerindeki etkisi, Sobel X/Y yönlü türev ve farklı eşik değerleriyle Canny kenar algılama |
| `_12_ders.py` | Canlı/video görüntüde sabit eşikleme, Otsu otomatik eşikleme ve adaptif eşikleme (`GAUSSIAN` / `MEAN`) karşılaştırması |
| `_13_Ders.py` | Morfolojik işlemler: aşınma (`erode`), genişleme (`dilate`), açma (`MORPH_OPEN`) ve kapama (`MORPH_CLOSE`) ile parça/delik analizi |
| `_14_Ders.py` | HSV renk uzayında kaydırıcılarla canlı renk maskeleme, merkezden renk öğrenme (kırmızı sarmal aralık desteği) ve morfolojik temizleme |
| `_15_Ders.py` | Kontur bulma (`findContours`), alan filtresi, sınırlayıcı kutu (`boundingRect`), en/boy oranı ve ağırlık merkezi (`moments`) hesaplama |
| `_16_Ders.py` | Merkez tabanlı nesne takibi (`MerkezIzleyici` ile ID atama, yörünge izi) ve çizgi geçiş sayacı (`CizgiSayaci`) |
| `_17_Ders.py` | `customtkinter` ile koyu temalı masaüstü arayüzü; video/kamera oynatma, fareyle ROI çizimi, canlı rapor, ekran görüntüsü ve video kaydı |
| `_18_Ders.py` | KVKK kapsamında Haar Cascade ile yüz ve kontur tabanlı plaka adayı tespiti; blur, mozaik ve düz kapatma ile anonimleştirme |
| `_19_Ders.py` | Su üstü hedef tespiti (LAB/CLAHE dengeleme ve ufuk çizgisi kırpma ile); renk, hareket (`MOG2`) ve kesişim maskesi yöntemleri |
| `_20_ders.py` | Otonom karar destek sistemi: hedef takibi, komut üretimi (`SOLA DON`/`SAGA DON`/`ILERI GIT`), hız/mesafe kalibrasyonu, yasak bölge ihlal alarmı ve `telemetri.json` kaydı |
| `_21_ders.py` | `ultralytics` (YOLOv8) ile canlı/video/resim nesne tespiti, trafik sınıfları filtreleme, güven eşiği deneyi ve model hız kıyası |
| `_22_ders.py` | YOLOv8 ve ByteTrack (`lap`) ile gerçek zamanlı trafik ve şerit yoğunluğu analizi, araç sayımı ve `trafik_analizi.json` raporu |

## 🛠️ Kullanılan Teknolojiler ve Kütüphaneler
* **Python 3**
* **OpenCV (`opencv-python`)**
* **NumPy**
* **CustomTkinter (`customtkinter`) & Pillow (`PIL`)**
* **Ultralytics (`ultralytics` / YOLOv8)**
* **LAP (`lap` / ByteTrack nesne takibi için)**

## 🚀 Kurulum ve Çalıştırma
```bash
pip install opencv-python numpy customtkinter pillow ultralytics lap
python _20_ders.py
```

## 📄 Lisans
Bu proje **MIT License** altında lisanslanmıştır.

