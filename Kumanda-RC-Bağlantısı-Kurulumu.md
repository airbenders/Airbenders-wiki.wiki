Burada bahsedilen ayarlar aşağıdaki konfigürasyon için gerçekleştirilmiş olup model değişikliklerinde yine benzer adımların yapılması gerektiği öngörülmektedir.

Verici kumanda modeli: Taranis Q X7
<br> Alıcı modeli: FrSky X8R

Öncelikle alıcı ile vericinin bağlanması için [burada gösterildiği gibi](https://youtu.be/1IYg5mQdLVI) *bind* ayarını yapıyoruz.

* F/S tuşuna basılı tutarken alıcıya güç ver.
* Turuncu ışık yanıyorsa alıcı istediğimiz moda girmiştir.
* Vericide sırasıyla şunları yapıyoruz:
  * **MENU** - Model menüsü -> **PAGE** -> Seçili modelin ayarları
  * Burada isimlendirme yapabilirsiniz.
  * Listenin altında Internal RF Mode -> D16 seçiyoruz.
  * RxNum yanında `01[Bnd][Rng]` yazıyor olmalı. Burada `[Bnd]` *bind* ayarı oluyor. Ona basıp alıcıyla vericiyi eşleştiriyoruz. Bu esnada kumandanın ötmesi gerekiyor. Kumanda yeşil-turuncu yanıp sönüyorsa bağlanmış demektir. Bu durumda **EXIT** ile çıkabilirsiniz.
  * RC'nin ilk portuna servo bağlayıp kumanda ile bağlandığını test edebilirsiniz.

Bu aşamadan sonra eğer kumanda ilk kez kuruluyorsa [burada anlatıldığı üzere](https://docs.px4.io/master/en/config/flight_mode.html#single-channel-setup-instructional-example) **mixer** ayarını yapmak gerekiyor.

* **MENU** -> model seç -> **PAGE** -> SETUP
* **PAGE** -> HELI SETUP -> **PAGE** -> FLIGHT MODES -> **PAGE** -> INPUTS -> **PAGE** -> MIXER
* MIXER sayfasına geldiğimizde ilk 4 kanalı ayarlanmış görüyoruz.
* 5-10 arası kanallara tuşları atamamız gerekiyor.
* Örnek: CH5 -> **ENTER** -> Source -> **ENTER** -> Atamak istediğiniz tuşu hareket ettirin.
* Bir yandan GCS üzerinden o tuşların atandığını teyit edebilirsiniz.
* Silmek istediğiniz kanal için **ENTER** tuşuna basılı tutarak *Delete* seçebilirsiniz.
