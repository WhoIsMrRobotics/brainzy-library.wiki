# Control functions

Pour déplacer votre robot.

* [motorWrite()](./Control-functions#motorwrite)
* [setSpeed()](./Control-functions#setspeed)
* [slaved()](./Control-functions#slaved)
* [noSlaved()](./Control-functions#noslaved)
* [stop()](./Control-functions#stop)
* [goTo()](./Control-functions#goto)
* [turnTo()](./Control-functions#turnto)
* [translate()](./Control-functions#translate)
* [turn()](./Control-functions#turn)
* turnAround() -- coming soon --
* [isActionDone()](./Control-functions#isactiondone)
* [readOrders()](./Control-functions#readorders)

***

### setMode()

**Syntaxe**
```Arduino
myRobot.motorWrite(velocity, motorid);
```

**Description**

_motorWrite()_ permet de faire varier la vitesse de rotation du motor _motorid_ de _myRobot_ en faisant varier le rapport cyclique de la PWM appliquée aux bornes du moteur.
La fonction ne renvoie aucune variable et prend comme argument d'entrée le rapport cyclique _velocity_ (image de la vitesse variant de 0 à 255 - int 16 bits) et l'identifiant du moteur _motorid_ : _LEFTMOTOR_, _RIGHTMOTOR_, _FRONTMOTOR_.

Cette fonction est utiliser dans la fonction _setSpeed()_.

**Exemples**
```Arduino
#include <BRAINZY.h>

BRAINZY myRobot;

void setup(){
 myRobot.setMode(DIFFERENTIAL);
 myRobot.motorWrite(100,LEFTMOTOR);
}

void loop(){}
```

***

### setSpeed()

**Syntaxe**
```Arduino
myRobot.setSpeed(angularvelocity,translationvelocity); //For differential robot
myRobot.setSpeed(angularvelocity,xvelocity,yvelocity); //For omnidirectional robot
```

**Description**

_setSpeed()_ permet de définir la vitesse de translation et rotation de _myRobot_. La fonction ne renvoie aucune variable et prend comme argument d'entrée des grandeurs images des vitesses de translation et rotation variant de -255 à 255 - int 16 bits.

Cette fonction est utilisée dans les fonctions _stop()_, _translate()_, _turn()_, _turnTo()_, _goTo()_.

**Exemples**
```Arduino
#include <BRAINZY.h>

BRAINZY myRobot;

void setup(){
 myRobot.setMode(OMNIDIRECTIONAL);
 myRobot.setSpeed(0,100,200);
}

void loop(){}
```
```Arduino
#include <BRAINZY.h>

BRAINZY myRobot;

void setup(){
 myRobot.setMode(DIFFERENTIAL);
 myRobot.setSpeed(100,0);
}

void loop(){}
```

***

### slaved()

**Syntaxe**
```Arduino
myRobot.slaved();
```

**Description**

_slaved()_ permet d'activer l'asservissement en position de la fonction _run()_. La fonction ne renvoie aucune variable et ne prend aucun argument.

**Exemples**
```Arduino
#include <BRAINZY.h>

BRAINZY myRobot;

void setup(){
 myRobot.setMode(OMNIDIRECTIONAL);
 myRobot.slaved();
}

void loop(){
 myRobot.run();
}
```

***

### slaved()

**Syntaxe**
```Arduino
myRobot.noSlaved();
```

**Description**

_noSlaved()_ permet de désactiver l'asservissement en position de la fonction _run()_. La fonction ne renvoie aucune variable et ne prend aucun argument.

**Exemples**
```Arduino
#include <BRAINZY.h>

BRAINZY myRobot;

void setup(){
 myRobot.setMode(OMNIDIRECTIONAL);
 myRobot.noSlaved();
}

void loop(){
 myRobot.run();
}
```

***

### stop()

**Syntaxe**
```Arduino
myRobot.stop();
```

**Description**

_stop()_ permet d'arrêter le déplacement de _myRobot_. La fonction ne renvoie aucune variable et ne prend aucun argument.

**Exemples**
```Arduino
#include <BRAINZY.h>

BRAINZY myRobot;

void setup(){
 myRobot.setMode(OMNIDIRECTIONAL);
 myRobot.stop();
}

void loop(){
 myRobot.run();
}
```

***

### goTo()

**Syntaxe**
```Arduino
myRobot.goTo(Xt,Yt); //Only for omnidirectional robot
```

**Description**

_goTo()_ permet un déplacement absolu en translatant _myRobot_ aux coordonnées (_Xt_,_Yt_).
Cette fonction ne peut être utilisée que si l'asservissement est activé (cf. la fonction [_slaved()_](./Control-functions#slaved)). La fonction ne renvoie aucune variable et prend comme arguments les coordonnées du point d'arrivé (en millimètre - _float_).

**Exemples**
```Arduino
#include <BRAINZY.h>

BRAINZY myRobot;

void setup(){
 myRobot.setMode(OMNIDIRECTIONAL);
 myRobot.slaved();
 myRobot.goTo(500.,200.);
}

void loop(){
 myRobot.run();
}
```

***

### turnTo()

**Syntaxe**
```Arduino
myRobot.turnTo(angle);
myRobot.turnTo(angle,rounds);
```

**Description**

_turnTo()_ permet un déplacement absolu en tournant _myRobot_.
Cette fonction ne peut être utilisée que si l'asservissement est activé (cf. la fonction [_slaved()_](./Control-functions#slaved)). La fonction ne renvoie aucune variable et prend comme arguments un angle de rotation (_float_ en degré), cette angle doit être compris entre plus ou moins 360° et un nombre de tours (_unsigned int_).

**Exemples**
```Arduino
#include <BRAINZY.h>

BRAINZY myRobot;

void setup(){
 myRobot.setMode(OMNIDIRECTIONAL);
 myRobot.slaved();
 myRobot.turnTo(90.);
}

void loop(){
 myRobot.run();
}
```
```Arduino
#include <BRAINZY.h>

BRAINZY myRobot;

void setup(){
 myRobot.setMode(OMNIDIRECTIONAL);
 myRobot.slaved();
 myRobot.turnTo(10.,2);
}

void loop(){
 myRobot.run();
}
```

***

### translate()

**Syntaxe**
```Arduino
myRobot.translate(distance); //For differentiel robot
myRobot.translate(distance,direction); //For omnidirectional robot
```

**Description**

_translate()_ permet un déplacement relatif en translatant _myRobot_.
Cette fonction ne peut être utilisée que si l'asservissement est activé (cf. la fonction [_slaved()_](./Control-functions#slaved)). La fonction ne renvoie aucune variable et prend comme arguments la distance (_float_ en millimètre) à parcourir et la direction de déplacement. Ce dernier argument est facultatif (par défaut 0°) et concerne uniquement le mode omnidirectionel.

**Exemples**
```Arduino
#include <BRAINZY.h>

BRAINZY myRobot;

void setup(){
 myRobot.setMode(OMNIDIRECTIONAL);
 myRobot.slaved();
 myRobot.translate(500.,200.);
}

void loop(){
 myRobot.run();
}
```
```Arduino
#include <BRAINZY.h>

BRAINZY myRobot;

void setup(){
 myRobot.setMode(DIFFERENTIAL);
 myRobot.slaved();
 myRobot.translate(1000.);
}

void loop(){
 myRobot.run();
}
```

***

### turn()

**Syntaxe**
```Arduino
myRobot.turn(angle);
myRobot.turn(angle,rounds);
```

**Description**

_turn()_ permet un déplacement relatif en tournant _myRobot_.
Cette fonction ne peut être utilisée que si l'asservissement est activé (cf. la fonction [_slaved()_](./Control-functions#slaved)). La fonction ne renvoie aucune variable et prend comme arguments un angle de rotation (_float_ en degré), cette angle doit être compris entre plus ou moins 360° et un nombre de tours (_unsigned int_).

**Exemples**
```Arduino
#include <BRAINZY.h>

BRAINZY myRobot;

void setup(){
 myRobot.setMode(OMNIDIRECTIONAL);
 myRobot.slaved();
 myRobot.turn(90.);
}

void loop(){
 myRobot.run();
}
```
```Arduino
#include <BRAINZY.h>

BRAINZY myRobot;

void setup(){
 myRobot.setMode(OMNIDIRECTIONAL);
 myRobot.slaved();
 myRobot.turn(10.,2);
}

void loop(){
 myRobot.run();
}
```

***

### isActionDone()

**Syntaxe**
```Arduino
myRobot.isActionDone();
```

**Description**

_isActionDone()_ permet de vérifier si _myRobot_ a finit une action/déplacement, cette fonction ne peut être utilisée que si l'asservissement est activé (cf. la fonction [_slaved()_](./Control-functions#slaved)). La fonction renvoie un booléen FALSE si _myRobot_ est en déplacement, TRUE sinon et ne prend aucun argument.

**Exemples**
```Arduino
#include <BRAINZY.h>

BRAINZY myRobot;
bool ok = FASLE;

void setup(){
 myRobot.setMode(OMNIDIRECTIONAL);
 myRobot.slaved();
}

void loop(){
 myRobot.run();
 ok = myRobot.isActionDone();
}
```

***

### readOrders()

**Syntaxe**
```Arduino
myRobot.readOrders(file);
```

**Description**

_readOrders()_ est une fonction permettant de lire les instructions d'un fichier _.txt_ stockées sur une carte microSD.
Une instruction est de la forme : `M 500 100;`. Elle commence par une lettre se finit par un point virgule et peut contenir un ou plusieurs arguments.

Le tableau suivant présente les différentes instructions possible.

| Lettre        | nom           | Exemple      |
| :-----------: |---------------|--------------|
| `S`           | Stop          | `S;`         |
| `M`           | Move          | `S 500 100;` |
| `T`           | Turn          | `T 90;`      |
| `P`           | Print         | `P Hello;`   |
| `C`           | Coordinates   | `C 0 0 180;` |

**Exemples**
```Arduino
#include <BRAINZY.h>

BRAINZY myRobot;
File myFile;

void setup() {
  myRobot.setMode(OMNIDIRECTIONAL);
  myRobot.slaved();

  SD.begin(BUILTIN_SDCARD);
  myFile = SD.open("namefile.txt", FILE_READ);
}

void loop() {
  myRobot.run();
  myRobot.readOrders(myFile);
}
```