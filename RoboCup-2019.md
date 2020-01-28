In 2019 researchers of the major RoboCup Rescue Simulation League will a workshop at the RoboCup in Sydney, Australia. The preparations of this workshop are collected on the repository of the [the Joint-Rescue-Forces](https://github.com/IntelligentRoboticsLab/Joint-Rescue-Forces/wiki).

The material of the workshop was created during the working week in Cambridge, thanks to collaboration support of the RoboCup Federation. Installation instructions for the needed software can be found at [the wiki](https://github.com/IntelligentRoboticsLab/Joint-Rescue-Forces/wiki/Installation-Instructions-Junior-Simulation). The minutes of this working week can be found in [the CoSpace branch of the code](https://github.com/IntelligentRoboticsLab/Joint-Rescue-Forces/tree/CoSpace). Background material and links can be found [at a separate page](https://github.com/IntelligentRoboticsLab/Joint-Rescue-Forces/wiki/CoSpace-links). The [schedule of the week](https://docs.google.com/spreadsheets/d/1aOpJNED1pMikvscKqvdua_OCzDmiWC3mMVLrz8DWRGU/) is for the moment:

### Wednesday March 20 - Preparing the infrastructure ###
* [Junior Robots to the Rescue](https://staff.fnwi.uva.nl/a.visser/activities/robocup/RoboCup2019/RoboCupJuniorRescue2019.pdf) - presentation Arnoud Visser
* [Demo CoSpace](https://drive.google.com/file/d/1_4BCnYw6EXRo2fEEUSI6ttTDjNJUNSWC/view?usp=sharing) - presentation Josie Hughes
* Demo Scratch 3.0 ROS - presentation Masaru Shimizu

### Thursday  day March 21 - Building an interface ###
* [Approaches to build the bridge from Cospace robot to Virtual Rescue robot competition](http://ce.sharif.edu/~reyhanehpahlevan/Robocup/BUILDING%20A%20BRIDGE%20TO%20ROBOT%20COSPACE.pdf) - presentation Fatemeh Pahlevan Aghababa, Amirreza Kabiri
* [Overview of Cospace challenges](http://ce.sharif.edu/~reyhanehpahlevan/Robocup/cospace.mp4) - presentation Fatemeh Pahlevan Aghababa, Amirreza Kabiri


### Friday March 22 - Testing an interface ###
* [Discussion over the role of the simulation platform](https://drive.google.com/file/d/1eCJidT3j5I6ryn4hXtEB-n_zh-m5u7RI/view?usp=sharing)- presentation & Discussion Josie, Arnoud, Masaru
* [Demo of Webots example world & challenge](https://drive.google.com/open?id=1FsSaW12AYyXYomAteyw7UmDTRHMMXp_M)
* [Demo of Gazebo-ROS version example world & challenge](./Progress_CoSpaceInGazeboROS.md):[mp4](img/CoSpaceInGazeboROS_V0p5.mp4)

### Saturday March 23 - Building the workshop ###
* [Provisional Road Map from Junior to Major](https://drive.google.com/file/d/1S8o82a_rHEf2XqzfdoNGCywQB7Tap6Gs/view?usp=sharing)
* [Webots introduction & resources](https://jaehughes.github.io/SimPlus/) - Webots introduction started
* Progress of Gazebo-ROS version example world & challenge:[png](img/CoSpaceInGazeboROS_V0p7.png) [mp4](img/PlaceObjectsInRandom.mp4)

### Sunday March 24 - Creating the tutorials ###
* [Demo Webots competition field & game control](https://drive.google.com/file/d/1Jfmz6uVUh-14VHX-AXh4gbR7ycP4Gq1C/view?usp=sharing) (unfortunately the video is missing the score board!)
* [Matlab Live Script](https://staff.fnwi.uva.nl/a.visser/research/roboresc/2019/matlab_tcpip_webots.mlx) to control remotely a Kephera robot started in Webots, as described in [the Webots tutorial](https://www.cyberbotics.com/doc/guide/interfacing-webots-to-third-party-software-with-tcp-ip).


### Monday March 25 - Wrapping up ###

### Tuesday March 26 - Planning ###
* [Pathway for Rescue Simulation 2019-2021](https://drive.google.com/file/d/1SR7Gj9rKrMKwVC2ZqcpM0L7VHc790f5i/view?usp=sharing)

## After the workshop ##

### Tuesday April 9 - Controlling an ePuck2 ###
* The wifi version of the epuck2-monitor is no longer available at [www.e-puck.org](http://www.e-puck.org/index.php?option=com_content&view=article&id=55&Itemid=42), so I made a new version, based on Qt5.7.
* You could download [epuck2-wifi-monitor.zip](https://staff.fnwi.uva.nl/a.visser/research/roboresc/2019/epuck2-wifi-monitor.zip).
* Unpack it in a folder on your Windows10 machine (64bits).
* Start the monitor with the script `run-epuck2-wifi-monitor.bat`.
* This monitor should work together with the [e-puck2_server sample](https://www.cyberbotics.com/doc/guide/epuck#samples) running on Webots (or on a real epuck2). To be tested.

### Tursday April 11 - Controlling an ePuck2 ###
* Tested the monitor. Could control the robot and read out the sensor values, except the camera images!

### Tursday April 11 - Add Scoring Board in CoSpace Gazebo-ROS version ###
* Added the scoring boards and item indicators.[Item indicators looked from the ROBOT2 camera](img/ROBOT2_Camera_Image.png) , [Displayed Scores](img/ScoreBoard.jpg)


### June & July 2019 - Development of V-REP ###
* V-REP was considered as another platform that could pass the requirements. The pros and cons were investigated and finally, it was qualified to be the third platform developed by the team.
* e-puck and pioneer3at robot models were implemented and modified due to the needs defined before. 
* [Robot's camera and sensors were modified to be readable](http://yon.ir/Ng6n9). 
* [First competition Fields were implemented in V-REP in which victims are modeled as the blue and red balls and the ball deposit area had the shape of a gazebo, and moveable and unmoveable boxes were modeled as obstacles](http://yon.ir/NPk0f).
* The platform architecture could be found on [here](http://yon.ir/mk9uD) which shows the structure of Python-based API and ROS-application.
* [A simple code was generated to control the robots in V-REP by using Python-API](https://github.com/reyhanehpahlevan/V-REP_simplus/tree/master/python_samples/simple). 
* [Demo of V-REP example word and challenge](http://yon.ir/XvHJB).
* A more complex sample code which shows how the teams can create the world map could be found in [here](https://github.com/reyhanehpahlevan/V-REP_simplus/tree/master/python_samples/complex).
* V-REP-simplus GitHub could be found in [here](https://github.com/reyhanehpahlevan/V-REP_simplus)

### December 2019 - The release of the alpha version of V-REP platform ###
The [SimPlus_VRep](https://robocup-simplus.github.io/simplus_vrep/) repository is dedicated to the new Rescue simulation environment for Robocupers from Juniors to Majors and is aimed to be a bridge from Robocup Junior Rescue to Robocup Major Rescue competitions so that a kid could start with it (e.g. by using Scratch to move a simulated robot) and gradually be introduced with more complex problems and languages (e.g. implementing object detection and SLAM in ROS).

In order to have a better understanding of how the installation and running are performed, we have provided a demo. Please have a look at the following video: [https://youtu.be/zule-A18Qzo](https://youtu.be/zule-A18Qzo)

It shows the installation process and runs a sample of robot controlling code in order to show the robot interaction with the environment.

## Conclusion ##

Our approach is summarized with a poster:

![Workshop Poster](https://staff.fnwi.uva.nl/a.visser/research/roboresc/2019/PosterCambridgeWorkshopRescueToCoSpace.png?w=540)

Workshop photo:  

![Workshop Photo](img/WorkshopPhoto.jpg)  
