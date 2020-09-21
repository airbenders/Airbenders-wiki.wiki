Yüklenecek sürümü indir.

https://github.com/PX4/Firmware/releases

Pixhawk 2.4.8 -> px4fmu-v3

QGroundControl Firmware sekmesi ile yazılımı Pixhawk'a yükle.
Eğer Pixhawk açılmıyorsa (mavi ışık gelmiyorsa) USB ile terminalden yüklemek mümkün.

    $ python ~/src/Firmware/Tools/px_uploader.py ~/Downloads/px4fmu-v3_default.px4 --port /dev/ttyACM0

Sonrasında yapılması gereken adımlar:

- Airframe (örn. Generic Quadcopter) -> reboot

- Safety -> Failsafe Action -> Land mode (Bu çok önemli, o yüzden başta yazdım.)

- Sensors
  - Gyroscope
  - Accelerometer
  - Level horizon
  - Compass kalibrasyonunu GPS taktıktan sonra tekrar yapmak gerekiyor. O yüzden Arm testi alana kadar sonraya bırakılabilir.

- Radio
  - Kumanda ile RC'nin bağlandığından emin ol. (RC yeşil yanıp sönmeli.) Eğer bağlanmıyorsa veya tüm kanalları görmüyorsa bind ayarı veya kumanda ilk kurulumu için ilgili wikiye başvurabilirsin.
  - Calibrate (Servo ters bağlıysa ters kalibre etmeyin! Otonom kumanda ayarına bakmıyor.)

- Flight modes
  - Mod değiştirme -> soldaki tuş (3 mod ayarlı)
    - 1 -> Stabilized
    - 4 -> Offboard / Auto
    - 6 -> Position / PosHold
  - Emergency Kill switch channel -> sağdaki tuş
  - Arm switch channel -> sol çubuk
  - Offboard switch channel -> sağ çubuk (Bunu kesinlikle otonom denemesi için kullanmayın! Yalnızca Rpi'yi gördüğünü anlamak için yeşil veya kırmızı ışıkla verdiği tepkiye bakılabilir. Bu tuşla otonoma geçilmesi durumunda geri manuele almak için bunu kapatıp mod değiştirme tuşuyla değişiklik yapılması gerek. O kadar hızlı tepki vermek mümkün olmayabilir.)

- Power
  - ESC kalibrasyonu

- Parameters
  - Otonom bağlantı için TELEM2 baud rate: 921600
    https://docs.px4.io/master/en/peripherals/mavlink_peripherals.html#example
    Parametreyi bulamazsanız sitedeki versiyonu kontrol edin.
  - Diğer sensörler için: https://docs.px4.io/master/en/sensor/
