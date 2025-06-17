# Namestitev OS na Raspberry Pi 
Na SD kartico ali USB ključek z orodjem Raspberry Pi Imager namestite Ubuntu 24.10 Server operacijski sistem. Pri inštalaciji je treba paziti da se aktivira možnost za SSH povezavo, da se lahko na Raspberry poveže brezžično. preko računalnika.
![Screenshot 2025-06-17 171047](https://github.com/user-attachments/assets/6329df3e-9b1b-4d0b-8416-e584f0977db8)
![Screenshot 2025-06-17 171124](https://github.com/user-attachments/assets/1371e7be-f13e-495c-bd1c-5d6065fc5e7a)
![Screenshot 2025-06-17 171148](https://github.com/user-attachments/assets/ad1eec43-b31b-4af3-b270-0c844c8814e1)
![Screenshot 2025-06-17 171203](https://github.com/user-attachments/assets/0fa025e4-6571-4898-b597-90ccbc4baeda)

# Namestitev programske opreme
## ROS 2 Jazzy
Na računalnik z operacijskim sistemom Ubuntu 24.10 in Raspberry Pi je potrebno namestiti ROS 2 Jazzy po navodilih na v [njihovi  dokumentaciji](https://docs.ros.org/en/jazzy/Installation/Ubuntu-Install-Debs.html).
## Python
Na Raspberry je treba namestiti Python 3 ter nekaj dodatnih modulov:
- opencv
- depthai
- numpy 
- pigpio
- pynput
- prometheus_client
ki se lahko namestijo z orodjem pip.
## Kloniranje projekta
Na Raspberry se mora namestiti še GIT in z njim klonirati naš projekt:
```sh
git clone https://github.com/maticVernikFERI/SelfDriving_Project.git
```
Znotraj kloniranega projekta se je treba premakniti v mapo projekt_ROS2_ws in tam izvesti komando ```colcon build```.
```sh
cd ./project_ROS2_ws
colcon build
```
## Zagon 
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
