# Progress of the package: CoSapce In Gazebo-ROS  

## Goals
* Robots  
  * Two robots: DONE
  * Different body colors: DONE
    * Plugin(libchange_body_color.so): DONE
  * Sensors
    * Camera: DONE
    * Three distance sensors: DONE
    * Two color sensors: DONE
  * Indicator
    * LED
      * Brinking: DONE
        * Plugin(libchange_led_color.so): DONE
      * Brinking at finding a tile automatically: NOT YET
  * Controllable from ROS topic
      * /ROBOT_1/cmd_vel and /ROBOT_2/cmd_vel: DONE
* Game Fields
  * 180cm X 240cm
    * Walls: DONE
    * Floor:
      * A model with a texture: DONE
* Game Manager
  * At initializing a game:
    * Reading information from the texture of the floor: NOT YET
  * At detecting a tile:
    * Detecting of the detecting a tile of a robot: NOT YET
    * Flashing the LED of the robot at detecting a tile: NOT YET
  * Detecting the waiting of the robot after the detecting a tile: NOT YET
  * After detecting the waiting of the robot:
    * Detected tile disappearing and moving new location: NOT YET
    * Set indicators on a scoring board at detecting a tile: NOT YET
  * At depositing tiles:
    * Reset indicators on a scoring board at detecting a tile: NOT YET

## Details or descriptions of plugins  
### libchange_body_color.so  
### libchange_led_color.so  

Edit date: 24 Mar. 2019
