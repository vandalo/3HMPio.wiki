** Prototype Needs**
* Fixed Platform (m50)
* Conveyor belt (m50)
* Chicken 45x70
* Chafapollos 100x100
* Button  











## Basic:
* Unity "In the cloud" project 2d
* Player controller **(Acceleration, Gravity, Speeds... publics in Script)**:
     * Moves left/right
     * Jump (Jump button)
     * Cluck (Call active clones)
      
* Clone (Follows the player when Action Button is down)  
     * Disabled untill activated by collision his own "ActivationCollider"
     * Has a "Time Delay" attribute 
     * Time Delay Value chosen random between 2 variables (publics) 


* Solid object to walk over (Platform)
* Solid object that destroys player or clone in collision (Lava)
* Respawn player in random Active clone collision when destroyed
