**grand_script** gerekli paketlerin ve kurulumların tek seferde ve otomatik olarak tamamlamasını sağlıyor. 

Release versiyonu kullanan arkadaşların sudo şifresini düzenleyip `master.sh` çalıştırması yeterli.
---

**.tar.gz** formatındaki sıkıştırılmış dosyayı açmak için terminalden şu komutu çalıştırabilirsin:

    tar -xvzf grand_scri[tab yaparsan tamamlar]

**master.secret** dosyasındaki `GSCR_SUDO_PASSWORD` değişkenine sudo şifresini girip hemen üstündeki iki satırı orada yazdığı gibi yoruma çevir (başına # ekleyerek) veya sil.

```
cd grand_script/pc_ubuntu_20.04_x64/
./master.sh
```

---

#### Airbenders GitHub kodlarına erişimi olanlar için

Kurulumu gerçekleştirebilmek için önce Airbenders repository kopyalama işlemini gerçekleştirmeliyiz. Yukarıda anlatılanlardan tek fark bu kısım.

* Repoyu kopyalamak için önce giriş dizininde GitHub adlı bir klasör oluşturuyoruz.
Sonra sırayla aşağıdaki komutları çalıştırarak repository'i indiriyorsun.
Son komut esnasında GitHub kullanıcı adı ve şifresini istiyor.

```
mkdir ~/GitHub
cd ~/GitHub
git clone https://github.com/airbenders/Airbenders --depth 1
```

* Şimdi Ubuntu versiyonuna (16-18-20) bağlı olarak grand_script içindeki **pc_ubuntu__#VERSION#_x64** klasöründe **master.secret** adlı dosyadaki `GSCR_SUDO_PASSWORD` değişkeninin yanına sudo şifresini giriyoruz. O dosyada yazdığı gibi ilk iki satırı sildikten sonra kuruluma hazırız.
  * Kurulumun gidişatı hakkında mailine bildirim almak istiyorsan diğer değişkenleri de girip birkaç ayar yapmak gerekiyor. Ancak RPi kurulumu aksine PC'de işlemler daha hızlı bittiği için buna gerek yok. Yine de ayarlamak istersen `AIRBENDERS_EMAIL_PASS` ve `NOTIFICATION_TARGET` değişkenlerini girdikten sonra **master_configs.sh** dosyasında `DO_SEND_EMAIL` karşısına 1 yazmak gerekiyor.
  * `AIRBENDERS_GITHUB_REPO_*` değişkenlerini girmemize gerek yok çünkü zaten repoyu `~/GitHub/Airbenders` klasörüne indirdik.

* Son olarak `./master.sh` diyerek kurulumu tamamlıyoruz. Hata alırsan logları bize atarsın, böylelikle paketteki hataları düzeltmiş oluruz.
