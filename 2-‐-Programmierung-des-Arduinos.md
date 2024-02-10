Jetzt kommen wir zum interessanteren Teil: der Software!

Anstelle jetzt einfach nur Code hinzurotzen versuch ich mal aufzuschlüsseln was da eigentlich passiert.

Man hat ja immer den gleichen Durchlauf:

Rohdaten von der MPU6050 und von dem GY271 sammeln > man benötigt von beiden Sensoren Daten denn der Gyro kann nur feststellen wohin es im Raum geht. Der Kompass bringt nur valide Daten wenn er flach auf dem Tisch liegt. Sobald er schief gehalten wird verfälscht es die Himmelsrichtung welche angezeigt wird.

Mit beiden Modulen zusammen können wir aber die Fehler herausrechnen.

Wenn man jetzt die Werte umrechnet erhält man ein böses zittern da die Sensoren nicht so genau arbeiten und je nach Umfeld (Metall, Stromkasten o.ä) auch gestörte Werte liefern können.

Dem wirkt man entgegen indem man die gewonnenen Daten in einen Kalman Filter steckt welcher einem den zittrigen Input glättet.
Toppen kann man das noch mit nem danach geschaltenen PID Regler (Da bin ich aber selbst noch am wursteln).
Am Ende hat man schön saubere und nicht zitternde Werte welche man in die Pulselänge des PPM Signals umrechnet.
Der Timer1 des Arduinos macht dann den Rest und erzeugt ein PPM Signal an Pin 10 des Arduinos.


***

### Aufbau:

Zuerst müssen wir bevor wir die Daten holen unsere zwei Sensoren startklar machen.
Da das ganze über die I2C Wire Library des Arduinos läuft müssen wir zuerst mit

```c++
#include <Wire.h> //I2C Arduino Library
```

die Wire Bibliothek laden.

Um den Kompass anzusprechen und einzustellen benötigen wir folgenden Codeschnipsel:

```c++
int compassx,compassy,compassz; //triple axis data

//I2C address of the QMC5883L
#define ADDR  0x0d
//values for the QMC5883 control register 1
//operating mode
#define Mode_StandBy    0b00000000
#define Mode_Continuous 0b00000001
//Output data rate
#define ODR_10Hz        0b00000000
#define ODR_50Hz        0b00000100
#define ODR_100Hz       0b00001000
#define ODR_200Hz       0b00001100
//Measure range
#define RNG_2G          0b00000000
#define RNG_8G          0b00010000
//Over sampling rate
#define OSR_512         0b00000000
#define OSR_256         0b01000000
#define OSR_128         0b10000000
#define OSR_64          0b11000000

void compassSetup()
{
  Wire.begin();
  Serial.println("Start Compass");
  softReset();
  setCtrlRegister(OSR_256,RNG_2G,ODR_200Hz,Mode_Continuous);
  Serial.println("Compass init done");
  return;
}

//function to write data into a register on QMC5883L
void writeRegister(uint8_t reg, uint8_t val){
  Wire.beginTransmission(ADDR); //start talking
  Wire.write(reg);
  Wire.write(val);
  Wire.endTransmission();
}

//function to read results from QMC5883L
void readCompassData(uint16_t * compassx, uint16_t * compassy, uint16_t * compassz) {
  Wire.beginTransmission(ADDR);
  Wire.write(0x00);
  Wire.endTransmission();
  Wire.requestFrom(ADDR, 6);
  *compassx = Wire.read(); //LSB  x
  *compassx |= Wire.read() << 8; //MSB  x
  *compassy = Wire.read(); //LSB  z
  *compassy |= Wire.read() << 8; //MSB z
  *compassz = Wire.read(); //LSB y
  *compassz |= Wire.read() << 8; //MSB y
}

//function to set the control register 1 on QMC5883L
void setCtrlRegister(uint8_t overSampling, uint8_t range, uint8_t dataRate, uint8_t mode) {
  writeRegister(9,overSampling | range | dataRate | mode);
}

//function to reset QMC5883L
void softReset() {
  writeRegister(0x0a,0x80);
  writeRegister(0x0b,0x01);
}
```


Mit der Funktion "compassSetup()" startet man in der Setup Routine des Arduinos den GY271 Kompass.
In dieser kann man in der Methode "setCtrlRegister(..." Die Startparameter des Kompasses eingestellt werden. Welche da möglich sind kann man aus den #defines weiter oben entnehmen.

Die "readCompassData" Funktion liest in der loop bei Aufruf die X/Y/Z Rohdaten des Kompass ein und aktualisiert die compassx /..y /..z Variablen.


Jetzt das gleiche für den Gyro (MPU6050):


```c++

// Setup MPU6050
const int MPU_addr=0x68;  // I2C address of the MPU-6050
int16_t GyX,GyY,GyZ,AcX,AcY,AcZ,Tmp;


void gyroSetup()
{
  Serial.println("Initializing Gyroscope...");
  Wire.begin();
  Wire.beginTransmission(MPU_addr);
  Wire.write(0x6B);  // PWR_MGMT_1 register
  Wire.write(0);     // set to zero (wakes up the MPU-6050)
  Wire.endTransmission(true);
  Serial.println("Initialization Complete");
  // GetCalibrationData();
  return;
}

//function to read results from Gyroscope
void readGyroData(int16_t * AcX, int16_t * AcY, int16_t * AcZ, int16_t * Tmp, int16_t * GyX, int16_t * GyY, int16_t * GyZ) {
  Wire.beginTransmission(MPU_addr);
  Wire.write(0x3B);  // starting with register 0x3B (ACCEL_XOUT_H)
  Wire.endTransmission(false);
  Wire.requestFrom(MPU_addr,14,true);  // request a total of 14 registers
  *AcX=Wire.read()<<8|Wire.read();  // 0x3B (ACCEL_XOUT_H) & 0x3C (ACCEL_XOUT_L)
  *AcY=Wire.read()<<8|Wire.read();  // 0x3D (ACCEL_YOUT_H) & 0x3E (ACCEL_YOUT_L)
  *AcZ=Wire.read()<<8|Wire.read();  // 0x3F (ACCEL_ZOUT_H) & 0x40 (ACCEL_ZOUT_L)
  *Tmp=Wire.read()<<8|Wire.read();  // 0x41 (TEMP_OUT_H) & 0x42 (TEMP_OUT_L)
  *GyX=Wire.read()<<8|Wire.read();  // 0x43 (GYRO_XOUT_H) & 0x44 (GYRO_XOUT_L)
  *GyY=Wire.read()<<8|Wire.read();  // 0x45 (GYRO_YOUT_H) & 0x46 (GYRO_YOUT_L)
  *GyZ=Wire.read()<<8|Wire.read();  // 0x47 (GYRO_ZOUT_H) & 0x48 (GYRO_ZOUT_L)
}

```

Wie schwer zu vermuten ist wird die "gyroSetup()" Routine beim Start des Arduinos aufgerufen um den MPU6050 zu initialisieren.
Mit der "readGyroData(...)" Methode kann man die aktuellen Werte aktualisieren. Da wir bei dem Gyro nicht viel einstellen möchten hält sich der Code ziemlich kurz.

In der Arduino mainloop kann man jetzt über die zwei read... Funktionen die jeweiligen Sensordaten aktualisieren und verarbeiten.
das sieht dann so aus:


```c++
// get Data
void loop(){
  readCompassData(&compassx, &compassy, &compassz);
  readGyroData(&AcX, &AcY, &AcZ, &Tmp, &GyX, &GyY, &GyZ);

  ...

```

Um die Werte von Gier und Nickwinkel zu erstellen errechnet man zuerst aus den Rohdaten des Gyros:
Zuerst muss man zwei Variablen deklarieren für Gier und Nick.

```c++
double gier, nick;
```

Dann kann man mit folgender Rechnung die Werte der Beschleunigungfür die jeweiligen Achsen bestimmen:

```c++
gier = atan2((double)-AcX, sqrt((long)AcZ*(long)AcZ + (long)AcY*(long)AcY));
nick = atan2((double)AcY, sqrt((long)AcZ*(long)AcZ  + (long)AcX*(long)AcX));
```
Doch halt! Die Sensoren welche ich weiter oben verwendet habe haben doch die X und Y Achsen vertauscht.
Also passen wir die Rechnung an:

```c++
gier = atan2((double)-AcY, sqrt((long)AcZ*(long)AcZ + (long)AcX*(long)AcX));
nick = atan2((double)AcX, sqrt((long)AcZ*(long)AcZ  + (long)AcY*(long)AcY));
```
Da wir jetzt wissen wie schief wir im Raum stehn können wir mit den Werten unseren Kompass wieder gerade rechnen.
Also mal wieder einige Variablen deklarieren:

```c++
double X_h, Y_h, azimuth;
```

und den Winkel des Kompass kompensieren:

```c++
X_h = (double)compassx*cos(gier) + (double)compassy*sin(nick)*sin(gier) + (double)compassz*cos(nick)*sin(gier);
Y_h = (double)compassy*cos(nick) - (double)compassz*sin(nick);
azimuth = atan2(Y_h, X_h);
if(azimuth < 0) { /* Convert Azimuth in the range (0, 2pi) */
azimuth = 2*M_PI + azimuth;
}


```

Jetzt haben wir zwei Werte - einmal den azimuth und einmal den Nick.
Da diese stark flattern führe ich diese zum beruhigen einem Kalman Filter zu...
Aus der Arduino IDE hauseigenen Library Managers hab ich mir die "SimpleKalmanFilter" von Denys Sene installiert.

Also importieren wir dessen Lib und legen die Startparameter fest:

```c++
#include <SimpleKalmanFilter.h>

//  SimpleKalmanFilter(e_mea, e_est, q);
//  e_mea: Measurement Uncertainty
//  e_est: Estimation Uncertainty
//  q: Process Noise
SimpleKalmanFilter azimuthKalmanFilter(0.2, 0.2, 0.01);
SimpleKalmanFilter nickKalmanFilter(0.2, 0.2, 0.01);
float Kalman_azi, Kalman_nick;
```

Die Werte (0.2, 0.2, 0.01) mit welchen die zwei Filter gestartet werden sind bis jetzt grob geschätzt und müssen ziemlich warscheinlich angepasst werden.
die Fließkommavariblen benötigt man um die Ausgabe der zwei Filter aufzunehmen.
Nun füttert man den Kalmanfilter und liest die geglätteten Werte in die zwei Fließkommavariable "Kalman_azi" und "Kalman_nick".

```c++
Kalman_azi = azimuthKalmanFilter.updateEstimate(azimuth);
Kalman_nick = nickKalmanFilter.updateEstimate(nick);
```
An dieser Stelle würden die Werte jetzt in den PID Controller übergeben werden. -das ist noch in Arbeit.
oder vielleicht muss zuerst der PID Regler und danach der Kalman Filter aktiv sein. Ich werde den Text hier aktualisieren wenn ich mehr weiß.

Naja auf jeden Fall hat man ab dem Punkt geglättete Daten.
Diese sind allerdings im Bogenmaß. Deswegen rechnen wir um in Grad:

Startparameter:
```c++
const float RAD2DEG = 180.0f / PI;
float filtered_azimuth = 0;
float filtered_nick = 0;
```
Umrechnung zu Grad in der loop:
```c++
filtered_azimuth = Kalman_azi * RAD2DEG;
filtered_nick = Kalman_nick * RAD2DEG;
```
Jetzt hat man die Werte welche man benötigt um die Cam am Fluggerät zu steuern. Müssen wir nur noch ein PPM Signal daraus machen.
Auch das Ausrichten der Kameraposition ist ab dem Punkt perfekt einzubinden... verwursteln wir das mal:

Zuerst das PPM Signal.
Kurz bevor ich das selbst schreiben wollte fand ich eine schöne Lib von einem "schinken" welche echt schmackhaft rüberkam.
Hier mal der Link zu seiner Github Seite: https://github.com/schinken/PPMEncoder

Nachdem die Lib installiert wurde definieren wir zuerst einige Startparameter:
```c++
#include "PPMEncoder.h"

// Output and generation of PPM Signal
int ppm_pos_azimuth = 1500;
int ppm_pos_nick = 1500;
#define OUTPUT_PIN_PPM 10
int ppm_upperEnd_azimuth = 2500;
int ppm_lowerEnd_azimuth = 500;
int ppm_upperEnd_nick = 2500;
int ppm_lowerEnd_nick = 500;
```

Hierbei stehen die Variablen "ppm_pos_azimuth" und "ppm_pos_nick" für die aktuellen Positionen der zwei Achsen.
Die oberen und unteren Endanschläge des Signals werden über die jeweiligen "...upperEnd..." und "...lowerEnd..." Variablen festgelegt.
Als Output Pin wird Nr. 10 mit "OUTPUT_PIN_PPM" eingestellt. (Bitte das so lassen ausser du weißt was du tust!)

In der setup Routine startet man die Lib mit:
```c++
ppmEncoder.begin(OUTPUT_PIN_PPM);
```
Die PPMEncoder Lib von Schinken generiert ein "8 Kanal in eins" Signal wobei die letzen zwei Kanäle von uns genutzt werden um die Achspositionen zu übermitteln.
Die ersten 6 Kanäle werden immer auf der Position 1500 was Mitte Servo entspricht gehalten und dürfen bei der Lehrer/Schülerverbindung nicht mit übergeben
bzw. von der Funke eingelesen werden.

Jetzt könnten wir ja die Werte einfach umrechnen und eingeben. Das geht aber nicht da der Kompass irgend einen Wert zwischen 0° und 360° anzeigt und unsere Servos von der Mitte
aus nur +/-90° fahren können. Also dachte ich mir das man einfach 100 Werte nacheinander einließt und sammelt um damit den Mittelpunkt derjeweiligen Achse zu bestimmen.

Also definiert man so einige Variable:

```c++
// Center View
int ViewCenterLocked = 0;
int ViewCenterCounter = 0;
float ViewCenter_azimuth = 0;
float ViewCenter_nick = 0;
float temp_ViewCenter_azimuth = 0;
float temp_ViewCenter_nick = 0;
float diff_Center_azimuth = 0;
float diff_Center_nick = 0;
```
Wenn das Gerät später zentrieren soll muss die Var "ViewCenterLocked" im Code auf "0" gesetzt und der Kopf mit der Brille für ca. eine Sekunde ruhig gehalten werden so dass die neue Mitte generiert werden kann. Der Wert steht beim initialisieren auch auf 0 damit sich die Software beim starten die nötigen Werte holt um ein valides Ausgabesignal erzeugen zu können.

Während des kallibrierens werden die Servoausgänge auf die Mittenposition gesetzt.

Sind die hundert Lesungen vollzogen wird "ViewCenterLocked" auf 1 gesetzt und ab dann wird von der neuen Mitte ausgehend der Versatz errechnet.
Über die map Funktion konvertiert man die Winkel in die Pulsweite. Mit den nächsten Abfragen stellt man sicher das die erzeugten Signallängen nicht ausserhalb der PPM Spezifikation laufen.

in der loop:
```c++
// if Button or Command - enable Center
if(ViewCenterLocked == 0)
{
ViewCenterCounter = ViewCenterCounter + 1;
temp_ViewCenter_azimuth = temp_ViewCenter_azimuth + filtered_azimuth;
temp_ViewCenter_nick = temp_ViewCenter_nick + filtered_nick;
ppmEncoder.setChannelPercent(6, 50);
ppmEncoder.setChannelPercent(7, 50);

if(ViewCenterCounter == 100)
{
  ViewCenter_azimuth = temp_ViewCenter_azimuth / 100;
  ViewCenter_nick = temp_ViewCenter_nick / 100;
  ViewCenterCounter = 0;
  ViewCenterLocked = 1;
  temp_ViewCenter_azimuth = 0;
  temp_ViewCenter_nick = 0;
}
}else
{
diff_Center_azimuth = filtered_azimuth - ViewCenter_azimuth;
diff_Center_nick = filtered_nick - ViewCenter_nick;
ppm_pos_azimuth = map(diff_Center_azimuth, -90, 90, ppm_lowerEnd_azimuth, ppm_upperEnd_azimuth);
ppm_pos_nick = map(diff_Center_nick, -90, 90, ppm_lowerEnd_nick, ppm_upperEnd_nick);
if(ppm_pos_azimuth > ppm_upperEnd_azimuth){ppm_pos_azimuth = ppm_upperEnd_azimuth;}
if(ppm_pos_azimuth < ppm_lowerEnd_azimuth){ppm_pos_azimuth = ppm_lowerEnd_azimuth;}
if(ppm_pos_nick > ppm_upperEnd_nick){ppm_pos_nick = ppm_upperEnd_nick;}
if(ppm_pos_nick < ppm_lowerEnd_nick){ppm_pos_nick = ppm_lowerEnd_nick;}
ppmEncoder.setChannel(6, ppm_pos_azimuth);
ppmEncoder.setChannel(7, ppm_pos_nick);

}
```

Da ich bis jetzt noch keinen Taster angeschlossen hab starte ich das Kallibrieren über die serielle Schnittstelle.

Diese aktiviert man in der Setuproutine:
```c++
Serial.begin(115200);
```

und startet dann die Kallibrierung mit dem senden des Buchstabens "s" über den seriellen Monitors der Arduino IDE.
```c++
  if (Serial.available() > 0) {
    char inByte = Serial.read();
    if(inByte == 's')
    {
      ViewCenterLocked = 0;
    }
  }

```


So das ist der Stand der Dinge. Die Anleitung ist hier und da noch ausbaufähig und manches wie eine PID Regelung fehlt noch komplett.
Ich hoffe man kann sich jetzt aber zumindest vorstellen was ich da zusammenbauen möchte.
Über Tipps und Ideen freue ich mich natürlich immer.
