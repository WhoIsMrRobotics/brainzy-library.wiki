### setMode()
***
**Syntax**
```
myRobot.setMode(modeid);
```

**Description**

_setMode()_ permet de préciser le mode de déplacement de _myRobot_.
La fonction ne renvoie aucune variable et prend comme argument d'entrée l'une des variables _DIFFERENTIAL_ ou _OMNIDIRECTIONAL_.

**Examples**
```
BRAINZY myRobot;
void setup(){
 myRobot.setMode(DIFFERENTIAL);
}
```

### setWidth()
***
**Syntax**
```
myRobot.setWidth(w);
```

**Description**

_setWidth()_ permet de redéfinir le diamètre (grandeur géométrique) de _myRobot_.
La fonction ne renvoie aucune variable et prend comme argument d'entrée un _float_ traduisant une longueur géométrique en millimètre.

**Examples**
```
BRAINZY myRobot;
void setup(){
 myRobot.setWidth(250.);
}
```
```
BRAINZY myRobot;
float diameter = 250.;
void setup(){
 myRobot.setWidth(diameter);
}
```

### getWidth()
***
**Syntax**
```
myRobot.getWidth();
```

**Description**

_getWidth()_ permet de récupérer le diamètre (grandeur géométrique) de _myRobot_.
La fonction renvoie un _float_ traduisant une longueur géométrique en millimètre et ne prend aucun argument en entrée.

**Examples**
```
BRAINZY myRobot;
float diameter = 0.;
void setup(){
 diameter = myRobot.getWidth();
}
```

### setDiameterWheel()
***
**Syntax**
```
myRobot.setDiameterWheel(d);
```

**Description**

_setDiameterWheel()_ permet de redéfinir le diamètre (grandeur géométrique) des roues de _myRobot_.
La fonction ne renvoie aucune variable et prend comme argument d'entrée un _float_ traduisant une longueur géométrique en millimètre.

**Examples**
```
BRAINZY myRobot;
void setup(){
 myRobot.setDiameterWheel(60.);
}
```
```
BRAINZY myRobot;
float diameter = 60.;
void setup(){
 myRobot.setDiameterWheel(diameter);
}
```

### getDiameterWheel()
***
**Syntax**
```
myRobot.getDiameterWheel();
```

**Description**

_getDiameterWheel()_ permet de récupérer le diamètre (grandeur géométrique) des roues de _myRobot_.
La fonction renvoie un _float_ traduisant une longueur géométrique en millimètre et ne prend aucun argument en entrée.

**Examples**
```
BRAINZY myRobot;
float diameter = 0.;
void setup(){
 diameter = myRobot.getDiameterWheel();
}
```

### setMaxTranslationVelocity()
***
**Syntax**
```
myRobot.setMaxTranslationVelocity(v)
```

**Description**

_setMaxTranslationVelocity()_ permet de redéfinir la vitesse de translation de _myRobot_.
La fonction ne renvoie aucune variable et prend comme argument d'entrée un _float_ traduisant une vitesse (unité à définir).

**Examples**
```
BRAINZY myRobot;
void setup(){
 myRobot.setMaxTranslationVelocity(0.5);
}
```
```
BRAINZY myRobot;
float speed = 0.5;
void setup(){
 myRobot.setMaxTranslationVelocity(speed);
}
```

### getMaxTranslationVelocity()
***
**Syntax**
```
myRobot.getMaxTranslationVelocity();
```

**Description**

_getMaxTranslationVelocity()_ permet de récupérer la vitesse de translation de _myRobot_.
La fonction renvoie un _float_ traduisant une vitesse (unité à définir) et ne prend aucun argument en entrée.

**Examples**
```
BRAINZY myRobot;
float speed = 0.;
void setup(){
 speed = myRobot.getMaxTranslationVelocity();
}
```

### setMaxRotationVelocity()
***
**Syntax**
```
myRobot.setMaxRotationVelocity(v)
```

**Description**

_setMaxRotationVelocity()_ permet de redéfinir la vitesse de rotation de _myRobot_.
La fonction ne renvoie aucune variable et prend comme argument d'entrée un _float_ traduisant une vitesse de rotation (unité à définir).

**Examples**
```
BRAINZY myRobot;
void setup(){
 myRobot.setMaxRotationVelocity(0.15);
}
```
```
BRAINZY myRobot;
float speed = 0.15;
void setup(){
 myRobot.setMaxRotationVelocity(speed);
}
```

### getMaxRotationVelocity()
***
**Syntax**
```
myRobot.getMaxRotationVelocity();
```

**Description**

_getMaxRotationVelocity()_ permet de récupérer la vitesse de rotation de _myRobot_.
La fonction renvoie un _float_ traduisant une vitesse de rotation (unité à définir) et ne prend aucun argument en entrée.

**Examples**
```
BRAINZY myRobot;
float speed = 0.;
void setup(){
 speed = myRobot.getMaxRotationVelocity();
}
```

### setTranslationAcceleration()
***
**Syntax**
```
myRobot.setTranslationAcceleration(v)
```

**Description**

_setTranslationAcceleration()_ permet de redéfinir l'accélération en translation de _myRobot_.
La fonction ne renvoie aucune variable et prend comme argument d'entrée un _float_ traduisant une accélération (unité à définir).

**Examples**
```
BRAINZY myRobot;
void setup(){
 myRobot.setTranslationAcceleration(0.00025);
}
```
```
BRAINZY myRobot;
float acc = 0.00025;
void setup(){
 myRobot.setTranslationAcceleration(acc);
}
```

### getTranslationAcceleration()
***
**Syntax**
```
myRobot.getTranslationAcceleration();
```

**Description**

_getTranslationAcceleration()_ permet de récupérer l'accélération en translation de _myRobot_.
La fonction renvoie un _float_ traduisant une accélération (unité à définir) et ne prend aucun argument en entrée.

**Examples**
```
BRAINZY myRobot;
float acc = 0.;
void setup(){
 acc = myRobot.getMaxTranslationVelocity();
}
```

### setRotationAcceleration()
***
**Syntax**
```
myRobot.setRotationAcceleration(v)
```

**Description**

_setRotationAcceleration()_ permet de redéfinir la accélération en rotation de _myRobot_.
La fonction ne renvoie aucune variable et prend comme argument d'entrée un _float_ traduisant une accélération (unité à définir).

**Examples**
```
BRAINZY myRobot;
void setup(){
 myRobot.setRotationAcceleration(0.00015);
}
```
```
BRAINZY myRobot;
float speed = 0.00015;
void setup(){
 myRobot.setRotationAcceleration(speed);
}
```

### getRotationAcceleration()
***
**Syntax**
```
myRobot.getRotationAcceleration();
```

**Description**

_getRotationAcceleration()_ permet de récupérer l'accélération en rotation de _myRobot_.
La fonction renvoie un _float_ traduisant une accélération (unité à définir) et ne prend aucun argument en entrée.

**Examples**
```
BRAINZY myRobot;
float acc = 0.;
void setup(){
 acc = myRobot.getRotationAcceleration();
}
```

### function()
***
**Syntax**
```
blabla
```

**Description**

blabla

**Examples**
```
blabla
```

### function()
***
**Syntax**
```
blabla
```

**Description**

blabla

**Examples**
```
blabla
```
