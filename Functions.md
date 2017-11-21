# BRAINZY Class
La classe BRAINZY présente de nombreuses fonctions permettant de simplifier la programmation de votre BRAINZY Board.
| Setup functions            | Control functions |      |     |
| :------------------------: |:-----------------:| :---:|:---:|
| setMode                    | motorWrite        | getWheelAngularPosition | getVoltage |
| setWidth                   | setSpeed          | resetWheelAngularPositions | blink |
| getWidth                   | slaved            | setPosition | noBlink |
| setDiameterWheel           | noSlaved          | getPosition | run |
| getDiameterWheel           | stop              | getXPosition |
| setMaxTranslationVelocity  | translate         | getYPosition |
| getMaxTranslationVelocity  | turn              | getAngularPosition |
| setMaxRotationVelocity     | isActionDone      | readOrders |
| getMaxRotationVelocity     |  |  |
| setTranslationAcceleration |  |  | 
| getTranslationAcceleration |  |  |
| setRotationAcceleration    |  |  |
| getRotationAcceleration    |  |  |
| attachMotors               |  |  |
| attachEncoders             |  |  |
| attachBattery              |  |  |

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