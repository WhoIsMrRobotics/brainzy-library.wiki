### setMode()
***
**Syntaxe**
```
myRobot.motorWrite(velocity, motorid);
```

**Description**

_motorWrite()_ permet de faire varier la vitesse de rotation du motor _motorid_ de _myRobot_ en faisant varier le rapport cyclique de la PWM appliquée aux bornes du moteur.
La fonction ne renvoie aucune variable et prend comme argument d'entrée le rapport cyclique _velocity_ (image de la vitesse variant de 0 à 255 - int 16 bits) et l'identifiant du moteur _motorid_ : _LEFTMOTOR_, _RIGHTMOTOR_, _FRONTMOTOR_.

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