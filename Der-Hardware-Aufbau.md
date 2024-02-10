## Der Aufbau:
ist relativ einfach. Da die zwei Sensoren mit jeweils 5 Volt und über I2C laufen kann man die einfach zusammenhängen.
Später wird im Code dann mit verschiedenen Adressen über den I2C Bus die Werte nacheinander abgefragt.

Hier mal ein Bild der benötigten Bauteile:

![Bauteile](https://github.com/Cynobs-repo/poor_mans_fpv_headtracker/assets/69213611/46e548dd-5b00-4a48-871b-e8911ffdd26a)

_von l.n.r. Arduino Pro Mini 5V/16Mhz, MPU6050 Gyrosensor, GY271 Kompass_




Wunderbarer Weise haben die Hersteller von den Sensoren die Anschlüsse gleich aus den Bauteilen herausgeführt so dass man die zwei Baugruppen einfach mit einem Stück (4Pins)
Stiftsockelleiste miteinander verlöten kann. Der schwarze Sockel der Leiste wird dabei als Abstandshalter für dazwischen missbraucht.

![schaltung_view0](https://github.com/Cynobs-repo/poor_mans_fpv_headtracker/assets/69213611/62b4e6da-f133-45c0-959e-af8a05aa12fe) ![Gyro_kopmpass_verlötet0](https://github.com/Cynobs-repo/poor_mans_fpv_headtracker/assets/69213611/4633588e-3ffc-444b-945d-754104b08c3b)

Bitte beim verlöten darauf achten das sich die zwei Platinen nicht woanders miteinander berühren. 
Auch sollten sie möglichst im rechten Winkel und parallel zueinander stehen.

Bevor man anfängt bitte die aufgedruckten Drehachsen der Sensoren merken. Bei mir war es so das durch das stacken die X/Y Achsen des Gyros zum Kompass um 90° verdreht sind.
Wenn man es weiß kann man später im Code die Rechnung anpassen.
Dem Sensor ist es eigentlich egal in welche Richtung er misst - nur müssen halt auf beiden die Richtungen zueinander stimmen.



Auf dem Arduino benötigen wir die Pins:

* VCC = +5V Versorgung der Sensoren

* GND = gemeinsame Masse

* Pin A4 = SDA (I2C)

* Pin A5 = SCL (I2C)


Die Pins A4/A5 sitzen ein wenig nach innen versetzt neben dem VCC Pin. Der GND wird am besten von gegenüber genommen.
Das macht man weil wenn man den Arduino über RAW mit z.B. einem 2S Lipo befeuern möchte man zum anschließen daneben gleich noch den passenden Massepunkt beibehält.




An die oberen Enden der Stiftsockelpins des Sensorenpacks hab ich dann vier kurze Litzen angelötet und diese mit dem Arduino verbunden.
Somit hat man folgende Schaltung für die Kommunikation zwischen Arduino und den Sensoren:


**Arduino      <<>>     MPU6050     <<>>      GY271**


VCC    <<>>     VCC    <<>>     VCC

GND    <<>>     GND    <<>>     GND

A4     <<>>     SDA    <<>>     SDA

A5     <<>>     SCL    <<>>     SCL




Wie schon geschrieben wurde bekommt man das PPM Signal an Pin 10 unten rechts in der Ecke aus dem Arduino heraus.
Passenderweise liegt drei Lötaugen daneben noch ein Masseanschluss für den Stecker für die Funke.
Bei meiner MX20 kommt das Signal auf die Spitze und die Masse wird auf den Hals des Steckers gelegt.
Da der Arduino 5V Pegel ausgibt sollte man beachten was die eigene Funke als Eingangspegel verträgt und gegebenfalls noch einen Spannungsteiler oder so davor schalten.


Und um den Gimbal mit unserer Kopfhaltung zu synchronisieren brauchen wir noch einen Taster.
Den hab ich mal (bietet sich an) auf den Pin A6 gelegt. Wir benutzen später den internen Pullup Widerstand im Arduino und messen gegen Masse, spart Bauteile.

_Schaltung einfach gezeichnet:_
![Schaltung_all](https://github.com/Cynobs-repo/poor_mans_fpv_headtracker/assets/69213611/38a9598d-9de9-4bf7-8f95-769c2b2890d5)


Die Stromversorung kann wie erwähnt über einen Akku welcher an RAW/Masse am Arduino angeschlossen wird realisieren oder aber man klaut wie ich
vom Dataport der Funke den Saft von +5V und verbindet diesen mit dem VIn Port am Arduino welcher auch fürs flashen benötigt wird.