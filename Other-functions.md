### Other functions
* [getVoltage()](./Other-functions#getvoltage)
* [blink()](./Other-functions#blink)
* [noBlink()](./Other-functions#noblink)
* [run()](./Other-functions#run)

### getVoltage()
***
**Syntaxe**
```
myRobot.getVoltage();
myRobot.getVoltage(cellid);
```

**Description**

_getVoltage()_ permet de récupérer la tension de la batterie de _myRobot_.
La fonction renvoie un _float_, tension en volt, et peut prend comme argument l'identifiant _cellid_ d'une cellule de la batterie : _FIRSTCELL_, _SECONDCELL_, _THIRDCELL_. Si cet argument est saisi, la tension sera celle de la cellule sélectionnée dans la cas contraire il s'agira de la tension totale de la batterie.

Pour utiliser cette fonction, la fonction _run()_ doit être présente dans la loop.

**Exemples**
```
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
```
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

### blink()
***
**Syntaxe**
```
myRobot.blink();
```

**Description**

Coming soon...

**Exemples**
```
Coming soon...
```

### noBlink()
***
**Syntaxe**
```
myRobot.noBlink();
```

**Description**

Coming soon...

**Exemples**
```
Coming soon...
```

### run()
***
**Syntaxe**
```
myRobot.run();
```

**Description**

Coming soon...

**Exemples**
```
Coming soon...
```