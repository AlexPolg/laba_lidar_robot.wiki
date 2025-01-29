<launch>
		
	<param name="robot_description" command="cat $(find lab_mob_rob)/urdf/lab.urdf" />
	
	<node name="joint_state_publisher" pkg="joint_state_publisher" type="joint_state_publisher" />
	
	<node name="robot_state_publisher" pkg="robot_state_publisher" type="robot_state_publisher" />
	
	<node name="serial_node" pkg="rosserial_python" type="serial_node.py" output="screen">
		<param name="port" value="/dev/ttyACM0"/>
		<param name="baud" value="57600"/>
	</node>
	
	<node name="laba" pkg="lab_mob_rob" type="lab_mob_rob_node">
		<param name="publish_tf" value="true" />
    		<param name="publish_rate" value="10.0" />
    		<param name="linear_scale_positive" value="1.025" />
    		<param name="linear_scale_negative" value="1.025" />
    		<param name="angular_scale_positive" value="1.078" />
    		<param name="angular_scale_negative" value="1.078" />
		<param name="angular_scale_accel" value="0.0" />
	</node>	

<node pkg="tf" type="static_transform_publisher" name="base_link1" args="0 0 0 0 0 0  map odom 100" />

<include file="/home/ubuntu/catkin_ws/src/rplidar_ros/launch/rplidar.launch" /> 

</launch>