# BRAINZY Functions

La classe BRAINZY présente de nombreuses fonctions permettant de simplifier la programmation de votre BRAINZY Board.
Nous pouvons distinguer 4 catégories de fonctions. Rappelons aussi que vous pouvez utiliser toutes les [fonctions proposées par Arduino](https://www.arduino.cc/reference/en/).

### Setting functions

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

### Control functions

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

### Odometric functions

Pour connaître la position de votre robot.

* [getWheelAngularPosition()](./Odometric-functions#getwheelangularposition)
* [resetWheelAngularPositions()](./Odometric-functions#resetwheelangularpositions)
* [setPosition()](./Odometric-functions#setposition)
* [getPosition()](./Odometric-functions#getposition)
* [getXPosition()](./Odometric-functions#getxposition)
* [getYPosition()](./Odometric-functions#getyposition)
* [getAngularPosition()](./Odometric-functions#getangularposition)

### Other functions

* [getVoltage()](./Other-functions#getvoltage)
* [blink()](./Other-functions#blink)
* [noBlink()](./Other-functions#noblink)
* [run()](./Other-functions#run)