# [OpenCV Windows Kurulumu](https://docs.opencv.org/master/d3/d52/tutorial_windows_install.html)

Windows için her halükarda ***Visual Studio*** kurmak gerekiyor. Hangi sürümü kullanacağınıza karar vermekte acele etmeyin. Azure hesabına üyelik için Microsoft hesabıyla giriş yapmamızı istiyor. Bu adımı hemen yapmak gerekmiyor ancak bir zaman sonra giriş yapmadan kullanıma izin vermiyor.

*Installation by Using the Pre-built Libraries* yöntemi ile derleme yapmadan daha basit ve hızlı bir kurulum yapabilirsiniz. OpenCV'nin temel özelliklerini kullanabileceğiniz bu kurulum türü yeni başlayan kullanıcılar için önerilir.

Kaynak kodundan derleme durumunda ***CMake*** ile derlememiz gerekiyor. Eğer Ubuntu kullanıyorsanız bu iş için hazır kurulum dosyamız mevcut (bkz. *grand_script*).

Koddan derleme durumunda avantajlar:

* `xfeatures2d` (**SURF**, **SIFT**), **OCR** (optik karakter tanıma) gibi ekstra modüllere erişim. Tüm liste şu şekilde: [**`opencv_contrib/modules`**](https://github.com/opencv/opencv_contrib/tree/master/modules)
* Nvidia **CUDA** kütüphaneleri ile GPU kullanımı. Bunlar da ekstra modüllere dahil.
* **TBB** (paralel kodlama), **QT** (çapraz platform GUI geliştirme) gibi kütüphanelerinin entegrasyonu.
* Daha fazla ayar için bkz. [`OpenCV cmake options`](https://github.com/opencv/opencv/blob/41548a091b2cae668f5a91ace0cacc137fffea31/CMakeLists.txt#L203)

***

## [Hazır kurulum ayarları](https://docs.opencv.org/master/d3/d52/tutorial_windows_install.html#tutorial_windows_install_prebuilt)

* OpenCV sürümüne göre hazır derlenmiş dosyayı [SourceForge](https://sourceforge.net/projects/opencvlibrary/files/opencv-win/) veya [GitHub](https://github.com/opencv/opencv/releases) üzerinden indirin. Yanlarında `vc??` formatında önerilen Visual Studio sürümü yazıyor, ona dikkat edin.
<br>[Visual Studio ?? - vc??](https://stackoverflow.com/questions/31188859/what-is-the-difference-between-vc10-vc11-and-vc12-libraries-in-opencv/#answers)
<br>[Visual Studio 15](https://stackoverflow.com/questions/44290672/how-to-download-visual-studio-community-edition-2015-not-2017#answers)
* Çalıştırıp açtıktan sonra [**PATH ayarlama aşamasına**](https://docs.opencv.org/master/d3/d52/tutorial_windows_install.html#tutorial_windows_install_path) geçin.
  * **OPENCV_DIR** örnek komut: `setx -m OPENCV_DIR D:\OpenCV\Build\x64\vc14`
  * `%OPENCV_DIR%\bin` ortam değişkenlerinden [PATH'e ekle](https://docs.alfresco.com/4.2/tasks/fot-addpath.html)
* [**Visual Studio Ayarları**](https://docs.opencv.org/master/dd/d6e/tutorial_windows_visual_studio_opencv.html)
  * Yeni bir proje oluşturun. (Empty Project)
  * *Source Files* sağ tık -> Add -> New Item -> C++ File (main.cpp)
  * Proje sağ tık -> Properties *Configuration:* **Release** x64
  * C/C++ -> General -> Additional Include Directories -> `$(OPENCV_DIR)\..\..\include`
  * Linker -> General -> Additional Library Directories -> `$(OPENCV_DIR)\lib`
  * Linker -> Input -> Additional Dependencies -> `opencv_world???.lib` veya `lib` klasöründe `opencv_*???.lib` şeklindeki tüm dosyaların isimlerini ekleyin.
  * **TBB** yüklediyseniz Intel&reg; Threading Building Blocks -> Use Intel&reg; TBB
  * **Debug** için aynı adımları tekrar yapın ancak bu sefer kütüphane dosyaları `opencv_???d.lib` formatında olması gerekiyor.
  * Projenin bulunduğu klasördeki `.vcxproj` dosyasını kaydedip yeni projelerinizde kullanabilirsiniz.

***

## [Kaynak kodu derlemesi](https://perso.uclouvain.be/allan.barrea/opencv/cmake_config.html)

* GPU sürücülerini yükleyin.
  * Nvidia CUDA ekstra paketleri kullanmayı sağlar.
  * [AMD Radeon](https://community.amd.com/thread/230370)
* Visual Studio için istediğiniz sürümü indirin.
* Derlemek istediğiniz [OpenCV sürümünün](https://github.com/opencv/opencv/releases) ve aynı sürümdeki [ekstra paketlerin](https://github.com/opencv/opencv_contrib/releases) kaynak kodunu indirin.
* CMake uygulamasını açın. (cmake-gui)
  * Kaynak kodunun ve sonuçta derlenmiş dosyaların yazılacağı yolu girin.
<br> Source code: `path/to/opencv`
<br> Binaries: `another/path/to/opencv_build` (yeni klasör)
  * *Configure*
  * [**TBB**](https://software.intel.com/content/www/us/en/develop/tools/threading-building-blocks.html) yüklediyseniz **WITH_TBB** ayarını açın. Yüklemediyseniz [Free Library](https://software.seek.intel.com/performance-libraries) seçeneğinden indirip kurabilirsiniz.
    * *Configure*
    * **TBB_DIR** `C:/Program Files (x86)/IntelSWTools/compilers_and_libraries/windows/tbb/`
<br> bu klasöre göre
<br> **TBB_ENV_INCLUDE** `include`
<br> **TBB_ENV_LIB** `lib/intel64/vc14/tbb.lib`
<br> **TBB_ENV_LIB_DEBUG** `lib/intel64/vc14/tbb_debug.lib`
    * *Configure*
    * **TBB_VEF_FILE** düzgün şekilde geldiyse sonraki adıma geçebilirsiniz.
  * **OPENCV_ENABLE_NONFREE** seçeneğini açın.
  * **OPENCV_EXTRA_MODULES_PATH** `path/to/opencv_contrib/modules`
  * *Configure*
  * Kırmızı renkte ayarlanacak değişken kalmadıktan sonra *Generate* diyerek işlemi tamamlayabilirsiniz.
* Visual Studio ile projeyi açın.
  * **Release** x64 için derlemeyi başlatın. Bu işlem uzun sürecektir.
  * Sonuçta **ALL_BUILD** için `Unable to start program, access is denied.` hatası alıyorsanız dikkate almayın.
  * **INSTALL** için derlemeyi başlatın. Bu derlemeyi ayrıca yapmak gerekiyor.
  * Aynı işlemleri **Debug** x64 için yapabilirsiniz.
* **OPENCV_DIR** `opencv_build/install/x64/vc??` olacak şekilde ***hazır kurulum ayarları*** *PATH* aşamasından devam edin.
