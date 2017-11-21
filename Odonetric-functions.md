### getWheelAngularPosition()
***
**Syntaxe**
```
myRobot.getWheelAngularPosition(motorid);
```

**Description**

_getWheelAngularPosition()_ permet de récupérer la position angulaire du moteur _motorid_ de _myRobot_.
La fonction renvoie un _float_, angle en degré, et prend comme argument l'identifiant du moteur _motorid_ : _LEFTMOTOR_, _RIGHTMOTOR_, _FRONTMOTOR_.

Pour utiliser cette fonction, la fonction _run()_ doit être présente dans la loop.

**Exemples**
```
#include <BRAINZY.h>
BRAINZY myRobot;
float angle = 0.;
void setup(){
 myRobot.setMode(DIFFERENTIAL);
}
void loop(){
 myRobot.run();
 angle = myRobot.getWheelAngularPosition(LEFTMOTOR);
}
```

### resetWheelAngularPositions()
***
**Syntaxe**
```
myRobot.resetWheelAngularPositions();
```

**Description**

_resetWheelAngularPositions()_ permet de remettre la position angulaire des moteurs de _myRobot_.
La fonction ne renvoie aucune variable et ne prend aucun argument.

**Exemples**
```
#include <BRAINZY.h>
BRAINZY myRobot;
void setup(){
 myRobot.setMode(DIFFERENTIAL);
 myRobot.resetWheelAngularPositions();
}
void loop(){
 myRobot.run();
}
```

### setPosition()
***
**Syntaxe**
```
myRobot.setPosition(X,Y,R);
```

**Description**

_setPosition()_ permet de définir la position de _myRobot_. La fonction ne renvoie aucune variable et prend en arguments 3 _float_, les positions en _X_ et _Y_ (en millimètre) et l'angle _R_ (en degré).

**Exemples**
```
#include <BRAINZY.h>
BRAINZY myRobot;
void setup(){
 myRobot.setMode(DIFFERENTIAL);
 myRobot.setPosition(10.,50.,90.);
}
void loop(){
 myRobot.run();
}
```