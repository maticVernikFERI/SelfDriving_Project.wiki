# Zaznava stožcev in njihove lokacije
## Namen
Da lahko delujeta algoritem za avtonomno vožnjo, ter sprotno mapiranje.
## Implementacija
Zaznava stožcev in njihove pozicije je implementirana z uporabo Yolo v8 modela natreniranega z našim datasetom za zaznavo stožcev modre, rumene in oranžne barve. Model teče na OAK-D stereo kameri, ki ima vgrajen VPU (vizual procesing unit), zaradi česa dobimo veliko boljšo performanco, kot da bi model tekel lokalno na Raspberry Pi 4. Zraven funkcije, da na kameri poganjamo Yolo model uporabljamo tudi funkcijo, ki nam daje 3D pozicijo posameznega pixla iz slike, iz česar potem dobimo 3D pozicijo zaznanih stožcev.
Zaznave iz posamezne slike se pošiljajo potem na ROS 2 topic /cone_detections_3D, kamor se pošilja za vsak stožec njegova barva in 3D pozicija.

## Test natančnosti razdalje in performance Yolo modela na kameri
Natančnost meritev razdalje:

![Screenshot 2025-06-18 165410](https://github.com/user-attachments/assets/3a9cb150-bc22-4ea3-b004-48a9911ff44b) ![PXL_20250618_145544781 MP](https://github.com/user-attachments/assets/e0bc71e1-a66a-4699-a4ff-4159d0c4e8b7)

![Screenshot 2025-06-18 165629](https://github.com/user-attachments/assets/e44b3d06-0cd5-4491-9262-8242b62fdf40) ![PXL_20250618_145659119 MP](https://github.com/user-attachments/assets/f2e81dbe-9285-4786-b2d2-4670b24ec3fe)

![Screenshot 2025-06-18 165749](https://github.com/user-attachments/assets/19220b33-4684-4d44-893e-954cbe70c4d6) ![PXL_20250618_145804355 MP](https://github.com/user-attachments/assets/dedaef66-dd4a-455a-b0db-c2d21979d580)
Meritev razdalje je za namene projekta dovolj natančna. Glede na naše meritve so bile dobljene razdalje vedno +/- 5cm od dejanske izmerjene.

Performanca Yolo modela (velikost testne množice 50 slik):

![Screenshot 2025-06-18 163138](https://github.com/user-attachments/assets/e3ed15e8-2512-4f99-abd2-87e5f95e82fd)
![Screenshot 2025-06-18 165945](https://github.com/user-attachments/assets/9a6c18d1-acbe-48bd-a57d-658efe9137da)
![PR_curve](https://github.com/user-attachments/assets/77286e9c-a4af-486f-bf8d-0ca421d82586)

# Avtonomna vožnja
## Namen
Da se je avtek sposoben peljati skozi progo, z uporabo le trenutne slike.
## Implementacija
Algoritem preverja 3 stanja.
1. Kamera ni zaznala niti enega stožca
2. kamera zaznava le stožec/ce, ene barve (modre ali rumene)
3. Kamera zaznava tako rumene kot modre stožce.

V 1. primeru algoritem polje komando da se avtek ustavi, saj predvideva da je zapeljal izven proge, in več ne ve kje proga je, ali pa da je proge konec, v katerem primeru se mora tako ali tako ustaviti.
V 2. primeru algoritem pošlje komando da avto pelje naprej z kolesi obrnjenimi na polno v levo ali desno smer odvisno od barve zaznanih stožcev.
V 3. primeru algoritem daje komando da se avtek pelje naprej, in kolesa poskuša obrniti tako da bo avtek usmerjen čim direktneje proti srednji točki najbljižnjega para modrih in rumenih stožcev.

# Vožnja z računalnikom
## Namen
Da lahko uporabnik pelje avtek kakor ga on želi, brez da bi moral fizično prevezati kable iz Raspberry-jevih pinov na originalni sprejemnik.
## Implementacija
Na računalniku teče ROS2 node, ki v isti tipic kot node za avtonomno vožnjo pošilja komande glede na pritisnjene tipke na tipkovnici. Komande se pošiljajo glede na WSAD tipke, tako da se uporabnik počuti kot da bi igral arkadno dirkalno igro.

# SLAM
## Namen
Da lahko avtomobilček hkrati gradi zemljevid okolice in s pomočjo stožcev ugotavlja svojo trenutno pozicijo.
## Implementacija
Implementiran je 2D SLAM sistem, ki za vhod prejme podatke o zaznanih stožcih (barva in 3D pozicija) preko ROS2 topica /cone_detections_3D. Barvni stožci se pretvorijo iz kamerinega koordinatnega sistema v koordinatni sistem sveta. SLAM sistem uporablja knjižnico GTSAM za izgradnjo grafa, kjer so robovi med posameznimi zaznavami in pozicijami avtomobilčka.

Na vsakih 0.5 sekunde sistem določi novo pozicijo avtomobilčka, tako da poišče najbližji par modrega in rumenega stožca ter izračuna njuno sredino. Z uporabo tega sistema se sproti gradi karta okolja in vizualizira v živo na računalniku.