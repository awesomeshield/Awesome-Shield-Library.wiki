# Goals #
Component and function names are being updated to be more consistent, and more semantic.

# Hardware #
This version is compatible with Hardware V0.4, however two components are being deprecated in anticipation of hardware V0.5. The green LED and red LED will no longer by supported in this version of the library. Pin mapping is being maintained for hardware V0.4.

# Component Names #

LED
toggleSwitch
button
buzzer
lightSensor
temperatureSensor

# Functions #

Name | Purpose | Returns | Inputs
-----|---------|---------|-------
turnOn | turn a component on | - | buzzer.turnOn(int frequency); LED.turnOn(int R, int G, int B)
turnOff | turn a component off | - | -
isOn | check if a component is on | bool, `true` when on | -
isOff | check if a component is off | bool, `true` when off | -
flash | flash the LED | - | LED.flash(int duration, int R, int G, int B)
beep | beep the buzzer | - | buzzer.beep(int duration, int frequency)
reading | take a reading from a sensor | temperatureSensor.reading returns temperature in degrees celsius as a float; lightSensor.reading returns light level in lux as a double

# Which Functions Work With Which Components #

Component (Name in Code) | turnOn & turnOff | isOn & isOff | flash | beep | reading
-----|---------|---------|-------|-------|-------
LED | yes | yes | yes | no | no
toggleSwitch | no | yes | no | no | no
button | no | yes | no | no | no
buzzer | yes | yes | no | yes | no
lightSensor | no | no | no | no | yes
temperatureSensor | no | no | no | no | yes
