# [OpenCV Windows Kurulumu](https://docs.opencv.org/master/d3/d52/tutorial_windows_install.html)

Windows için her halükarda ***Visual Studio*** kurmak gerekiyor. Hangi sürümü kullanacağınıza karar vermekte acele etmeyin. Azure hesabına üyelik için Microsoft hesabıyla giriş yapmamızı istiyor. Bu adımı hemen yapmak gerekmiyor ancak bir zaman sonra giriş yapmadan kullanıma izin vermiyor.

*Installation by Using the Pre-built Libraries* yöntemi ile derleme yapmadan daha basit ve hızlı bir kurulum yapabilirsiniz. OpenCV'nin temel özelliklerini kullanabileceğiniz bu kurulum türü yeni başlayan kullanıcılar için önerilir.

Kaynak kodundan derleme durumunda ***CMake*** ile derlememiz gerekiyor. Eğer Ubuntu kullanıyorsanız bu iş için hazır kurulum dosyamız mevcut (bkz. *grand_script*).

Her iki durumda da Visual Studio projesini (.sln, .vcxproj) **yönetici izni gerektirmeyecek şekilde** "C:\\" dışında tutmanız önerilir. ("D:\\" veya *Documents* olabilir mesela)

Koddan derleme durumunda avantajlar:

* `xfeatures2d` (SURF, SIFT), `OCR` (optik karakter tanıma) gibi ekstra modüllere erişim. Tüm liste şu şekilde: [opencv_contrib/modules](https://github.com/opencv/opencv_contrib/tree/master/modules)
* Nvidia `CUDA` kütüphaneleri ile GPU kullanımı. Bunlar da ekstra modüllere dahil.
* `TBB` (paralel kodlama), `QT` (çapraz platform GUI geliştirme) gibi kütüphanelerinin entegrasyonu.
* Daha fazla ayar için bkz. [`OpenCV cmake options`](https://github.com/opencv/opencv/blob/41548a091b2cae668f5a91ace0cacc137fffea31/CMakeLists.txt#L203)

***

## [Hazır kurulum ayarları](https://docs.opencv.org/master/d3/d52/tutorial_windows_install.html#tutorial_windows_install_prebuilt)

* OpenCV sürümüne göre hazır derlenmiş dosyayı [buradan indirin](https://sourceforge.net/projects/opencvlibrary/files/opencv-win/). Yanlarında önerilen Visual Studio sürümü yazıyor.
<br>[Visual Studio ?? - vc??](https://stackoverflow.com/questions/31188859/what-is-the-difference-between-vc10-vc11-and-vc12-libraries-in-opencv/#answers)
<br>[Visual Studio 15](https://stackoverflow.com/questions/44290672/how-to-download-visual-studio-community-edition-2015-not-2017#answers)
* Çalıştırıp açtıktan sonra [**PATH ayarlama aşamasına**](https://docs.opencv.org/master/d3/d52/tutorial_windows_install.html#tutorial_windows_install_path) geçin.
  * **OPENCV_DIR** örnek komut: `setx -m OPENCV_DIR D:\OpenCV\Build\x64\vc14`
  * `%OPENCV_DIR%\bin` ortam değişkenlerinden [PATH'e ekle](https://docs.alfresco.com/4.2/tasks/fot-addpath.html)
* [**Visual Studio Ayarları**](https://docs.opencv.org/master/dd/d6e/tutorial_windows_visual_studio_opencv.html)
  * ***local*** (kolay olan) veya **global** metotlardan biri seçilebilir.
  * *new Property Sheet*
  * Additional Include Directories -> `$(OPENCV_DIR)\..\..\include`
  * Additional Library Directories -> `$(OPENCV_DIR)\lib`
  * `opencv_world343.lib`

***

## Kaynak kodu derlemesi

...
