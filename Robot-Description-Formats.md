## General Topics ##

 * URDF 
 * SDF (Gazebo Model builder?)
 * SRDF 
 * Collada?
 * STEP (STP)?
 * URDF and robot_model tools
 * RobotStatePublisher changes
 * Improve adherence to SPOT/DRY principles for ROS models (e.g. redundant information, hierarchical models, robot/item instances)? 
 * xacro vs bare URDF vs SDF
 * MoveIt PlanningScene from URDF/SDF
 * gazebo/SDF <-> rviz/MoveIt sync (e.g. http://wiki.ros.org/gazebo2rviz)

## Enhancement Proposals/Ideas
mostly handled by Jackie. If you see an idea that is appealing to you, consider volunteering to champion it. If you see something that you think is a bad idea, speak up.

* robot_state_publisher
  * Add support for subclassing: https://github.com/ros/robot_state_publisher/issues/25
  * Default constructor: https://github.com/ros/robot_state_publisher/pull/43
     * Requires discarding `const` qualifier on private member `model_` (URDF::Model)
  * Array of URDF (issue lives in robot_model but relates to robot_state_pub): https://github.com/ros/robot_model/issues/48
  * Rethink's implementation of mutability in the robot state pub:
     https://github.com/RethinkRobotics/mutable_robot_state_publisher

* robot_model
  * Replace dependency on TF with Eigen in collada_urdf and possibly elsewhere: https://github.com/ros/robot_model/issues/119
  * Mutable robot_description parameter in URDF: https://github.com/ros/robot_model/pull/124

* urdfdom
  * The URDF spec and the URDF C++/Python parser APIs appear to have diverged over time. We should discuss and address this.
  * Actuator inertia: https://github.com/ros/urdfdom/issues/78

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
 * Current candidate reference implementations:
    * https://github.com/ros/robot_state_publisher/pull/31
    * https://github.com/ros/robot_model/pull/124