# Controling the servo
## What?

ServoControler is a simple Python script that takes as arg ON or OFF:
- ON will turn the servo all the way to one side (left, 1/1000s PW) using pigpio lib to turn the boiler switch.
- OFF will turn the servo all the way to the other side (right, 1/2000s PW).

*TODO*: log file to track ON/OFF status

*EDIT 26/07/2019* : this script will be the `views.py` file in the Django app

## How? : Control a servo with RPi 

Make sure `pigpiod` deamon is running:
```
sudo killall pigpiod
sudo pigpiod
```
In Python:
```python
import pigpio
pi = pigpio.pi()
pi.set_servo_pulsewidth(18, 1500) # SG90 set to middle position
pi.set_servo_pulsewidth(18, 1000) # SG90 set to left position
pi.set_servo_pulsewidth(18, 2000) # SG90 set to right position
pi.stop()
```
*Note*: Pin 18 is mandatory to have stable hardware PWM