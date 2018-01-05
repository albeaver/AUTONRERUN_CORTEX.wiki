# Necessary Configuration

## Power variables

To implement correctly, create a variable for your motor power. For example, `int motorpower;` and set your intended value to `motorpower`. Then set your motor to that variable and post it to the library.

```C
int motorpower;

motorpower = 127;

motor[port1] = motorpower;

AR_GenerateMotorPower(port1,motorpower);
```

# Functions

## AR_BEGINSegment();

### Description

AR_BEGINSegment goes at the top of your `while` loop for driver control. It does all of the things necessary at the beginning of the loop.

### Usage
```C
while(true){
AR_BEGINSegment();
```
## AR_GenerateMotorPower(motor, power);

### Description

AR_GenerateMotorPower adds the motor power to the queue. You have one of these for each motor

### Usage

```C
motor[leftBack]=leftpower; //leftpower has been previously set
AR_GenerateMotorPower(leftBack,leftpower); //leftBack is defined as a motor in the Motor and Sensor Setup
```