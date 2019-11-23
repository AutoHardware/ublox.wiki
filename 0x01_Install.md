## Install into system, /opt/ros
> http://wiki.ros.org/catkin/commands/catkin_make

```bash
sudo su
source /opt/ros/kinetic/setup.bash
sudo catkin_make --pkg ublox_gps -DCMAKE_INSTALL_PREFIX=/opt/ros/<your-distro> install
```