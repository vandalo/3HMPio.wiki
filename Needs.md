## Basic:
* Unity "In the cloud" project 2d
* Player controller **(Acceleration, Gravity, Speeds... publics in Script)**:
     * Moves left/right
     * Jumps
      
* Clone (Reproduces every player' inputs with delay)  
     * Disabled untill activated by collision his own "ActivationCollider"
     * Has a "Time Delay" attribute 
     * Value chosen random between 2 variables (publics) 

* Solid object to walk over
* Solid object that destroys player or clone in collision
* Respawn player in random Active clone collision when destroyed
