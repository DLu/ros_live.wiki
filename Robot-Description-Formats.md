## General Topics ##

 * URDF 
 * SDF (Gazebo Model builder?)
 * SRDF 
 * Collada?
 * STEP (STP)?
 * RobotStatePublisher changes

## Questions to be Answered ##

URDF Questions
 * How are people going from CAD to URDF and SDF? Is everyone writing both by hand?

RobotStatePublisher REP Questions
 * How can a ROS node change the robot's URDF at runtime?
 * Is `robot_description` still a parameter? Or a latched topic, service, or Action server? Something else?
 * How will the URDF changes be synchronized between every node that requires an update?
 * Will synchronizing URDF changes between multiple machines be a special case?
 * How would Gazebo accept URDF changes / load new models?
 * How would Kinematic chains be updated?
