# Other functions

* [getVoltage()](./Other-functions#getvoltage)
* [blink()](./Other-functions#blink)
* [noBlink()](./Other-functions#noblink)
* [run()](./Other-functions#run)

***

### getVoltage()

**Syntaxe**
```Arduino
myRobot.getVoltage();
myRobot.getVoltage(cellid);
```

**Description**

_getVoltage()_ permet de récupérer la tension de la batterie de _myRobot_.
La fonction renvoie un _float_, tension en volt, et peut prend comme argument l'identifiant _cellid_ d'une cellule de la batterie : _FIRSTCELL_, _SECONDCELL_, _THIRDCELL_. Si cet argument est saisi, la tension sera celle de la cellule sélectionnée dans la cas contraire il s'agira de la tension totale de la batterie.

Pour utiliser cette fonction, la fonction _[run()](./Other-functions#run)_ doit être présente dans la loop.

**Exemples**
```Arduino
#include <BRAINZY.h>

BRAINZY myRobot;
float voltage = 0.;

void setup(){
 myRobot.setMode(DIFFERENTIAL);
}

void loop(){
 myRobot.run();
 voltage = myRobot.getVoltage();
}
```
```Arduino
#include <BRAINZY.h>

BRAINZY myRobot;
float voltage = 0.;

void setup(){
 myRobot.setMode(DIFFERENTIAL);
}

void loop(){
 myRobot.run();
 voltage = myRobot.getVoltage(FIRSTCELL);
}
```

***

### blink()

**Syntaxe**
```Arduino
myRobot.blink(duration);
```

**Description**

_blink()_ permet de faire clignoter la led présente sur la BRAINZY Board (identifiée par le pin _LED_ONBOARD_). La fonction ne renvoie aucune variable et prend comme un argument la période _duration_ (_unsigned long_ en milliseconde) de clignotement.

Pour utiliser cette fonction, la fonction _[run()](./Other-functions#run)_ doit être présente dans la loop.

**Exemples**
```Arduino
#include <BRAINZY.h>

BRAINZY myRobot;

void setup(){
 myRobot.setMode(DIFFERENTIAL);
 myRobot.blink(1000);
}

void loop(){
 myRobot.run();
}
```
```Arduino
#include <BRAINZY.h>

BRAINZY myRobot;
unsigned long duration = 1000;

void setup(){
 myRobot.setMode(DIFFERENTIAL);
 myRobot.blink(duration);
}

void loop(){
 myRobot.run();
}
```

***

### noBlink()

**Syntaxe**
```Arduino
myRobot.noBlink();
```

**Description**

_noBlink()_ permet d'arrêter le clignotement de la led présente sur la BRAINZY Board (identifiée par le pin _LED_ONBOARD_) si la fonction _blink()_ a été appelée. La fonction ne renvoie aucune variable et ne prend aucun argument.

Pour utiliser cette fonction, la fonction _[run()](./Other-functions#run)_ doit être présente dans la loop.

**Exemples**
```Arduino
#include <BRAINZY.h>

BRAINZY myRobot;

void setup(){
 myRobot.setMode(DIFFERENTIAL);
 myRobot.blink(1000);
}

void loop(){
 myRobot.run();
 myRobot.noBlink();
}
```

***

### run()

**Syntaxe**
```Arduino
myRobot.run();
```

**Description**

_run()_ est une fonction essentielle, elle assure l'execution des routines de _myRobot_. La fonction ne renvoie aucune variable et ne prend aucun argument et se place dans la _loop()_.

**Exemples**
```Arduino
#include <BRAINZY.h>

BRAINZY myRobot;

void setup(){
 myRobot.setMode(DIFFERENTIAL);
}

void loop(){
 myRobot.run();
}
```