# Setting functions

Pour configurer votre BRAINZY Board et ajuster ses paramètres.

* [setMode()](./Setting-functions#setmode)
* [setWidth()](./Setting-functions#setwidth)
* [getWidth()](./Setting-functions#getwidth)
* [setDiameterWheel()](./Setting-functions#setdiameterwheel)
* [getDiameterWheel()](./Setting-functions#getdiameterwheel)
* [setMaxTranslationVelocity()](./Setting-functions#setmaxtranslationvelocity)
* [getMaxTranslationVelocity()](./Setting-functions#getmaxtranslationvelocity)
* [setMaxRotationVelocity()](./Setting-functions#setmaxrotationvelocity)
* [getMaxRotationVelocity()](./Setting-functions#getmaxrotationvelocity)
* [setTranslationAcceleration()](./Setting-functions#settranslationacceleration)
* [getTranslationAcceleration()](./Setting-functions#gettranslationacceleration)
* [setRotationAcceleration()](./Setting-functions#setrotationacceleration)
* [getRotationAcceleration()](./Setting-functions#getrotationacceleration)
* [attachMotors()](./Setting-functions#attachmotors)
* [attachEncoders()](./Setting-functions#attachencoders)
* [attachBattery()](./Setting-functions#attachbattery)

***

### setMode()

**Syntaxe**
```Arduino
myRobot.setMode(modeid);
```

**Description**

_setMode()_ permet de préciser le mode de déplacement de _myRobot_.
La fonction ne renvoie aucune variable et prend comme argument d'entrée l'une des variables _DIFFERENTIAL_ ou _OMNIDIRECTIONAL_.

**Exemples**
```Arduino
#include <BRAINZY.h>

BRAINZY myRobot;

void setup(){
 myRobot.setMode(DIFFERENTIAL);
}

void loop(){}
```

***

### setWidth()

**Syntaxe**
```Arduino
myRobot.setWidth(w);
```

**Description**

_setWidth()_ permet de redéfinir le diamètre (grandeur géométrique) de _myRobot_.
La fonction ne renvoie aucune variable et prend comme argument d'entrée un _float_ traduisant une longueur géométrique en millimètre.

**Exemples**
```Arduino
#include <BRAINZY.h>

BRAINZY myRobot;

void setup(){
 myRobot.setWidth(250.);
}

void loop(){}
```
```Arduino
#include <BRAINZY.h>

BRAINZY myRobot;
float diameter = 250.;

void setup(){
 myRobot.setWidth(diameter);
}

void loop(){}
```

***

### getWidth()

**Syntaxe**
```Arduino
myRobot.getWidth();
```

**Description**

_getWidth()_ permet de récupérer le diamètre (grandeur géométrique) de _myRobot_.
La fonction renvoie un _float_ traduisant une longueur géométrique en millimètre et ne prend aucun argument en entrée.

**Exemples**
```Arduino
#include <BRAINZY.h>

BRAINZY myRobot;
float diameter = 0.;

void setup(){
 diameter = myRobot.getWidth();
}

void loop(){}
```

***

### setDiameterWheel()

**Syntaxe**
```Arduino
myRobot.setDiameterWheel(d);
```

**Description**

_setDiameterWheel()_ permet de redéfinir le diamètre (grandeur géométrique) des roues de _myRobot_.
La fonction ne renvoie aucune variable et prend comme argument d'entrée un _float_ traduisant une longueur géométrique en millimètre.

**Exemples**
```Arduino
#include <BRAINZY.h>

BRAINZY myRobot;

void setup(){
 myRobot.setDiameterWheel(60.);
}

void loop(){}
```
```Arduino
#include <BRAINZY.h>

BRAINZY myRobot;
float diameter = 60.;

void setup(){
 myRobot.setDiameterWheel(diameter);
}

void loop(){}
```

***

### getDiameterWheel()

**Syntaxe**
```Arduino
myRobot.getDiameterWheel();
```

**Description**

_getDiameterWheel()_ permet de récupérer le diamètre (grandeur géométrique) des roues de _myRobot_.
La fonction renvoie un _float_ traduisant une longueur géométrique en millimètre et ne prend aucun argument en entrée.

**Exemples**
```Arduino
#include <BRAINZY.h>

BRAINZY myRobot;
float diameter = 0.;

void setup(){
 diameter = myRobot.getDiameterWheel();
}

void loop(){}
```

***

### setMaxTranslationVelocity()

**Syntaxe**
```Arduino
myRobot.setMaxTranslationVelocity(v)
```

**Description**

_setMaxTranslationVelocity()_ permet de redéfinir la vitesse max de translation que peut atteindre _myRobot_.
La fonction ne renvoie aucune variable et prend comme argument d'entrée un _float_ traduisant une vitesse (unité à définir).

**Exemples**
```Arduino
#include <BRAINZY.h>

BRAINZY myRobot;

void setup(){
 myRobot.setMaxTranslationVelocity(0.5);
}

void loop(){}
```
```Arduino
#include <BRAINZY.h>

BRAINZY myRobot;
float speed = 0.5;

void setup(){
 myRobot.setMaxTranslationVelocity(speed);
}

void loop(){}
```

***

### getMaxTranslationVelocity()

**Syntaxe**
```Arduino
myRobot.getMaxTranslationVelocity();
```

**Description**

_getMaxTranslationVelocity()_ permet de récupérer la vitesse max de translation que peut atteindre _myRobot_.
La fonction renvoie un _float_ traduisant une vitesse (unité à définir) et ne prend aucun argument en entrée.

**Exemples**
```Arduino
#include <BRAINZY.h>

BRAINZY myRobot;
float speed = 0.;

void setup(){
 speed = myRobot.getMaxTranslationVelocity();
}

void loop(){}
```

***

### setMaxRotationVelocity()

**Syntaxe**
```Arduino
myRobot.setMaxRotationVelocity(v)
```

**Description**

_setMaxRotationVelocity()_ permet de redéfinir la vitesse de rotation de _myRobot_.
La fonction ne renvoie aucune variable et prend comme argument d'entrée un _float_ traduisant une vitesse de rotation (unité à définir).

**Exemples**
```Arduino
#include <BRAINZY.h>

BRAINZY myRobot;

void setup(){
 myRobot.setMaxRotationVelocity(0.15);
}

void loop(){}
```
```Arduino
#include <BRAINZY.h>

BRAINZY myRobot;
float speed = 0.15;

void setup(){
 myRobot.setMaxRotationVelocity(speed);
}

void loop(){}
```

***

### getMaxRotationVelocity()

**Syntaxe**
```Arduino
myRobot.getMaxRotationVelocity();
```

**Description**

_getMaxRotationVelocity()_ permet de récupérer la vitesse de rotation de _myRobot_.
La fonction renvoie un _float_ traduisant une vitesse de rotation (unité à définir) et ne prend aucun argument en entrée.

**Exemples**
```Arduino
#include <BRAINZY.h>

BRAINZY myRobot;
float speed = 0.;

void setup(){
 speed = myRobot.getMaxRotationVelocity();
}

void loop(){}
```

***

### setTranslationAcceleration()

**Syntaxe**
```Arduino
myRobot.setTranslationAcceleration(v)
```

**Description**

_setTranslationAcceleration()_ permet de redéfinir l'accélération en translation de _myRobot_.
La fonction ne renvoie aucune variable et prend comme argument d'entrée un _float_ traduisant une accélération (unité à définir).

**Exemples**
```Arduino
#include <BRAINZY.h>

BRAINZY myRobot;

void setup(){
 myRobot.setTranslationAcceleration(0.00025);
}

void loop(){}
```
```Arduino
#include <BRAINZY.h>

BRAINZY myRobot;

float acc = 0.00025;
void setup(){
 myRobot.setTranslationAcceleration(acc);
}

void loop(){}
```

***

### getTranslationAcceleration()

**Syntaxe**
```Arduino
myRobot.getTranslationAcceleration();
```

**Description**

_getTranslationAcceleration()_ permet de récupérer l'accélération en translation de _myRobot_.
La fonction renvoie un _float_ traduisant une accélération (unité à définir) et ne prend aucun argument en entrée.

**Exemples**
```Arduino
#include <BRAINZY.h>

BRAINZY myRobot;
float acc = 0.;

void setup(){
 acc = myRobot.getMaxTranslationVelocity();
}

void loop(){}
```

***

### setRotationAcceleration()

**Syntaxe**
```Arduino
myRobot.setRotationAcceleration(v)
```

**Description**

_setRotationAcceleration()_ permet de redéfinir la accélération en rotation de _myRobot_.
La fonction ne renvoie aucune variable et prend comme argument d'entrée un _float_ traduisant une accélération (unité à définir).

**Exemples**
```Arduino
#include <BRAINZY.h>

BRAINZY myRobot;

void setup(){
 myRobot.setRotationAcceleration(0.00015);
}

void loop(){}
```
```Arduino
#include <BRAINZY.h>

BRAINZY myRobot;
float speed = 0.00015;

void setup(){
 myRobot.setRotationAcceleration(speed);
}

void loop(){}
```

***

### getRotationAcceleration()

**Syntaxe**
```Arduino
myRobot.getRotationAcceleration();
```

**Description**

_getRotationAcceleration()_ permet de récupérer l'accélération en rotation de _myRobot_.
La fonction renvoie un _float_ traduisant une accélération (unité à définir) et ne prend aucun argument en entrée.

**Exemples**
```Arduino
#include <BRAINZY.h>

BRAINZY myRobot;
float acc = 0.;

void setup(){
 acc = myRobot.getRotationAcceleration();
}

void loop(){}
```

***

### attachMotors()

**Syntaxe**
```Arduino
myRobot.attachMotors(leftmotor1,leftmotor2,rightmotor1,rightmotor2); //For differential robot
myRobot.attachMotors(leftmotor1,leftmotor2,rightmotor1,rightmotor2,frontmotor1,frontmotor2); //For omnidirectional robot
```

**Description**

_attachMotors()_ permet de définir les pins de sortie des moteurs de _myRobot_. Cette fonction est utilisée par la fonction _setMode()_. Il est important de noter que les pins associés aux connecteurs moteurs de la BRAINZY Board sont disponibles à l'aide des variables suivantes : _MOT1_1_, _MOT1_2_, _MOT2_1_, _MOT2_2_, _MOT3_1_, _MOT3_2_.

**Exemples**
```Arduino
#include <BRAINZY.h>

BRAINZY myRobot;

void setup(){
 myRobot.attachMotors(MOT1_1,MOT1_2,MOT2_1,MOT2_2,MOT3_1,MOT3_2);
}

void loop(){}
```

***

### attachEncoders()

**Syntaxe**
```Arduino
myRobot.attachEncoders(leftencoderA,leftencoderB,rightencoderA,rightencoderB); //For differential robot
myRobot.attachEncoders(leftencoderA,leftencoderB,rightencoderA,rightencoderB,frontencoderA,frontencoderB); //For omnidirectional robot
```

**Description**

_attachEncoders()_ permet de définir les pins d'entrée des codeurs incrémentaux de _myRobot_. Cette fonction est utilisée par la fonction _setMode()_. Il est important de noter que les pins associés aux connecteurs codeurs de la BRAINZY Board sont disponibles à l'aide des variables suivantes : _ENC1_A_, _ENC1_B_, _ENC2_A_, _ENC2_B_, _ENC3_A_, _ENC3_B_.

**Exemples**
```Arduino
#include <BRAINZY.h>

BRAINZY myRobot;

void setup(){
 myRobot.attachEncoders(ENC1_A, ENC1_B, ENC2_A, ENC2_B, ENC3_A, ENC3_B);
}

void loop(){}
```

***

### attachBattery()

**Syntaxe**
```Arduino
myRobot.attachBattery(firstcell,secondcell,thirdcell);
```

**Description**

_attachBattery()_ permet de définir les pins d'entrée des cellules de la batterie de _myRobot_. Cette fonction est utilisée par la fonction _setMode()_. Il est important de noter que les pins associés aux connecteurs batterie de la BRAINZY Board sont disponibles à l'aide des variables suivantes : _BATT1_, _BATT2_, _BATT3_.

**Exemples**
```Arduino
#include <BRAINZY.h>

BRAINZY myRobot;

void setup(){
 myRobot.attachBattery(BATT1, BATT2, BATT3);
}

void loop(){}
```