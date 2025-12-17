# FPVSoundLogger
Un enregistreur audio embarqué DIY basé sur RP2040-Zero (Raspberry Pi Pico) pour drones FPV. Il utilise un microphone MEMS et un module carte micro SD pour capturer le son, déclenché automatiquement par l'armement Betaflight via PinioBox. Les enregistrements correspondent à la durée des vidéos des DJI Air Unit pour un montage transparent. Comprend la conception matérielle, le code MicroPython et des exemples.


###### Vous appréciez ce projet ou le trouvez utile ? N'hésitez pas à m'offrir un café ☕ pour soutenir son développement. [![Faire un don](https://img.shields.io/badge/PayPal-Donate-blue.svg)](https://www.paypal.com/donate/?business=9KPSWRNY9UFYL&no_recurring=0&item_name=Enjoy+this+project+or+find+it+useful?+Feel+free+to+buy+me+a+coffee+%E2%98%95+to+support+its+development.&currency_code=EUR)


## Contexte du projet

J'ai d'abord commencé à expérimenter avec l'excellent et prometteur projet [OpenIPC](https://github.com/openipc), poussé par mon amour de la bidouille, du code et cette idée d'un système vidéo FPV ouvert est incroyablement séduisante mais après de nombreux tests, les problèmes de freeze et la portée limitée m'ont finalement convaincu de passer sur du DJI pour un vol sans prise de tête et régulier.
(Mais je promets — je reviendrai à OpenIPC !)

Les DJI O4 Air Unit (lite et pro) offrent une qualité d'enregistrements vidéo embarqués fantastiques mais (car il y a toujours un « mais »), elles n'enregistrent pas l'audio et l'audio apporte vraiment quelque chose de spécial — que ce soit pour du vol FPV agressif ou même en vols cinématiques.

Je voulais donc une solution simple/légère/peu coûteuse et capable d'enregistrer un audio de haute qualité synchronisé avec les enregistrements des systèmes DJI.
Ce projet est le résultat de cette idée.

##### Démo
[![YouTube](https://img.shields.io/badge/YouTube-FF0000?style=for-the-badge&logo=youtube&logoColor=white)](https://www.youtube.com/watch?v=XYwBHS1GdF4)
[![SoundCloud](https://img.shields.io/badge/SoundCloud-Écouter-orange)](https://on.soundcloud.com/oyk3qiLrCShgnDtLTU)
[![Lecture](https://raw.githubusercontent.com/SebGalina/FPVSoundLogger/main/resources/images/waveform.png)](resources/audio/sample.wav)

## Fonctionnalités

- Module autonome
- Fonctionne avec [Betaflight](https://github.com/betaflight/betaflight)/[INAV](https://github.com/iNavFlight/inav) 
- Activer/désactiver l'enregistrement
- Enregistrement automatique via déclenchement armement/désarmement
- Audio/vidéo partagent la même durée [*](#considération-de-durée)

## Prérequis

- Un contrôleur de vol sous **[Betaflight](https://github.com/betaflight/betaflight)**/**[INAV](https://github.com/iNavFlight/inav)** avec au moins deux sorties Pinio disponibles
- Un émetteur (TX) et son firmware capable d'assigner des **canaux Aux** (EdgeTX, OpenTX, etc.)
- Une sortie **3,3V** ou **5V** stable du contrôleur de vol et une **masse commune**
- Un **interrupteur** libre ou similaire pour activer/désactiver l'enregistrement
- Tout le nécessaire pour souder proprement afin de connecter le module et du flux parce-que <u>***le flux c'est la vie***</u>

## Comment ça fonctionne

- Branchez la lipo — En mode **Désactivé**, la LED du module clignote en **Rouge** 🔴
- Utilisez l'interrupteur de votre TX pour **Activer** le mode enregistrement — la LED clignote maintenant en **Vert** 🟢
- **Armement** : le module commence immédiatement à **écrire les données audio** sur la carte SD, et la LED clignote maintenant en **Bleu** 🔵
- **Une fois désarmé** — que ce soit à la fin du vol ou d'un crash spectaculaire — le module **stop l'enregistrement** et finalise le fichier audio avec les en-têtes appropriées
- Retirez la carte SD et récupérez le **fichier WAV** qui correspond exactement [*](#Considération-de-durée) à la durée du vol
- Importez l'audio dans votre éditeur vidéo favori et déposez-le sur la timeline — il se synchronisera facilement avec la vidéo des systèmes DJI !

###### Considération de durée
⚠️
En raison du délai d'initialisation de l'enregistrement des systèmes DJI après l'armement, un décalage typique de **0,5 à 2 secondes** peut être observé et vous devrez peut-être décaler légèremet la piste audio dans votre logiciel de monatge vidéo. 
⚠️

**Format :** `rec_XXXX_MM-SS.wav`
- 🔵 **Index (XXXX)** : Compteur auto-incrémenté (0001, 0002, 0003...)
- 🟡 **Durée (MM-SS)** : Durée d'enregistrement en minutes/secondes

![DuréesFichiers](https://raw.githubusercontent.com/SebGalina/FPVSoundLogger/main/resources/images/micAndVideoDuration.png)

## Architecture / Vue d'ensemble des composants

### Composants

|  | INMP441 | RP2040-Zero | Module carte SD SPI |
| - | :-------: | :-----------: | :-------------: |
| |<img src="https://raw.githubusercontent.com/SebGalina/FPVSoundLogger/main/resources/images/INMP441.png" height="150"> | <img src="https://raw.githubusercontent.com/SebGalina/FPVSoundLogger/main/resources/images/rp2040-Zero.png" height="150"> | <img src="https://raw.githubusercontent.com/SebGalina/FPVSoundLogger/main/resources/images/SDCardModule.png" height="150"> |
| Description | L'INMP441 est un microphone MEMS numérique compact qui délivre l'audio via une interface I²S. Il offre une capture audio haute qualité à faible bruit avec un amplificateur et un ADC intégrés | Le Raspberry Pi Pico utilise le microcontrôleur RP2040 double cœur ARM Cortex-M0+ fonctionnant jusqu'à 133 MHz avec 264 Ko de RAM et 2 Mo de flash. Il offre une connectivité riche comme I²C, SPI, UART, PWM, ADC et de puissants blocs PIO pour des protocoles personnalisés. Compact, peu coûteux et facile à programmer en **MicroPython** ou C/C++. | Le module de protection mémoire carte Micro SD TF offre un moyen facile d'ajouter un stockage microSD aux microcontrôleurs. Il utilise un support de carte embarqué et un décalage de niveau pour un fonctionnement sûr 3,3 V–5 V. Idéal pour de grands ensembles de données via SPI. |
| Taille | 12x14mm | 18x24,5mm | 18x21mm |
| Poids | 0,36gr | 1,66gr | 1,46gr |
| AliExpress | [INMP441](https://www.aliexpress.com/item/1005007889064664.html?spm=a2g0o.order_list.order_list_main.142.32325e5blt8IZ0) | [RP20240-Zero](https://www.aliexpress.com/item/1005007650325892.html?spm=a2g0o.order_list.order_list_main.147.32325e5blt8IZ0) | [Module SD TF](https://www.aliexpress.com/item/1005005591145849.html?spm=a2g0o.order_list.order_list_main.152.32325e5blt8IZ0) |

### Câblage
![CÂBLAGE](https://raw.githubusercontent.com/SebGalina/FPVSoundLogger/main/resources/images/wiring.png)

### Alternatives
Une alternative consiste à utiliser le rail 5V de la carte FC pour alimenter le Pi Pico. Le module carte SD SPI peut convertir les signaux de données en niveaux logique 3,3V, lui permettant d'utiliser le rail 5 V du Pi Pico. Cependant, selon la fiche technique de l'[INMP441](resources/datasheet/INMP441.pdf), la tension d'alimentation maximale ne doit pas dépasser 3,63 V, et vous **devez donc l'alimenter depuis le rail régulé 3,3V du Pi Pico**.

## Construction 

Dans un souci de légèreté et compte tenu du très faible courant nécessaire au fonctionnement du module, du câble silicone 28 AWG est largement suffisant, et vous ne devriez pas ajouter plus de 1 g à l'ensemble. J'ai découpé et collé un petit cercle de mousse — le genre que l'on trouve au fond des boîtes FC/ESC, aussi dense que possible — pour faire office de bonette/filtre anti-pop.

Faites attention à ne pas mettre de colle dans l'orifice d'entrée du microphone. Pour maintenir le tout en place, j'ai utilisé un morceau bien balèse de gaine thermorétractable pour « thermo-zipper » le tout, ainsi qu'un peu de colle chaude (la B7000 est évidemment la meilleure option, mais dur à trouver) pour maintenir en place le connecteur JST à 4 broches contre le tout.

Dans ma version à l'arrache installée dans mon Jeno 5", le module pèse environ 10 g, mais il est bien sûr largement possible de faire beaucoup mieux.

Les pointes de tension peuvent causer des parasites dans l'enregistrement. Je ne l'ai pas encore testé, mais comme mentionné dans la fiche technique de l'[INMP441](https://raw.githubusercontent.com/SebGalina/FPVSoundLogger/main/resources/datasheet/INMP441.pdf), il est recommandé d'utiliser un petit condensateur céramique de 0,1 µF entre VDD et GND.

##### Exemples
<img src="https://raw.githubusercontent.com/SebGalina/FPVSoundLogger/main/resources/images/build_example.png" width="829">
<img src="https://raw.githubusercontent.com/SebGalina/FPVSoundLogger/main/resources/images/build_example_2.png" width="829">


## Installation & Configuration

### Pi Pico : Flasher MicroPython sur un RP2040 avec Thonny

##### 1. Installer Thonny
- Téléchargez et installez [Thonny](https://thonny.org/) depuis le site officiel.  
- Ouvrez [Thonny](https://thonny.org/).

##### 2. Mettre la carte RP2040 en mode bootloader
- Branchez la carte **tout en maintenant le bouton BOOTSEL enfoncé**.  
- Relâchez le bouton une fois connecté : la carte devrait apparaître comme un lecteur USB nommé **RPI-RP2**.

##### 3. Installer MicroPython depuis [Thonny](https://thonny.org/)
- Dans Thonny, allez à :  
  **Outils → Options… → Interpréteur**  
- Sélectionnez :  
  **MicroPython (Raspberry Pi Pico / RP2040)**  
- Cliquez sur **Installer ou mettre à jour MicroPython**.  
- Sélectionnez votre périphérique **RPI-RP2**.  
- Démarrez l'installation.


<img src="https://raw.githubusercontent.com/SebGalina/FPVSoundLogger/main/resources/images/MicroPythonInstall.png"  width="829">

##### 4. Redémarrage automatique
La carte redémarrera avec MicroPython installé.  
[Thonny](https://thonny.org/) devrait maintenant afficher une invite `>>>`.

##### 5. Test rapide
Tapez :

```python
print(f"WE ARE {'fpv'.upper()}")
```

<img src="https://raw.githubusercontent.com/SebGalina/FPVSoundLogger/main/resources/images/MicroPythonInstalled.png">

##### 6. Fichiers du projet à upload
```
├── main.py                    # Script principal (s'exécute automatiquement au démarrage)
   └── lib/
       ├── sdcard.py              # Pilote de carte SD
       └── fpv_sound_logger.py    # Classe principale
```

- Dans Thonny, allez à **Affichage > Fichiers**
- Dans le panneau des fichiers de votre ordinateur (côté gauche), naviguez vers votre dossier de projet cloner
- Sélectionnez le dossier `lib`
- Clic droit → **"Téléverser vers /"**
- Puis sélectionnez `main.py`
- Clic droit → **"Téléverser vers /"**
- Thonny téléversera automatiquement toute la structure

> **Note :** Cette méthode préserve la structure des dossiers. Le dossier `lib` et son contenu seront téléversés correctement.
<p align="left">
<img src="https://raw.githubusercontent.com/SebGalina/FPVSoundLogger/main/resources/images/lib_upload_to.png">
<img src="https://raw.githubusercontent.com/SebGalina/FPVSoundLogger/main/resources/images/lib_main_uploaded.png">
</p>

### Configuration TX && Betaflight

Tout ce que vous devez savoir sur Pinio && PinioBox de Betaflight se trouve [ici](https://www.betaflight.com/docs/wiki/guides/current/Pinio-and-PinioBox), j'ai également obtenu d'excellents conseils sur le [discord officiel](https://discord.betaflight.com/) de Betaflight

- Vous devrez configurer un canal AUX sur votre TX pour Activer/Désactiver l'enregistrement

    > Je l'ai configuré pour utiliser la position centrale d'un interrupteur à trois positions mappé sur AUX6 sur ma Radiomaster Pocket fonctionnant sous EdgeTX.

- Fournissez au module une **masse commune** depuis le contrôleur de vol ainsi qu'une alimentation **3,3V** ou [5V](#alternatives)

    > Sur ma carte FC JHEMCU GF20F722, j'ai utilisé le rail 3,3V qui était initialement prévu pour un RX DSM.

- Configurez les sorties Pinio de votre contrôleur de vol en utilisant le CLI de Betaflight pour fournir les niveaux logiques requis :

    - Une Pinio pour le contrôle d'activation/désactivation de l'enregistrement

    - La seconde suivra la séquence d'armement/désarmement pour démarrer et arrêter automatiquement l'enregistrement.

    > [...]
    > 
    > resource pinio 1 B10          # remapper le pad RX3
    > 
    > resource pinio 2 B11          # remapper le pad TX3
    > 
    > set pinio_config = 1,129,1,1  # Niveau haut pour _pinio 1_ et inversé pour _pinio 2_
    > 
    > set pinio_box = 40,0,255,255  # ID 40 signifie BOXUSER1 et ID 0 Arme/Désarme

- Configurez un nouveau mode Betaflight pour **USER1**

![test](https://raw.githubusercontent.com/SebGalina/FPVSoundLogger/main/resources/images/BF_USER1.png)

### Pour les tests

Même si le rail 3,3V ou 5V utilisé pour alimenter l'enregistreur est actif pendant que [Betaflight](https://github.com/betaflight/betaflight) est connecté via USB, vous ne pourrez toujours pas démarrer l'enregistrement. Les flags de sécurité de [Betaflight](https://github.com/betaflight/betaflight) empêcheront le drone de s'armer.

Pour réellement tester  il faut connecter une Lipo et même avec l'option ***MOTOR_STOP*** activée dans l'onglet Moteurs, les moteurs brushless peuvent toujours commencer à tourner. Par conséquent, vous aurez toujours du bruit de moteur ou d'hélices dans vos enregistrements — jamais de silence. Et si vous voulez enregistrer votre voix **faites attention en vous approchant**… ou gueuler bien fort ! ^^


###### À FAIRE
Plein plein...!?