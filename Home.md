# Welcome to the TotoRobot wiki!

## Basics

* We will use this robot arm: https://www.thingiverse.com/thing:1454048 It is a 1:5 scaled down version of the [ABB IRB460](http://new.abb.com/products/robotics/industrial-robots/irb-460) industrial palletizer robot
* Project descripion [page](Project-description)


## Document storage
* Upload documents into [Google drive](https://drive.google.com/drive/folders/0B9YrcTT64v7lTDhNdUxpeVN4Sms?usp=sharing)
* Save the links here. Organize materials into categories and always write some sentences about the link.

## Robotics

### General overview
* http://www.societyofrobots.com/robot_arm_tutorial.shtml Short tutorial about robot arms

### Kinematics
* [Denavit-Hartenberg parameters](https://en.wikipedia.org/wiki/Denavit%E2%80%93Hartenberg_parameters) How to transform different coordinate systems in robot kinematics
* [Reverse kinematics for EEZYbotArm MK2](https://github.com/lamjonah/ThisArm_Firmware/blob/master/ReadMe.md)
* [2 DOF robot arm forward and reverse kinematics, pdf](http://www.hessmer.org/uploads/RobotArm/Inverse%2520Kinematics%2520for%2520Robot%2520Arm.pdf)

* Calculate a Robot's Forward Kinematics:
* How to Calculate a Robot's Forward Kinematics in 5 Easy Steps
(http://blog.robotiq.com/how-to-calculate-a-robots-forward-kinematics-in-5-easy-steps)
* Simplest calculation for Autonomous Robotic Arm (https://www.youtube.com/watch?v=dFvAl-D9-c4)
* David Millard: The Mathematics of Robots' Art (https://www.youtube.com/watch?v=btCjZyQmZd4)
* Computer Vision Controlled Robot Arm (https://www.youtube.com/watch?v=GL4GasN--xw)

### G-code
* [G-code sender](https://chrome.google.com/webstore/detail/gcode-sender/ngncibnakmabjlfpadjagnbdjbhoelom) Google Chrome app to send send G-code to CNCs.
* [G-code sender](https://github.com/MarginallyClever/GcodeSender) G-code sender web app via serial interface.
* [RepRap wiki](http://reprap.org/wiki/G-code) Explains how G-code works. Although it is for a 3D printer it will work for us too.

## Apps
* http://www.instructables.com/id/App-Controlled-Robotic-Arm-Blynk/ (some fancy and rich package with code, and app)
* http://www.blynk.cc/ (this is the app - maybe its free yet)
* https://www.youtube.com/watch?v=tiKDHbBrFrU (this is a video how to create Android apps - MIT Appinventor 2)

## Hardware

### Assembly
* http://www.eezyrobots.it/eba_mk2.html (assemblage of the robot arm - if its going to be needed later)
* http://www.instructables.com/id/EEZYbotARM/ (some useful stuff - discussing, pics, infos..)
* http://www.instructables.com/id/EEZYbotARM-Mk2-3D-Printed-Robot/#step6 (some more Xtra - for Maestro Servo Controller)
* https://www.pololu.com/product/1352 (this is the device for the previous)

### Servo motor
* Servos for turning the arms and operating the clamp: [995 servo](http://www.towerpro.com.tw/product/mg995/) or [946R servo](http://www.towerpro.com.tw/product/mg946r/)
* Servo for rotating the body along vertical axis: [SG90 servo](http://www.towerpro.com.tw/product/sg90-analog/)
* [How do servos work](https://www.youtube.com/watch?v=J8atdmEqZsc) You tube video explaining the basics of the servos we are going to use
* https://chemplex.hu/specialis-hajtas/szervomotor Short overview of servos 
* https://chemplex.hu/storage/app/media/dokumentum/ASDA-A2_katal%C3%B3gus_(angol).pdf
 Datasheets showing important parameters. (5 min)
* https://www.cncpart.hu/leptetomotor-vagy-szervo A léptető- és szervomotorok közti legfontosabb különbségek táblázatos formában.
Idő: 3 perc
* http://www.q-tech.hu/pdf/PR/Villamos%20hajtasok%20es%20mozgasvezerlok-1.pdf
* http://www.q-tech.hu/pdf/PR/Villamos%20hajtasok%20es%20mozgasvezerlok-8.pdf 6 oldalas részletes, szakmai összefoglaló a szervómotorokról és fajtáikról. Idő: 10-20 perc 
* http://www.mogi.bme.hu/TAMOP/digitalis_szervo_hajtasok/book.html
* http://www.uni-miskolc.hu/~elkrad/Vill-hajtasok.pdf
* http://users.atw.hu/mozso/villanymotorok.pdf
* http://www.tankonyvtar.hu/hu/tartalom/tamop412A/2010-0017_49_elektrotechnika_II/ch07.html Egyetemi jegyzetek a villany- és szervomotorokról. A fizikai műkődési elvűk, paramétereik és fajtáik, felhasználási területük is részletezve van. Részletes, ha valaki mélyebben meg akarja érteni. Idő: sok
* https://www.hobbielektronika.hu/cikkek/will-i_v20_robotika_es_avr_kezdoknek.html?pg=7
* http://harsanyireka.blog.hu/2014/06/21/12_153
* http://www.ivanov.eu/?q=node/1399
Hobbi léptető és szervo motorok Youtube videóval, Arduino példakóddal. Idő: 5-10 perc

### PWM sample code for STM32F4
* [STM32F4 Discovery](https://stm32f4-discovery.net/2014/10/library-42-control-rc-servo-stm32f4/) Control RC servo with STM32F4
* [Github code](https://github.com/wendlers/stm32-pwm-servo-sample) stm32-pwm-servo-sample

## Feedback loop
* [Feedback with servos](https://learn.adafruit.com/analog-feedback-servos/about-servos-and-feedback) Servos and feedback examples based on arduino code
