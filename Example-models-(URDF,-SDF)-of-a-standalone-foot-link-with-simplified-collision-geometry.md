In the below examples, the simplified shape between the foot mesh and the ground is a 4 point "polyline" with an exagerated height for making it more visible.

## Collision shape based on multiple collision elements
```
<sdf version='1.6'>
  <model name='Foot'>
    <link name='l_foot'>
      <pose frame=''>0 0 0 0 -0 0</pose>
      <inertial>
        <pose frame=''>0.033667 -0.005374 -0.001164 -1.5708 -0 -1.5708</pose>
        <mass>0.382968</mass>
        <inertia>
          <ixx>0.00121242</ixx>
          <ixy>-3.69533e-07</ixy>
          <ixz>5.79273e-05</ixz>
          <iyy>0.00141712</iyy>
          <iyz>-7.64972e-06</iyz>
          <izz>0.000273846</izz>
        </inertia>
      </inertial>
      <collision name='l_foot_collision'>
        <pose frame=''>0.047209 0.0701 -0.647438 -1.5708 -0 -1.5708</pose>
        <geometry>
          <mesh>
            <scale>0.001 0.001 0.001</scale>
            <uri>model://iCub/meshes/simmechanics/sim_sea_2-5_l_sole_prt-binary.stl</uri>
          </mesh>
        </geometry>
      </collision>
      <collision name='l_foot_collision1'>
        <pose frame=''>0.0 0.0 0.0 0.0 0.0 0.0</pose>
        <geometry>
          <polyline>
            <point>-0.05 -0.05</point>
            <point>-0.05 0.04</point>
            <point>0.12 0.04</point>
            <point>0.12 -0.05</point>
            <height>0.04</height>
          </polyline>
        </geometry>
      </collision>
      <visual name='l_foot_visual'>
        <pose frame=''>0.047209 0.0701 -0.647438 -1.5708 -0 -1.5708</pose>
        <geometry>
          <mesh>
            <scale>0.001 0.001 0.001</scale>
            <uri>model://iCub/meshes/simmechanics/sim_sea_2-5_l_sole_prt-binary.stl</uri>
          </mesh>
        </geometry>
      </visual>
    </link>
  </model>
</sdf>
```

## Collision shape using an additional "sole" link
```
<sdf version='1.6'>
  <model name='Foot'>
    <link name='l_foot'>
      <pose frame=''>0 0 0 0 -0 0</pose>
      <inertial>
        <pose frame=''>0.033667 -0.005374 -0.001164 -1.5708 -0 -1.5708</pose>
        <mass>0.381968</mass>
        <inertia>
          <ixx>0.00121242</ixx>
          <ixy>-3.69533e-07</ixy>
          <ixz>5.79273e-05</ixz>
          <iyy>0.00141712</iyy>
          <iyz>-7.64972e-06</iyz>
          <izz>0.000273846</izz>
        </inertia>
      </inertial>
      <collision name='l_foot_collision'>
        <pose frame=''>0.047209 0.0701 -0.647438 -1.5708 -0 -1.5708</pose>
        <geometry>
          <mesh>
            <scale>0.001 0.001 0.001</scale>
            <uri>model://iCub/meshes/simmechanics/sim_sea_2-5_l_sole_prt-binary.stl</uri>
          </mesh>
        </geometry>
      </collision>
      <visual name='l_foot_visual'>
        <pose frame=''>0.047209 0.0701 -0.647438 -1.5708 -0 -1.5708</pose>
        <geometry>
          <mesh>
            <scale>0.001 0.001 0.001</scale>
            <uri>model://iCub/meshes/simmechanics/sim_sea_2-5_l_sole_prt-binary.stl</uri>
          </mesh>
        </geometry>
      </visual>
    </link>
    <link name='l_sole'>
      <pose frame=''>0 0 0 0 0 0</pose>
      <inertial>
        <pose frame=''>0.0336668 -0.0053736 -0.001164 -1.5707963267948961 0 -1.5707963267948961</pose>
        <mass>0.001</mass>
        <inertia>
          <ixx>0.00121242</ixx>
          <ixy>-3.69533e-07</ixy>
          <ixz>5.79273e-05</ixz>
          <iyy>0.00141712</iyy>
          <iyz>-7.64972e-06</iyz>
          <izz>0.000273846</izz>
        </inertia>
      </inertial>
      <collision name='l_sole_collision'>
        <pose frame=''>0 0 0 0 0 0</pose>
        <geometry>
          <polyline>
            <point>-0.05 -0.05</point>
            <point>-0.05 0.04</point>
            <point>0.12 0.04</point>
            <point>0.12 -0.05</point>
            <height>0.04</height>
          </polyline>
        </geometry>
      </collision>
    </link>
    <joint name='l_foot_sole' type='fixed'>
      <child>l_sole</child>
      <parent>l_foot</parent>
      <pose frame=''>0 0 0 0 0 0</pose>
    </joint>
  </model>
</sdf>
```

This can be generated from the following URDF model:
```
<robot name="Foot">
  <link name="l_foot">
    <inertial>
      <origin xyz="0.0336668 -0.0053736 -0.001164" rpy="-1.5707963267948961 0 -1.5707963267948961"/>
      <mass value="0.381968"/>
      <inertia ixx="0.00121242" ixy="-3.69533e-07" ixz="5.79273e-05" iyy="0.00141712" iyz="-7.64972e-06" izz="0.000273846"/>
    </inertial>
    <visual>
      <origin xyz="0.0472089996186 0.0701000001908 -0.647438000286" rpy="-1.5707963267948961 0 -1.5707963267948961"/>
      <geometry>
        <mesh filename="package://iCub/meshes/simmechanics/sim_sea_2-5_l_sole_prt-binary.stl" scale="0.001 0.001 0.001"/>
      </geometry>
      <material name="white">
        <color rgba="1 1 1 1"/>
      </material>
    </visual>
    <collision>
      <origin xyz="0.0472089996186 0.0701000001908 -0.647438000286" rpy="-1.5707963267948961 0 -1.5707963267948961"/>
      <geometry>
        <mesh filename="package://iCub/meshes/simmechanics/sim_sea_2-5_l_sole_prt-binary.stl" scale="0.001 0.001 0.001"/>
      </geometry>
    </collision>
  </link>
  <gazebo>
    <link name="l_sole">
      <pose frame=''>0.0336668 -0.0053736 -0.001164 -1.5707963267948961 0 -1.5707963267948961</pose>
      <inertial>
        <pose frame=''>0 0 0 0 0 0</pose>
        <mass>0.001</mass>
        <inertia>
          <ixx>0.00121242</ixx>
          <ixy>-3.69533e-07</ixy>
          <ixz>5.79273e-05</ixz>
          <iyy>0.00141712</iyy>
          <iyz>-7.64972e-06</iyz>
          <izz>0.000273846</izz>
        </inertia>
      </inertial>
      <collision name='l_sole_collision'>
        <pose frame=''>0 0 0 0 0 0</pose>
        <geometry>
          <polyline>
            <point>-0.05 -0.05</point>
            <point>-0.05 0.04</point>
            <point>0.12 0.04</point>
            <point>0.12 -0.05</point>
            <height>0.04</height>
          </polyline>
        </geometry>
      </collision>
    </link>
    <joint name='l_foot_sole' type='fixed'>
      <child>l_sole</child>
      <parent>l_foot</parent>
      <pose frame=''>0 0 0 0 0 0</pose>
    </joint>
  </gazebo>
</robot>
```