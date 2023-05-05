# How to launch:
roslaunch antropomorphic_arm_gazebo main.launch

roslaunch antropomorphic_project start_elipsoidal_motion.launch

rviz -d /home/tgrip/TheConstruct/ros1_ws/src/solutions_arm_kinematics_basics/antropomorphic_project/rviz/antropomorfic.rviz 

# How to run the Tic Tac Toe Draw test
roslaunch antropomorphic_arm_gazebo main.launch
rviz -d /home/tgrip/TheConstruct/ros1_ws/src/solutions_arm_kinematics_basics/antropomorphic_project/rviz/antropomorfic.rviz 


roslaunch sumi_e_draw_pkg start_tic_tac_drawer_test.launch

rosrun sumi_e_draw_pkg tic_tac_toe_draw.py