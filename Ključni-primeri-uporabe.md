# 1. Zaznavanje stožcev v realnem času
Uporabnik želi preveriti, kako sistem zaznava stožce ter spremljati podatke o zaznanih stožcih v realnem času.
## Koraki:
Znotraj terminala na računalniku je treba zagnati node, ki zaznava stožce in jih objavlja na ROS 2 topic: ```ros2 run cone_detection_publisher cone_publisher```. 

Če želi uporabnik v živo spremljati objavljene podatke o zaznanih stožcih, lahko v drugem terminalu na računalniku zažene:```ros2 topic echo /cone_detections_3D```
## Rezultat:
Uporabnik vidi zaznane stožce skupaj z njihovimi 3D koordinatami, ki se sproti posodabljajo v terminalu.

# 2. Avtonomna vožnja avtomobilčka
Uporabnik želi zagnati algoritem avtonomne vožnje.
## Koraki:
Da se zažene algoritem za samovozeč avto je treba na Raspberryju odpreti 3 terminale, ter na vseh "sourcati" ROS 2, ter potem še naš ROS 2 "workspace":
```sh
source /opt/ros/jazzy/setup.bash
cd ./project_ROS2_ws
source install/setup.bash
```
Znotraj prvega terminala je treba najprej zagnati pigpiod server, ki omogoča natanečn izhod PWM signala, ter car_node:
```sh
sudo pigpiod
ros2 run car_controls car_node
```
Znotraj drugega je treba zagnati node, ki pošilja zaznane stožce in njihove pozicije:
```sh
ros2 run cone_detection_publisher cone_publisher
```
Znotraj tretjega terminala je treba zagnati node ki iz zaznanih stožcev daje navodila avtku (node za avtonomno vožnjo):
```sh
ros2 run car_controls simple_driver
```
## Rezultat:
Avtomobilček se začne samostojno premikati po progi, pri čemer uporablja podatke o zaznanih stožcih za krmiljenje.

# 3. Mapiranje proge
Uporabnik žili da se mu na računalniku med vožnjo avtomobila izrisujhe zemljevid proge.
## Koraki:
Na Raspberry Pi je treba odpreti terminal, "sourcati" ROS 2 okolje in zagnati node, ki objavlja zaznane stožce:
```ros2 run cone_detection_publisher cone_publisher```

Na računalniku je treba prav tako "sourcati" ROS 2 okolje in workspace, ter zagnati SLAM node, ki iz zaznanih stožcev sproti gradi 2D mapo in izračunava približno lokacijo avtomobilčka: ```ros2 run cone_slam slam_node```. Alternativno pa se SLAM lahko zažene tudi neposredno kot Python skripta: ```python3 src/cone_slam/slam_node.py```.

## Rezultat:
Na zaslonu računalnika se sproti izrisuje 2D zemljevid stožcev, ki prikazuje trenutno zaznano okolje in omogoča lokalizacijo avtomobilčka.

# 4. Vožnja avtomobilčka z uporabo računalnika
Uporabnik želi z uporabo računalnika voziti avtomobilček.
## Koraki:
Znotraj terminala na Raspberry-ju je treba najprej zagnati pigpiod server, ki omogoča natanečn izhod PWM signala, ter car_node:
```sh
sudo pigpiod
ros2 run car_controls car_node
```
Znotraj terminala na računalniku moramo zagnati:
```sh
ros2 run car_controls keyboard_control_node
```
## Rezultat:
Uporabnik lahko z uporabotipk na tipkovnici ročno upravlja z avtomobilčkom – obračanje, pospeševanje, zaviranje.

# 5. Zajem slik med ročno vožnjo za povečanje učne množice
Uporabnik želi da se shranjujejo slike med vožnjo avtomobilčka, da jih lahko doda v dataset za Yolo model.
## Koraki:
Znotraj terminala na računalniku moramo zagnati python skripto ```capture_2fps.py```, ki ni znotraj ROS 2 workspaca, ampak je shranjena znotraj mape DataCapture.
```sh
python3 capture_2fps.py
```
## Rezultat:
Med vožnjo se slike avtomatsko shranjujejo v izbrano mapo z dvema slikama na sekundo, kar omogoča kasnejšo uporabo za označevanje in učenje zaznavnega modela.

