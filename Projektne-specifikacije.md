# Namen projekta
Ustvariti prototip samovozečega avtomobila na daljinsko vodenje.
Avtomobilček je mišljen, da se vozi po progi sestavljeni iz modrih stožcev na levi strani, rumenih na desni, ter oranžnih ki simbolizirajo začetek/konec kroga.
Projekt je mišljen kot protitip sistema, ki bi se v kasnejših letih lahko vgradil v študentsko formulo ekipe UNI MB GPE.
## Potrebe:
- razpoznavanje 3D pozicije stožcev iz trenutne skike v realnem času
- kontrola avtomobilčka brez originalnega daljinca
- algoritem za vožnjo avtomobila po progi brez znanja o pozicijah vseh stožcev (orientacija le iz trenutne slike kamere)
- sprotno dopoljevanje zemljevida okolja in lokaliczacije na zemljevidu

# Rešitve
Rešitev je avtonomno vozilo, ki, kot kontrolno enoto uporablja Raspberry Pi 4 in OAK-D stereo kamero za računalniški vid ter orientacijo v 3D prostoru. Na kameri teče tudi Yolo v8 model, ki je natreniran da zaznava željene stožce, tako da kamera daje kot izhodni podatek za vsako obdelano sliko zaznane stožce, ter njihove 3D pozicije, glede na pozicijo kamere.
Ker se podatki o pozicijah stožcev pošiljajo tudi prezžično z uporabo ROS 2 topicov, na računalniku teče SLAM algoritem, ki v realnem času izrisuje 2D zemljevid proge.
Kumunikacija z strojno opremo avtka poteka z PWM signalom iz Raspberry Pi računalnika do servo motorčka in ESC-ja.


Način, po katerem projekt naslavlja potrebe:

Avtonomna vožnja: Sistem omogoča samostojno navigacijo po progi.

Modularnost in razširljivost: ROS 2 omogoča enostaven razvoj in nadgradnje.

Vizualizacija in nadzor: 2D zemljevid in 3D pozicije stožcev nudijo vpogled v delovanje.

Zanesljivo krmiljenje: PWM signali zagotavljajo predvidljivo gibanje.