# NXP_CUP_S32K144
Autonomous line-following robot based on NXP S32K144 and Pixy2 vision sensor using bare-metal embedded C, SPI communication, PWM motor control and CMake/ARM GCC.

## Project Highlights

- Autonomous line-following robot
- NXP S32K144 bare-metal firmware
- Pixy2 vision sensor integration
- SPI communication using LPSPI
- Real-time line vector processing
- Servo steering control
- DC motor control through L298 driver
- Software PWM generation
- Line loss detection and recovery
- CMake-based ARM GCC build system

## Fonctionnalites

- Controle direct des registres S32K144, sans RTOS.
- Communication Pixy2 via LPSPI1 en mode SPI avec chip select.
- Parsing du protocole Pixy2 pour les fonctions Line Tracking et CCC.
- Detection de ligne simple ou double avec estimation dynamique de largeur de couloir.
- Filtrage d'erreur de trajectoire et limitation de vitesse de variation du servo.
- Gestion de perte de ligne avec maintien court puis arret.
- Variables de debug exposees en RAM pour inspection au debugger.

## Materiel

- MCU: NXP S32K144, Cortex-M4F.
- Camera: Pixy2 configuree en `Data out port = SPI with SS`.
- Direction: servo sur PTD14.
- Moteurs: L298 ou module equivalent.
- LEDs carte: PTD15 rouge, PTD16 verte, PTD0 bleue.

### Affectation des broches

| Fonction | Broche S32K144 | Remarque |
| --- | --- | --- |
| Servo | PTD14 | PWM logiciel 50 Hz |
| LED rouge | PTD15 | Active bas sur EVB |
| LED verte | PTD16 | Active bas sur EVB |
| LED bleue | PTD0 | Active bas sur EVB |
| L298 ENA | PTC3 | PWM logiciel moteur |
| L298 ENB | PTE8 | PWM logiciel moteur |
| L298 IN1 | PTE13 | Direction moteur 1 |
| L298 IN2 | PTE14 | Direction moteur 1 |
| L298 IN3 | PTE15 | Direction moteur 2 |
| L298 IN4 | PTE16 | Direction moteur 2 |
| Pixy2 SCK | PTB14 / LPSPI1_SCK | SPI mode 3 |
| Pixy2 MISO | PTB15 / LPSPI1_SIN | Camera vers MCU |
| Pixy2 MOSI | PTB16 / LPSPI1_SOUT | MCU vers camera |
| Pixy2 SS | PTB17 / LPSPI1_PCS3 | Chip select actif bas |

## Organisation

```text
project_root/
  app/                 # Reserve pour extraire la logique applicative
  device/              # Headers CMSIS/peripheriques S32K144
  docs/                # Documentation technique du projet
  linker/              # Script linker flash/RAM
  pixy2/               # Couche transport SPI et protocole Pixy2
  src/                 # Application principale et support carte
  startup/             # Startup, table vecteurs et initialisation systeme
  CMakeLists.txt       # Build CMake bare-metal ARM GCC
```

## Build

Pre-requis:

- CMake 3.20 ou plus recent.
- ARM GNU Toolchain `arm-none-eabi-gcc`.
- Un generateur CMake fonctionnel sous Windows, par exemple Ninja ou MinGW Makefiles.

Le chemin toolchain est actuellement fixe dans `CMakeLists.txt`:

```cmake
set(ARM_GCC_BIN "C:/Program Files (x86)/arm-gnu-toolchain-15.2.rel1-mingw-w64-i686-arm-none-eabi/bin")
```

Compilation:

```powershell
cmake -S . -B build -G "MinGW Makefiles"
cmake --build build -j4
```

Artefacts attendus:

- `build/s32k144_bringup.elf`
- `build/s32k144_bringup.bin`
- `build/s32k144_bringup.srec`
- `build/s32k144_bringup.map`

## Etat de validation

Une tentative de build locale a detecte ARM GCC 15.2.1, mais le generateur `Unix Makefiles` a echoue sur `C:\msys64\usr\bin\make.exe` avec `couldn't create signal pipe, Win32 error 5`. Le firmware n'a donc pas ete recompilable dans cet environnement sans changer de generateur ou reparer MSYS make.

## Documentation

Voir [docs/ANALYSE_TECHNIQUE.md](docs/ANALYSE_TECHNIQUE.md) pour l'analyse complete: architecture, fichiers, risques, recommandations et preparation GitHub.

## Licence

Code projet sous BSD-3-Clause. Les fichiers d'origine NXP/Freescale conservent leurs en-tetes et conditions de licence respectifs.
