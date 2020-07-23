Grandscript dosyası gerekli paketlerin ve kurulumların tek dosya ile tamamlamamızı sağlıyor. 

Kurulumu gerçekleştirebilmek için çnce Airbenders repository kopyalama işlemini gerçekleştirmeliyiz. 
* Bunun için önce `$ mkdir ~/GitHub` koduyla bir dosya oluşturuyoruz. 

* Sonra sırayla `cd ~/GitHub` ve `git clone https://github.com/airbenders/Airbenders` kodlarını çalıştırarak repository'i kopyalıyorsun. 
Sırayla github username ve şifrenizi girerek işlem tamamlanıyor.

* Şimdi ubuntu versiyonuna(16-18) bağlı olarak grandscript içindeki **pc_ubuntu__#VERSION#_x64** dosyayısna giriyoruz ve **master.secret** dosyasında SUDO_PASSWORD,AIRBENDERS_GITHUB_REPO_USERNAME ve AIRBENDERS_GITHUB_REPO_PASSWORD alanlarına bilgilerini giriyorsun. İlk iki satırı bilgilerini girdikten sonra siliyorsun. Mailine bildirim almak istemiyorsan **master_configs.sh** dosyasında DO_SEN_EMAIL karşısına 0 yazıyorsun.

* Ubuntu vesiyonuna bağlı olarak ` cd ~/GitHub/Airbenders/grand_script/pc_ubuntu_16.04_x64` ya da ` cd ~/GitHub/Airbenders/grand_script/pc_ubuntu_18.04_x64` kodunu girdikten sonra `xdg-open .` diyorsun. Command devam ediyor gözüküyor ama entera basarak çıkabilirsin. Son olarak da `./master.sh` diyerek kurlumu tamamlıyorsun.
