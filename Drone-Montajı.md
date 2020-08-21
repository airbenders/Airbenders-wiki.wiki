## Offboard Bağlantısı Kurulumu

https://dev.px4.io/en/companion_computer/pixhawk_companion.html

Bu siteden PX4 sürümünü seçin. 1.8 sürümünde `SYS_COMPANION` değişkenini ayarlamak gerekirken 1.9 sürümünde `MAV_1_CONFIG` parametresini ayarlamak gerekiyor.

Kablolama aşağıdaki şekilde. ***+5V pinini bağlamıyoruz!***

![RPi-Pixhawk Kablolama](https://discuss.ardupilot.org/uploads/default/original/2X/f/f837b6b1116ec02c3490e34035c2f09da5a62936.jpg)

---

## Preflight Hataları

[PX4 Documentation](https://docs.px4.io/en/flying/pre_flight_checks.html)

Örneğin `COMPASS SENSORS INCONSISTENT` hatası alınıyorsa `COM_ARM_MAG` değişkenini `0.15`'ten `0.5`'e artırmak sorunu çözecektir.

Compass kalibrasyonu GPS yeni takıldığında tekrar yapılması gerekiyor.

Sık karşılaşılan hatalar ve gerekli kalibrasyonlar:

  - `MAG SENSORS INCONSISTENT`: Compass
  - `EKF HIGH IMU ACCEL BIAS`: Accelerometer

---

### Soket Değiştirilmesi

[![Soket Değiştirilmesi](https://img.youtube.com/vi/0G7iIwfuaJ8/0.jpg)](https://www.youtube.com/watch?v=0G7iIwfuaJ8 "How to remove and swap leads")
