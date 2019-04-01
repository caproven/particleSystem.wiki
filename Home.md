Roadmap of features to implement and ways to expand functionality of the program.

# TODO
* add Particle decay (lifespan) - create separate index queue / handler managing decay per particle
* change ParticleSystem flag functions to macros to eliminate function-call overhead
* switch ParticleSystem to use linked list, not array (compare performance)
* for momentum, calculate once per tick by mouse pos (DONT check once per particle)

# Implemenation Roadmap
* Proper physics handling
* Command line args
    * gravitational force
    * drag / air resistance
    * window dimensions
* Debug output/logging
* Attempt 3D if I can figure out camera