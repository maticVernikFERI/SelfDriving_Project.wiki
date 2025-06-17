# Namen projekta
Ustvariti prototip samovozečega avtomobila na daljinsko vodenje.
Avtomobilček je mišljen, da se vozi po progi sestavljeni iz modrih stožcev na levi strani, rumenih na desni, ter oranžnih ki simbolizirajo začetek/konec kroga.
Projekt je mišljen kot protitip sistema, ki bi se v kasnejših letih lahko vgradil v študentsko formulo ekipe UNI MB GPE.
## Potrebe:
- razpoznavanje 3D pozicije stožcev iz trenutne skike v realnem času
- kontrola avtomobilčka brez originalnega daljinca
- algoritem za vožnjo avtomobila po progi brez znanja o pozicijah vseh stožcev (orientacija le iz trenutne slike kamere)
- sprotno dopoljevanje zemljevida okolja in lokaliczacije na zemljevidu

## Uporabnik
Predviden uporabnik je študent, ki je odgovoren za upravljanje avtomobila. Mora biti sposoben zagnati vse potrebne ROS 2 node, da se pošiljajo vsa potrebna sporočila za delovanje avtomobiola.

# Rešitve
Rešitev je avtonomno vozilo, ki, kot kontrolno enoto uporablja Raspberry Pi 4 in OAK-D stereo kamero za računalniški vid ter orientacijo v 3D prostoru. Na kameri teče tudi Yolo v8 model, ki je natreniran da zaznava željene stožce, tako da kamera daje kot izhodni podatek za vsako obdelano sliko zaznane stožce, ter njihove 3D pozicije, glede na pozicijo kamere.
Ker se podatki o pozicijah stožcev pošiljajo tudi prezžično z uporabo ROS 2 topicov, na računalniku teče SLAM algoritem, ki v realnem času izrisuje 2D zemljevid proge.
Kumunikacija z strojno opremo avtka poteka z PWM signalom iz Raspberry Pi računalnika do servo motorčka in ESC-ja.
## Rešitve posameznih potreb:
- Razpoznavanje 3D pozicije stožcev:
    Uporaba OAK-D stereo kamere, na kateri teče najin po meri natreniran Yolo v8 model za zaznavo stožcev modre, rumene in oranžne barve, ter vrača povprečje pozicije sredine stožcovega zaznanega "bounding box-a"
- Kontrola avtomobilčka brez originalnega daljinca:
    Raspberry Pi smo nastavili da na 2 pin-ih oddaja PWM (ang. pulse width modulation) signal, ki kontrolira pozicijo servo motorčka, ki kontrolira pozicijo avtomobilčkovih prednjih gum, ter ESC (ang. electronic speed constolelr), ki nadzira hitrost elektromotorja avtomobilčka
- algoritem za vožnjo avtomobila:
    implementirali smo enostaven algoritem, ki poišče najbljižji moder in rumen stožec ter glede na nijudva nastavi pozicijo sprednih koles, da bi avtek ovinkal proti srednji točki med njima 
- sprotno dopoljevanje zemljevida okolja in lokaliczacije na zemljevidu:
    glede na podatke ki se pošiljajo iz kamere smo implementirali GDSM SLAM algoritem, ki sproti izrisuje zemljevid stožcev v 2D prostoru

# Funkcionalne zahteve
## Ključne funkcionalnosti
Zaznavanje stožcev: Realnočasovno prepoznavanje barvnih stožcev in določanje njihovih 3D pozicij.
Konstrukcija 2D zemljevida: SLAM algoritem za sprotno posodabljanje 2D zemljevida z zaznanimi stožci.
Avtonomna navigacija: Določanje poti in krmiljenje s konstantno hitrostjo na podlagi stožcev.
Krmiljenje vozila: Generiranje PWM signalov za servo in ESC.
ROS 2 komunikacija: ROS 2 vozlišča in sporočila za izmenjavo podatkov med komponentami.

## Sistemske zahteve
### Strojna oprema
- Raspberry Pi 4 (min. 4GB RAM), 
![image](https://github.com/user-attachments/assets/8f34a231-09a7-4a43-a360-4eecafd279fe =250x100)
- OAK-D kamera
![image](https://github.com/user-attachments/assets/8663f346-c2ca-404b-902a-4e5d169de870)
- Avtomobilček na daljinsko vodenje
![fasttruck-51-brez-krtack-110-rtr-df-3194](https://github.com/user-attachments/assets/350e8806-94aa-424e-bf6d-c2afbc67c6c6)

### Programsk aoprema
- Ubuntu 24.2 server
- ROS 2 Jazzy
- Python 3
- depthai
- numpy
- opencv