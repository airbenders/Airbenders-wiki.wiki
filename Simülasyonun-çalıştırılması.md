[grand_script](https://github.com/airbenders/Airbenders/tree/master/grand_script/) kurulumu tamamlandıktan sonra gerekli paketler ve derlemeler otomatik olarak tamamlanmış olacaktır.

Simülasyon açmak için yapman gereken adımlar:
- Gazebo'yu çalıştır (`make px4_sitl`)
- offboard launch çalıştır (`roslaunch`)
- Node'u çalıştır (`rosrun`)
- Drone'u otonom moda al ve arm la.(`commander`) 

---

## Gazebo'yu çalıştırmak için

    $ cd ~/src/Firmware
    $ make px4_sitl gazebo

Not: Eğer çalıştırdıktan sonra devamlı olarak "exception sending a message" hatası alıyorsan aşağıdaki komutla çözebilirsin.  

    $ export IGN_IP=127.0.0.1  

Sürekli olması için:   

    $ echo "export IGN_IP=127.0.0.1"  >> ~/.bashrc  

Kaynak: https://answers.gazebosim.org/question/22263/error-in-rest-request-for-accessing-apiignitionorg/  


Farklı ayarları var

Başlangıç koordinatını değiştirmek istersen

    $ export PX4_HOME_LAT=41.0853187
    $ export PX4_HOME_LON=29.0409626

dedikten sonra `make` dersin

veya simülasyon hızını artırabilirsin

    $ export PX4_SIM_SPEED_FACTOR=2

Eğer GUI gelmesini istemiyorsan (dronun gözükmesini) daha az CPU kullanımı için şu şekilde çalıştırabilirsin

    $ HEADLESS=1 make px4_sitl gazebo

Drone yerine farklı türde araçları yüklemek de mümkün
Mesela `$ make px4_sitl gazebo_plane`

Tüm liste şu şekilde: [Gazebo Vehicles](https://dev.px4.io/master/en/simulation/gazebo_vehicles.html)

<details>
  <summary>

    $ make px4_sitl list_vmd_make_targets | tr ',' '\n' | grep gazebo | grep -v grind | grep -v _ddd | grep -v _lldb | grep -v _gdb | grep -v _ide | grep -v __

  </summary>

    gazebo
    gazebo_shell
    gazebo_if750a
    gazebo_iris
    gazebo_iris_dual_gps
    gazebo_iris_opt_flow
    gazebo_iris_opt_flow_mockup
    gazebo_iris_vision
    gazebo_iris_rplidar
    gazebo_iris_irlock
    gazebo_iris_obs_avoid
    gazebo_iris_rtps
    gazebo_px4vision
    gazebo_solo
    gazebo_typhoon_h480
    gazebo_plane
    gazebo_plane_cam
    gazebo_plane_catapult
    gazebo_plane_lidar
    gazebo_standard_vtol
    gazebo_tailsitter
    gazebo_tiltrotor
    gazebo_rover
    gazebo_r1_rover
    gazebo_boat
    gazebo_cloudship
    gazebo_uuv_hippocampus

</details>

---

## Offboard launch çalıştırmak için

    $ roslaunch offboard_tutorial px4_simulation.launch

Simülasyon değil de rpi üzerinden bağlanacaksan

    $ roslaunch offboard_tutorial px4_rpi_gpio.launch

[launch dosyaları burada](https://github.com/airbenders/Airbenders/tree/master/PX4/mavros/offboard_tutorial/launch)

Aşağıdaki satır otomatik olarak rosrun çalıştırır, onu yorum yap istersen
<br>
her zaman offb_node değil de başka node'lar ile de işimiz olacağından bu satıra gerek yok

    <node name="offb_node" pkg="offboard_tutorial" type="offb_node" output="screen" required="true"/>

O satır launch yaptıktan sonra şu komutu yazmakla aynı şey

    $ rosrun offboard_tutorial offb_node

Farklı paketlerin kendine göre launch dosyası olabilir, mesela [offboard_path'in](https://github.com/airbenders/Airbenders/tree/master/PX4/mavros/offboard_path/launch)

    roslaunch offboard_path px4_simulation.launch

Yer olarak şurada bulunuyor

    $ cd ~/catkin_ws/src/<package name>/launch

Ona göre düzenleyebilirsin

launch dosyasını düzenledikten sonra tekrar derlemek gerekmiyor, ama kodu değiştirdikten sonra derlemek gerekiyor

---

## Node çalıştırmak için

    $ rosrun offboard_tutorial offb_node

Her paketin kendi _executable node_'ları var

    $ gedit ~/catkin_ws/src/<package name>/CMakeLists.txt

`add_executable` ve `target_link_libraries` satırlarına dikkat

Diyelim ki HEADLESS=1 diyerek simülasyon açtın ve dronun konumunu öğrenmek istiyorsun

İki şekilde mümkün:
1. `$ rosrun vision_position_estimation plot_local_position`
2. `$ rostopic echo /mavros/local_position/pose`

Daha fazla bilgi almak için README dosyalarına başvurabilirsin
## Drone'u otonom moda alıp armlamak için 
 px4_sitl çağırdığın terminalde şunları yaz:

1. `commander mode offboard`
2. `commander arm`

Sonrasında drone 10 metre yukarı çıkacaktır. 
