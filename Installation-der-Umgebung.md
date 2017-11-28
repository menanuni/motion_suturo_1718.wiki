Um das Suturo 1718 Motion package zu nutzen, müssen folgende Dinge installiert werden.

Voraussetzung:
- laufendes Ubuntu 14.04 (Trusty Tahr)


***
ROS Indigo installieren:
> sudo sh -c 'echo "deb http://packages.ros.org/ros/ubuntu $(lsb_release -sc) main" > /etc/apt/sources.list.d/ros-latest.list'

> sudo apt-key adv --keyserver hkp://ha.pool.sks-keyservers.net:80 --recv-key 421C365BD9FF1F717815A3895523BAEEB01FA116

> sudo apt-get update

> sudo apt-get install ros-indigo-desktop-full

> sudo rosdep init

> rosdep update

> echo "source /opt/ros/indigo/setup.bash" >> ~/.bashrc

> source ~/.bashrc

PR2 Simulator installieren
> sudo apt-get install ros-indigo-pr2-simulator 

***

Catkin Tools installieren

>  sudo sh -c 'echo "deb http://packages.ros.org/ros/ubuntu `lsb_release -sc` main" > /etc/apt/sources.list.d/ros-latest.list'

> wget http://packages.ros.org/ros.key -O - | sudo apt-key add -

> sudo apt-get update

> sudo apt-get install python-catkin-tools

***
MoveIt installieren:

> sudo apt-get install ros-indigo-moveit

> source /opt/ros/indigo/setup.bash

***

Workspace einrichten

> mkdir catkin_ws

> cd catkin_ws

> mkdir src

> catkin init

> catkin build