# Odometric functions

Pour connaître la position de votre robot.

* [getWheelAngularPosition()](./Odometric-functions#getwheelangularposition)
* [resetWheelAngularPositions()](./Odometric-functions#resetwheelangularpositions)
* [setPosition()](./Odometric-functions#setposition)
* [getPosition()](./Odometric-functions#getposition)
* [getXPosition()](./Odometric-functions#getxposition)
* [getYPosition()](./Odometric-functions#getyposition)
* [getAngularPosition()](./Odometric-functions#getangularposition)

***

### getWheelAngularPosition()

**Syntaxe**
```Arduino
myRobot.getWheelAngularPosition(motorid);
```

**Description**

_getWheelAngularPosition()_ permet de récupérer la position angulaire du moteur _motorid_ de _myRobot_.
La fonction renvoie un _float_, angle en degré, et prend comme argument l'identifiant du moteur _motorid_ : _LEFTMOTOR_, _RIGHTMOTOR_, _FRONTMOTOR_.

Pour utiliser cette fonction, la fonction _[run()](./Other-functions#run)_ doit être présente dans la loop.

**Exemples**
```Arduino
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

***

### resetWheelAngularPositions()

**Syntaxe**
```Arduino
myRobot.resetWheelAngularPositions();
```

**Description**

_resetWheelAngularPositions()_ permet de remettre à zéro la position angulaire des moteurs de _myRobot_.
La fonction ne renvoie aucune variable et ne prend aucun argument.

Pour utiliser cette fonction, la fonction _[run()](./Other-functions#run)_ doit être présente dans la loop.

**Exemples**
```Arduino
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

***

### setPosition()

**Syntaxe**
```Arduino
myRobot.setPosition(X,Y,R);
```

**Description**

_setPosition()_ permet de redéfinir la position de _myRobot_. La fonction ne renvoie aucune variable et prend en arguments 3 _float_, les positions en _X_ et _Y_ (en millimètre) et l'angle _R_ (en degré).

Pour utiliser cette fonction, la fonction _[run()](./Other-functions#run)_ doit être présente dans la loop.

**Exemples**
```Arduino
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

***

### getPosition()

**Syntaxe**
```Arduino
myRobot.getPosition(&X,&Y,&R);
```

**Description**

_getPosition()_ permet de récupérer la position de _myRobot_. La fonction ne renvoie aucune variable et prend en arguments 3 pointeurs de _float_.

Pour utiliser cette fonction, la fonction _[run()](./Other-functions#run)_ doit être présente dans la loop.

**Exemples**
```Arduino
#include <BRAINZY.h>

BRAINZY myRobot;
float X,Y,R;

void setup(){
 myRobot.setMode(DIFFERENTIAL);
 myRobot.getPosition(&X,&Y,&R);
}

void loop(){
 myRobot.run();
}
```

***

### getXPosition()

**Syntaxe**
```Arduino
myRobot.getXPosition();
```

**Description**

_getXPosition()_ permet de récupérer la position selon l'axe X de _myRobot_. La fonction renvoie un _float_ image de la position selon l'axe X en millimètre et ne prend aucun argument.

Pour utiliser cette fonction, la fonction _[run()](./Other-functions#run)_ doit être présente dans la loop.

**Exemples**
```Arduino
#include <BRAINZY.h>

BRAINZY myRobot;
float X = 0.;

void setup(){
 myRobot.setMode(DIFFERENTIAL);
}

void loop(){
 myRobot.run();
 X = myRobot.getXPosition();
}
```

***

### getYPosition()

**Syntaxe**
```Arduino
myRobot.getYPosition();
```

**Description**

_getYPosition()_ permet de récupérer la position selon l'axe Y de _myRobot_. La fonction renvoie un _float_ image de la position selon l'axe Y en millimètre et ne prend aucun argument.

Pour utiliser cette fonction, la fonction _[run()](./Other-functions#run)_ doit être présente dans la loop.

**Exemples**
```Arduino
#include <BRAINZY.h>

BRAINZY myRobot;
float Y = 0.;

void setup(){
 myRobot.setMode(DIFFERENTIAL);
}

void loop(){
 myRobot.run();
 Y = myRobot.getYPosition();
}
```

***

### getAngularPosition()

**Syntaxe**
```Arduino
myRobot.getAngularPosition();
```

**Description**

_getAngularPosition()_ permet de récupérer la position angulaire de _myRobot_. La fonction renvoie un _float_ image de la position angulaire en degré et ne prend aucun argument.

Pour utiliser cette fonction, la fonction _[run()](./Other-functions#run)_ doit être présente dans la loop.

**Exemples**
```Arduino
#include <BRAINZY.h>

BRAINZY myRobot;
float R = 0.;

void setup(){
 myRobot.setMode(DIFFERENTIAL);
}

void loop(){
 myRobot.run();
 R = myRobot.getAngularPosition();
}
```