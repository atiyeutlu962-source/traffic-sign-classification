🚦 Traffic Sign Classification with CNN

📌 Projenin Amacı

Bu proje, farklı trafik işaretlerini içeren görüntüleri derin öğrenme (CNN - Convolutional Neural Network) mimarisi kullanarak sınıflandırmayı amaçlamaktadır. Amaç, görüntü tabanlı sınıflandırma modellerinin nasıl geliştirilebileceğini ve optimize edilebileceğini göstermektir.


---

📊 Veri Seti

Kaynak: Kaggle – Traffic Signs Preprocessed Dataset

Görüntü Boyutu: 32x32 piksel

Sınıf Sayısı: 43 farklı trafik işareti

Veri Dağılımı: Eğitim, doğrulama ve test setlerine ayrılmıştır.



---

🧪 Yöntemler

Veri Ön İşleme: Görseller yeniden boyutlandırıldı, normalize edildi.

Veri Artırma: Rotation, Zoom, Flip, Brightness gibi teknikler uygulandı.

Model: CNN mimarisi ile özel katmanlar tasarlandı.

Transfer Learning: Önceden eğitilmiş modeller ile karşılaştırmalar yapıldı.

Değerlendirme: Accuracy/Loss grafiklerinin çizimi, Confusion Matrix ve Classification Report üretildi.



---

📈 Sonuçlar

CNN modeli, trafik işaretlerini yüksek doğrulukla sınıflandırmıştır.

Küçük veri seti nedeniyle overfitting olasılığı gözlenmiştir.

Daha geniş ve çeşitlendirilmiş veri setleri ile performansın artırılması önerilmektedir.



---

📊 Kullanılan Teknolojiler

Python 3.x

TensorFlow / Keras

OpenCV

Scikit-learn

Matplotlib / Seaborn



---

📎 Kaggle Notebook

👉 Notebooku burada inceleyin
https://www.kaggle.com/code/atiyeutlu/notebook5e29ac5cb3
