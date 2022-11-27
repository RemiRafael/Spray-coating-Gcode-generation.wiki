# Spray head control Arduino routine
This code is pretty simple and interprets a digital input to command a servomotor between to discrete positions:

## Header section:
The servomotor is controlled with the servo.h library and one servo called SprayHead is defined.
```C
#include <Servo.h>
Servo SprayHead;
int SensePin=10;
int ServoPin=9;
int A_min=20;
int A_spray=65;
```
SensePin is the signal input pin
ServoPin is the servo control pin
A_min is the angle corresponding to the spray OFF state
A_spray is the angle corresponding to the spray ON state

## Setup section:
The setup attaches the servo to the corresponding pin, define the signal pin as input and commant the servo to the OFF state
```C
void setup() {
SprayHead.attach(ServoPin);
pinMode(SensePin,INPUT);
SprayHead.write(A_min);
}
```
## Loop section:
The loop section test the state of the signal pin and command the servomotor to the corresponding position. This part should be kept as simple as possible to maximize the response speed.
```C
void loop() {
if(digitalRead(SensePin)==LOW )
    SprayHead.write(A_min);
else
      SprayHead.write(A_spray);
}
```