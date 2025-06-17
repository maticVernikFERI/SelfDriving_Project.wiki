# Zaznava stožcev in njihove lokacije
## Namen
Da lahko delueta algoritem za avtonomno vožnjo, ter sprotno mapiranje
## Implementacija
Zaznava stožcev in njihove pozicije je implementirana z uporabo Yolo v8 modela natreniranega z našim datasetom za zaznavo stožcev modre, rumene in oranžne barve. Model teče na OAK-D stereo kameri, ki ima vgrajen VPU (vizual procesing unit), zaradi česa dobimo veliko boljšo performanco, kod da bi model tekel lokalno na Raspberry Pi 4. Zraven funkcije, da na kameri poganjamo Yolo model uporabljamo tudi funkcijo, ki nam daje 3D pozicijo posameznega pixla iz slike, iz česar potem dobimo 3D pozicijo zaznanih stožcev.
Zaznave iz posamezne slike se pošiljajo potem na ROS 2 topic /cone_detections_3D, kamor se pošilja za vsak stožec njegova barva in 3D pozicija.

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