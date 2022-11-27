# Stirrer control Arduino routine
This code is used to read the value of an analog input controlled by a potentiometer and generate a series of pulses to control the speed of a stepper motor. As the exact value read by the Arduino can vary slightly due to random noise and changing the pulse frequency too frequently can impact the good function of the motor, the input value is averaged over 5 measurements and the motor speed is only changed if a significant difference is observed. This program is meant to be used with a pololu driver or equivalent so 4 other output are used to define the stepping mode. As the use of a stirring system is optional and used for "advanced" applications this part of the wiki will be less detailed than for the other programs.

## Header section:
The stepper is controlled with the AccelStepper.h library and one motor called stepper is defined.
```C
// Include the AccelStepper library:
#include <AccelStepper.h>
// Define stepper motor connections and motor interface type. Motor interface type must be set to 1 when using a driver:
#define dirPin 2
#define stepPin 3
#define Potentiometer A0
#define motorInterfaceType 1
int Value[]={0,0,0,0,0};
int Stepper_Speed=0;
int i=0, Buff=0;
// Create a new instance of the AccelStepper class:
AccelStepper stepper = AccelStepper(motorInterfaceType, stepPin, dirPin);
```
dirPin and stepPin define the pins used respectively to select the rotation direction of the stepper (wich doesn't matter for this project) and transmit the pulses that serve as trigger for each step. Potensionmeter defines the pin dedicated to the analog input and motorInterfaceType is just a parameter required by the AccelStepper library function. Value[] is a buffer to save 5 values of the input and make an average. Stepper_Speed is used to store the speed comand. i and Buff are just buffer variables.

## Setup section:
```C
void setup() {
  // Set the maximum speed in steps per second:
  stepper.setMaxSpeed(1300);
  pinMode(Potentiometer, INPUT);
  // Define as 1/8 steps
  pinMode(5, OUTPUT);
  pinMode(6, OUTPUT);
  pinMode(7, OUTPUT);
  digitalWrite(5, HIGH);
  digitalWrite(6, HIGH);
  digitalWrite(7, LOW);
  // Enable pin
  pinMode(4, OUTPUT);
  digitalWrite(4, LOW);
}
```
Potensiometer is set as an imput and the pins 4 to 7 are used to set the stepping mode. In this configuration stepping mode is set to 1/8 steps.

## Loop section:
```C
void loop() {
  Value[i]=analogRead(Potentiometer);
  i=(i+1)%5;
  Buff=(Value[0]+Value[1]+Value[2]+Value[3]+Value[4])/5;
  if (Buff>Stepper_Speed+5 || Buff<Stepper_Speed-5)
    Stepper_Speed = Buff;
  
  // Set the speed in steps per second:
  stepper.setSpeed(Stepper_Speed);
  // Step the motor with a constant speed as set by setSpeed():
  stepper.runSpeed();
}
```
The loop section begins by reading the analog input value, and store it in the Value table before incrementing the parameter i. Then the new floating average is calculated and compared to the last speed command. If the new value is significantly different (5 on a 255  scale) the speed value is updated. The program then refresh the stepper run speed.