### XBee’lerin XCTU ile Konfigürasyonu
[Buradan](https://www.digi.com/resources/documentation/digidocs/90001526/tasks/t_download_and_install_xctu.htm) XCTU indirilir ve kurulur.
Xbee’lerden biri _Explorer kartı_ ile bilgisayara takılır.

1)Arama yapılır ve çıkan port seçilir.
![](https://circuitdigest.com/sites/default/files/inlineimages/u1/Connect-XBee-Module-to-PC-for-Interfacing-with-Arduino.png)

2)Sonraki çıkan pencerede değerler aşağıdaki gibi ayarlanır.

![](https://circuitdigest.com/sites/default/files/inlineimages/u1/Set-Port-for-Connecting-Arduino-with-Xbee.png)

**Baud Rate = 57600**

3)Finish’e bastıktan sonra çıkan pencerede cihazı seç ve >>Add Selected Devices  

4)İlk olarak aygıt yazılımını güncellemek için Update’e basılır.

![](https://circuitdigest.com/sites/default/files/inlineimages/u1/Update-XBee-Firmware-for-Interfacing-with-Arduino.png)

5)Xbee’nin arkasında yazan product family seçilir ve diğer güncellemeler aşağıdaki gibi seçilir ve Update’e basılır.

![](https://circuitdigest.com/sites/default/files/inlineimages/u1/Setup-Firmware-Update-of-Xbee-for-Interfacing-with-Arduino.png)

6)ID iki xbee’de de aynı olmalıdır ama MY ve DL coordinator ve receiver’da birbirinin tersi olmalıdır. Mesela;

| XBee | AT DL | AT MY | AT ID |
|-------|-------|------|-------|
| XBee 1 Coordinator | 1234 | 5678 | 2244 |
| XBee 2 End Device | 5678 | 1234 | 2244 |

7) CE coordinator olarak seçilir.

![](https://circuitdigest.com/sites/default/files/inlineimages/u1/Configure-Xbee-for-interfacing-with-Arduino.png)

**Aynı işlemler diğer xbee için de yapılır.**
**(CE end device olarak seçilir ve DL ile MY coordinatorle ters yapılır.)**

>**_Normal veya PRO modül_**: XBee PRO modüller fiziksel olarak bir miktar daha uzundur fakat normal modüller ile aynı bağlantı ve pin yapısına sahiptir. PRO modüller, normal modüllerden farklı olarak daha yüksek çıkış gücüne, dolayısıyla daha uzun menzile sahiptirler. Normal modüller ile PRO modüller, serilerine dikkat edildiği sürece sorunsuzca haberleşebilmektedir.

### Pixhawk ve XBee Bağlantısı
![](https://ardupilot.org/copter/_images/Telemetry_XBee_Pixhawk.jpg)

### XBee Explorer Kartı
![](https://www.robotistan.com/xbee-explorer-usb-8298-37-B.jpg)

### XBee Adaptör Kartı

![](https://www.robotistan.com/xbee-adaptor-8361-37-B.jpg)

### XBee ve Raspberry

*XCTU ile ayarlarken Baud Rate 9600 yapılır.

![](https://circuitdigest.com/sites/default/files/circuitdiagram_mic/Circuit-Diagram-Interfacing-XBee-Module-with-Raspberry-Pi.png)

