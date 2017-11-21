### setMode()
***
**Syntaxe**
```
myRobot.motorWrite(velocity, motorid);
```

**Description**

_motorWrite()_ permet de faire varier la vitesse de rotation du motor _motorid_ de _myRobot_ en faisant varier le rapport cyclique de la PWM appliquée aux bornes du moteur.
La fonction ne renvoie aucune variable et prend comme argument d'entrée le rapport cyclique _velocity_ (image de la vitesse variant de 0 à 255 - int 16 bits) et l'identifiant du moteur _motorid_ : _LEFTMOTOR_, _RIGHTMOTOR_, _FRONTMOTOR_.

Cette fonction est utiliser dans la fonction _setSpeed()_.

**Exemples**
```
#include <BRAINZY.h>
BRAINZY myRobot;
void setup(){
 myRobot.setMode(DIFFERENTIAL);
 myRobot.motorWrite(100,LEFTMOTOR);
}
void loop(){}
```

### setSpeed()
***
**Syntaxe**
```
myRobot.setSpeed(translationvelocity,angularvelocity); //For differential robot
myRobot.setSpeed(xvelocity,yvelocity,angularvelocity); //For omnidirectional robot
```

**Description**

_setSpeed()_ permet de définir la vitesse de translation et rotation de _myRobot_. La fonction ne renvoie aucune variable et prend comme argument d'entrée des grandeurs images des vitesses de translation et rotation variant de 0 à 255 - int 16 bits.

Cette fonction est utilisée dans les fonctions _stop()_, _translate()_, _turn()_.

**Exemples**
```
#include <BRAINZY.h>
BRAINZY myRobot;
void setup(){
 myRobot.setMode(OMNIDIRECTIONAL);
 myRobot.setSpeed(100,200,0);
}
void loop(){}
```