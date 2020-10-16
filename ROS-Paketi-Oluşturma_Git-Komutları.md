## ROS Paketi Oluşturmak
ROS paketi oluşturmak için:
`$ catkin_create_pkg package_name dependicies`

Bizim oluşturduğumuz paketlerde dependicies genelde `std_msgs rospy roscpp mavros_msgs` oluyor. 
Mesela offboard_test isimli ROS paketi oluşturmak istiyorsan

`$ catkin_create_pkg offboard_test std_msgs rospy roscpp mavros_msgs`

## Repo Linklemek
Airbenders reposunu clone'ladıktan sonra oradaki paketleri workspace'e linklemek gerekiyor. Bu linkleme ile repodaki ortak paketleri kendi bilgisyarımızda çalıştırırken aynı zamanda repoda yapılan ya da yaptığımız değişikliklerin takip edilebilir olmasını sağlıyor. Bu sembolik linklemeyi yapan command line:

`$ ln -s TARGET DIRECTORTY`

Örnek olarak Airbenders reposunda bulunan include_pkg adlı paketi workspace'e linklemek için:

`$ ln -s ~/GitHub/Airbenders/PX4/mavros/include_pkg/ ~/catkin_ws/src/ `

## Git Pull/Add/Commit/Push
Bütün kodlarımızı [Airbenders](https://github.com/airbenders/Airbenders) deposunda(uzak depo) tutuyoruz. Bu nedenle yazdığımız kodları bu depoya göndermek, bazen de bu depodan başkalarının yaptığı değişiklikleri çekmek gerekiyor. bu uzak depoyu kendi bilgisayırımzda yerel depo halinde oluşturmak için:
`$ git clone https://github.com/airbenders/Airbenders ` 

Yerel depoyu güncellemek için: 

`$ cd ~/GitHub/Airbender `
`$ git pull`

Kendiniz bir değişiklik yaptıysanız bu değişikliği görmek için:

`$ git status`

Yaptığınız değişikliklere daha detaylı bakmak isterseniz:

`$ git diff` 

Yaptığınız değişiklikleri herkesin ulaşabileceği uzak depoya göndermek gerekiyor. Bunu yapmadan önce deponuzun güncel olduğundan emin olmak için 

`$ git pull `

Sonrasında da sırasıyla 

`$ git add .`

`$ git commit`

`$ git push` 

`git commit` sırasında yaptığımız commitin ne olduğunu kısaca açıklamanızı isteyenen bir sayfa açılacak. Yazdığınız kodu açıkladıktan sonra ctrl+O ile kaydetip ctrl+X ile çıkış yaparsanız kodunuzu commitlemiş olursunuz. Bir şey yazmadığınız durumda sistem commit yapmanızza izin vermez.

Yanlış bir şey yapmanız durumunda yerel değişiklikleri geri almak için

`$ git checkout -- <filename>`

Add'lediğiniz değişiklikler dışındaki değişikliklerinizi uzak depoda bulunan son içerik ile değiştirir. 


