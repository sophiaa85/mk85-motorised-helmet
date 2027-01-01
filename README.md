# mk85-motorised-helmet
Voice activated, motorised iron man mk85 helmet 

## 1. Project objectives
- voice recognition
- audio
- led optics
- faceplate mechanism

## 2. Sizing & manufacturing
- head measurements: ear to ear=160mm, nose to back of head: 185mm

  <img width="598" height="567" alt="Screenshot 2026-12-28 at 18 08 56" src="https://github.com/user-attachments/assets/b77d363a-4b73-42b5-abe6-b5aa45dcfb42" />

scaled to 105% to ensure that it fit my head with the foam padding

## 3. Arduino
- decided to use arduino chip as its microcontroller, uses almost no battery power, doesnt need shutting down, no lag
- used arduino nano as very small and only 7 grams, has 14 pins which gives me enough for the pins for LEDs, motors, pushbutton, voice and audio commands, etc
- simulation:
- added 2x servo, these are the motors in the temples that lift the faceplate over the forehead
- added 2x LED, these are the lights in the eyes
- added 2x resistor, arduino pins outputs 5V which would burn out a 3V LED so 220 ohm resistor limits the current to around 10mA (V=IR) 5-3=2V, standard LEDs have 20mA, I=2/220 = 9.1mA (roughly 10mA)
- added 1x pushbutton, this is a hidden manual switch that will be in the chin piece as a backup

- on physical breadboard: 
- adding voice control (Elechouse Voice Recognition V3 & Mic)
- sound effects and speaker (DFPlayer Mini MP3 & 32GB MicroSD & 3W speaker & 1kohm resistor)
- power supplies (4x AA Battery pack (6V) which connects to the MG90S Servos), (9V Battery & Clip, connects to arduino nano pins which powers the brain, lights, voice chip, MP3 player independently)

## 4. Arduino IDE
- resources:
- learning arduno C++ basics:
- https://docs.arduino.cc/built-in-examples/
- https://www.youtube.com/playlist?list=PLGs0VKk2DiYw-L-RibttcvK-WBZm8WLEP
- learning easing kinematics:
- https://easings.net/#easeInOutSine
- https://dronebotworkshop.com/servo-motors-with-arduino/
- understanding DFPlayer mini & voice recognition:
- https://wiki.dfrobot.com/dfr0299
- https://github.com/elechouse/VoiceRecognitionV3
