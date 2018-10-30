## 1. Arduino IDE
#### 1-1 Go to Release Note page.  
https://www.arduino.cc/en/Main/OldSoftwareReleases#previous
#### 1-2 Download 1.6.12 version of Arduino IDE
#### 1-3 Unpack & Install Arduino IDE 1.6.12
```bash
$ tar xvf arduino-1.6.12-linux64.tar.xz
$ cd arduino-1.6.12
$ ./install.sh
```

## 2. Install `razor_imu_9dof`
Install by apt
```bash
$ sudo apt install ros-kinetic-razor-imu-9dof
````
Install by source
```bash
$ cd <catkin_ws>/src
$ git clone -b kinetic-devel https://github.com/RyodoTanaka/razor_imu_9dof.git
$ cd <catkin_ws>
$ catkin build
```

## 3. Install Arduino Library for razor_imu_9ddof
#### 3-1 clone the Arduino IDE Library
```bash
$ git clone https://github.com/sparkfun/9DOF_Razor_IMU.git
```
