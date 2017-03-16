# Home
The project is to create a human motion detector using PIR motion sensor(passive infrared motion sensor). 

## Why Make the Detector
Nowadays, the idea of saving energy is becoming deeper and deeper in human's mind. So how to make the machine to turn off when it is idle? The use of several sensor can deal with this problem. For example, how to make the refrigerator to stop working temporarily? We use temperature sensor. How to turn on the light when the day becomes darker? We use light sensor. So, how to save energy for the space (such as library, hospital, classroom, corridor). where there are no one in those space, we can use the PIR motion sensor to detect the human and turn on or off the light based on the situation. 

## What Element Need to Use
The project needs several elements to cooperate. 
    1. Arduino
    2. PIR motion sensor
    3. LED 
    4. Buzzer
    5. Dupont Cable
    6. Bread Board

## How The Elements Work Together
The main parts of the project are Aruidno UNO and PIR motion sensor. "Arduino is an open source, computer hardware and software company, project, and user community that designs and manufactures microcontroller kits for building digital devices and interactive objects that can sense and control objects in the physical world"[1]. The Arduino can control all of these elements and generate the signal. 

![Arduino](https://cdn.sparkfun.com//assets/parts/6/3/4/3/11021-01c.jpg)

As for the PIR motion sensor (passive infrared motion sensor), it was used to detect the infrared radiant. There is a Len on the top of the sensor in order to both protect the sensor and extent the scope of the detecting area. Basically, the PIR motion sensor measures infrared light from objects in its field of view.

So, it can detect motion based on changes in infrared light in the environment. It is ideal to detect if a human has moved in or out of the sensor range.

![PIR](https://cdn-learn.adafruit.com/guides/images/000/000/030/medium800/pirsensor.jpg?1448300914)

The other components include the LED (to show the detection status of PIR), the buzzer(depends on where the PIR motion sensor used, it can raise the alarm or play the music for "welcome"), and the other dupont cable and bread board.

![Buzzer](http://shallowsky.com/arduino/class/buzzer.jpg)     
![LED](https://encrypted-tbn0.gstatic.com/images?q=tbn:ANd9GcSXIzNm8Qap6vzdtvmzIc9K0J7VdCRZBGhKO_zxdeeFwJlAgBx8)


## The Introduction of PIR Motion Sensor & How PIR Motion Sensor Works
PIR Motion Sensor (Passive Infrared Sensor): A passive infrared sensor (PIR sensor) is an electronic sensor that measures infrared (IR) light radiating from objects in its field of view.

All objects with a temperature above absolute zero emit heat energy in the form of radiation.

The term passive in this instance refers to the fact that PIR devices do not generate or radiate any energy for detection purposes. They work entirely by detecting the energy given off by other objects. PIR sensors don't detect or measure
 "heat"; instead they detect the infrared radiation emitted or 
reflected from an object. 

PIR Motion Sensor (Passive Infrared Sensor): A passive infrared sensor (PIR sensor) is an electronic sensor that measures infrared (IR) light radiating from objects in its field of view.

All objects with a temperature above absolute zero emit heat energy in the form of radiation.

The term passive in this instance refers to the fact that PIR devices do not generate or radiate any energy for detection purposes. They work entirely by detecting the energy given off by other objects. PIR sensors don't detect or measure
 "heat"; instead they detect the infrared radiation emitted or reflected from an object. 

![](https://cdn-learn.adafruit.com/assets/assets/000/035/647/original/proximity_pir-diagram.png?1473477850) [2]

## The Practical Application 
The system can be used in several ways. For examples, the system can be used as alarm in garden or personal house to detect any thieves or intruder. Also, the system can be used on auto-door or the facade of a shop so that it can automatically response to the costumers. In general, this system has a widespread use in our daily life.

![](http://www.energysavingsensors.com/pic/passive-infrared-detector.jpg) [3]

## The Challenge of The Design
The problem I need to consider and pay attention to is that the PIR motion sensor is kind of unstable and it can be affected easily by the surrounding environment. The air agitation or any objects that have the similar infrared radiant with human's infrared radiant will cause the sensor misinformed. Let's why the PIR motion sensor are always put 2 meter above the ground, or on the ceiling of building.

## The Video
[PIR motion sensor Video](https://youtu.be/Aq61rMXI5Ao)

## Work Cited
[1]https://en.wikipedia.org/wiki/Arduino

[2]https://cdn-learn.adafruit.com/assets/assets/000/035/647/original/proximity_pir-diagram.png?1473477850

[3]http://www.energysavingsensors.com/pic/passive-infrared-detector.jpg