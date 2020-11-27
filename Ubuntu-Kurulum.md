# WINDOWS YANINDA UBUNTU KURULUMU

### Notlar:

* Kurulum dili olarak İngilizce seçmeniz önerilir.
  * Bir hata ile karşılaştığınızda internette çözümleri bulmak daha kolay olur.
  * Diğer türlü grand_script'in bazı komutlarını elle girmeniz gerekir. `cd ~/İndirilenler`

* Nvidia grafik sürücülerini Ubuntu kurulumu sırasında yapmak yerine sonradan grand_script ile yapabilirsiniz.
  * Yoksa grand_script CUDA kurulumu sırasında hata veriyor. Çözümü [aptitude ile yüklemek](https://askubuntu.com/questions/598607/package-dependency-problem-while-installing-cuda-on-ubuntu-14-04).

## UBUNTU İÇİN YER AYRILMASI

Başlat menüsünden Bilgisayar Yönetimi'ni aratıp açın.

Depolama / Disk Yönetimi kısmına tıklayın.

(C:) birimine sağ tıklayarak Birimi Küçült... seçeneğini açın.
<br> (C:)'de yer yoksa (D:)'ye de kurabilirsiniz.

Küçültülecek alan miktarına 35000 değerini girip Birimi Küçült'e tıklayın. (~35GB)
<br> Sonradan alan yükseltmek biraz zor gibi, o yüzden 50 GB da seçebilirsiniz.

---

## İNDİRİLECEKLER

Ubuntu ~16.04 (Xenial Xerus)~ 20.04 (Focal Fossa) 64-bit PC (AMD64) desktop image sürümünü indirin.
<br>  http://releases.ubuntu.com/20.04/

Rufus'u indirin.
<br>  https://www.gezginler.net/indir/i/33496/1140/

---

## RUFUS ÜZERİNDEN UBUNTU İMAJI YAZILMASI

Rufus'u açın.

Aygıt kısmında üzerine yazacağımız USB'yi seçin. (otomatik)

Önyükleme seçimi kısmında Disk ya da ISO yansıması'nı seçin. (otomatik)

SEÇ butonuna tıklayıp daha önce indirilen ubuntu-20.04.?-desktop-amd64.iso dosyasını çift tıklayın.

Disk Bölüm Düzeni kısmında MBR'yi seçin. (otomatik)

Hedef Sistem kısmında BIOS ya da UEFI seçeneğini işaretleyin. (otomatik)

Dosya Sistemi ve Ayırma Birimi Boyutu varsayılan olarak kalsın.

Hızlı Biçilendir seçeneğini kullanmanız önerilir.

Hazır olduğunda BAŞLAT butonuna tıklayın.

Önerilen seçenek olan ISO Yansıması modunda yazdırın.

---

## BIOS MENÜSÜNDEN USB'NİN SEÇİLMESİ

BIOS menüsü kısayol tuşunuzu öğrenin.
<br>  https://www.technopat.net/sosyal/konu/boot-menuesue-kisayol-tuslari-veritabani.10898/

Bilgisayarınızı kapatın ve hazırladığınız USB belleği takın.

Bilgisayarınızı açın BIOS menüsü gelene kadar bu tuşa sürekli bir biçimde basın.

Eğer önceki adımı kaçırdıysanız ve Windows yükleniyorsa bilgisayarı kapatıp önceki adımı tekrar deneyin.

BIOS menüsününde taktığınız USB belleği seçin.

---

## UBUNTU KURULUMU

  https://wiki.ubuntu-tr.net/index.php?title=Ubuntu_Linux_kurulum_rehberi

  https://wiki.ubuntu-tr.net/index.php?title=Windows%27un_yan%C4%B1na_Ubuntu_kurmak

Şifrenizi 1 olarak ayarlamanız önerilir. Diğer türlü sonradan kısaltılamıyor.

Kurulumdan sonra Boot Menu / Enter Setup / Boot / Legacy Boot Option Priority ile bilgisayar açıldığında yüklenen işletim sistemini değiştirebilirsiniz.

---

## İNTERNETE BAĞLANILMASI

Sağ üstteki wifi sembolüne tıklayıp eduroam_setup ağına bağlanın.
<br>  [eduroam.boun.edu.tr](eduroam.boun.edu.tr)

Bağlantı kılavuzunu ve ca.pem lisansını indirip lisans dosyasını Belgeler klasörüne taşıyın.
<br> Bunu yapmak için aşağıdaki komutları ctrl+Alt+T ile açılan terminale yazabilirsiniz: ($ hariç)

    $ cd ~/İnd[tab]    ->    cd ~/İndirilenler/
    $ mv ca.pem ~/Belgeler

Wifi menüsünden Edit Connections...'a tıklayın ve eduroam_setup ağını silin.

eduroam ağına bağlanın ve bağlantı kılavuzundaki adımları uygulayın.

İşiniz bittiğinde kılavuzu silebilirsiniz.

    $ rm ~/İndirilenler/13_eduroamlinux.pdf

---

## GÜNCELLEMELER

Güncelleme yapılsın mı adı altında gelen tüm pencerelerde hayıra tıklayın.

Güncellemelerin terminal üzerinden yapılması önerilir.

Güncelleme esnasında bilgisayarı kapatmayın.

Terminalde çalışan komutları gerekirse ctrl+C ile durdurabilirsiniz ~ancak güncellemelerde önerilmez~.

Sırasıyla aşağıdaki komutları çalıştırın:

    $ sudo apt-get update    (paketlerin güncellenmesi)

Şifrenizi isteyecektir. Bu noktada girdiğiniz karakterler gözükmez.

    $ sudo apt-get upgrade    (sistem güncellemesi)
    $ sudo apt-get autoremove    (gereksiz paketlerin kaldırılması)
    $ sudo apt-get install ubuntu-restricted-extras    (ekstra paketlerin indirilmesi)
    $ sudo apt-get install chromium-browser

Bunları yüklerken bir yandan aşağıdaki adımları yapabilirsiniz.

---

## İLK KURULUM AYARLARI

<br> Sistem Ayarları / Görünüş / Davranış / Çalışma Alanlarını Etkinleştir 
<br> Sistem Ayarları / Fare & İmleçsürer / Doğal Kaydırma
<br> Sistem Ayarları / Parlaklık ve Kilit / Kilitle KAPALI
<br> Sistem Ayarları / Parlaklık ve Kilit / Uykudan uyanırken parola sorsun X
<br> Sistem Ayarları / Yazılım ve Güncelleştirmeler / main, universe, restricted, multiverse

**Not:** Bu aşamayı grand_script otomatik olarak yapıyor.

  https://help.ubuntu.com/community/UsingTheTerminal

    $ gedit ~/.inputrc

```
"\e[A": history-search-backward
"\e[B": history-search-forward
"\e[C": forward-char
"\e[D": backward-char
```

---

## WINDOWS'U BAĞLAMAK

Eğer hard diske tıkladığınızda "error mounting /dev/sdaC" gibi bir hatayla karşılaşıyorsanız yapılacak adımlar:

Eğer Windows'a bağlanmak istiyorsanız ((C:)) aşağıdaki komutları çalıştırın:

    $ sudo mkdir /media/windowsfile    (bir kere yapılması yeterli)
    $ sudo mount -t ntfs-3g -o ro /dev/sdaC /media/windowsfile

Bu komutlar sonucunda Windows'taki dosyalarınızı salt okunur olarak görüntüleyebilirsiniz.

Eğer Yerel Disk (:D)'ye bağlanırken hata alıyorsanız aşağıdaki komutu çalıştırın:

    $ sudo ntfsfix /dev/sdaD # Önemli: Bunu (C:)'ye yapmanız kesinlikle tavsiye edilmez. Windows başlatılamayabilir.

Tüm bu işlemleri her seferinde yapmak yerine tek bir komutla halletmek için aşağıdaki komutları uygulayın:

    $ cd ~/Belgeler
    $ gedit mount.sh

Açılan not defteri sayfasına şunları yazın:

```
# Windows'u bağlar (/sdaC yerine tekabül eden numarayı yazın)
sudo mount -t ntfs-3g -o ro /dev/sdaC /media/windowsfile
# Yerel Disk (:D)'yi bağlar (/sdaD yerine tekabül eden numarayı yazın)
sudo ntfsfix /dev/sdaD
# (:C)'nin masaüstünü açar (kullanıcı adı kısmını değiştirin)
xdg-open /media/windowsfile/Users/(KULLANICI ADI)/Desktop
```

Kaydedip kapatın.

Terminalde ~/Belgeler klasöründe mount.sh dosyasını çalıştırılabilir izni verin.

    $ chmod +x mount.sh

Bu adımdan sonra bu dosyayı çalıştırdığınızda Windows salt okunur olarak bağlanacak ve masaüstü açılacaktır.

    $ ./mount.sh

veya yeni terminalde

    $ ./Belgeler/mount.sh
