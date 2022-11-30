# NAO Visual Servoing Lab

NAO is a humanoid robot. We will use it as a basis for the visual servoing lab. We will first use a virtual robot and 
if everything goes fine on simulation we will test our code on the real NAO robots.
The overall objective is to score a goal. The main elements are the NAO robot, a yellow ball and a small black and red goal cage. 
This lab is intended to be done in Linux (tested in Ubuntu 18.04 and Ubuntu 20.04)

## external software
To use both virtual and real NAO we need  external tools :
- VREP (Coppeliam) Simulator
- NaoQi : the NAO control API
- VREP plugin to link VREP and NaoQi

These tools can be installed separately (to do how to install them ...) or everything can be found packed in this archive :

https://www.ensta-bretagne.fr/zerr/filerepo/vsik/vs-ik-full-td-20221122-UE52-VS-IK-V-REP-V3_6_2-18_04.tgz

### install all tools from the packed archive
We consider we are working in a folder called **ue52_nao_lab**, you can change it if you want to work in another folder.
```
cd
mkdir ue52_nao_lab
cd ue52_nao_lab
wget https://www.ensta-bretagne.fr/zerr/filerepo/vsik/vs-ik-full-td-20221122-UE52-VS-IK-V-REP-V3_6_2-18_04.tgz
tar xf vs-ik-full-td-20221122-UE52-VS-IK-V-REP-V3_6_2-18_04.tgz
# save some disk space :
rm vs-ik-full-td-20221122-UE52-VS-IK-V-REP-V3_6_2-18_04.tgz  
```  
We can now start the V-REP simulation :
```
cd UE52-VS-IK
pwd 
```
The *pwd* command shows the path to the UE52-VS-IK folder (for example /home/someuser/ue52_nao_lab/UE52-VS-IK).
We have to move to the V-REP folder and change **MyVrepNaoPath** with the result of *pwd* in **vrep.sh**
```
cd external-software/V-REP_PRO_EDU_V3_6_2_Ubuntu18_04
gedit vrep.sh 

```
modify the line **MyVrepNaoPath=/home/newubu/Robotics/nao/vnao/plugin-v2** with the correct path. In our example :
**MyVrepNaoPath=/home/someuser/ue52_nao_lab/UE52-VS-IK**. The simulator is started with :
```
./vrep.sh
```
The scenes that can be loaded are in **UE52-VS-IK/vs/scenes** folder.

*Note* : if you have 4K display, to increase the size on the font you have to change the settings in **usrset.txt** in **system** folder.
This line :
```
highResDisplay = -1 // -1=automatic, 0=disabled, 1=enabled.
```
has to be replaced with :
```
highResDisplay = 1 // -1=automatic, 0=disabled, 1=enabled.
```

The robot will be controlled in Python2.7. It is recommended to use a Python virtual environment for this (to do).
Create a folder for your Python project (you can use PyCharm, Spyder, ...).
Here we will do it manually. We open a new terminal.
```
cd
cd ue52_nao_lab
mkdir py
cd py
git clone https://gitlab.ensta-bretagne.fr/zerrbe/nao_visual_servoing_lab.git
mkdir lab
cd lab
cp ../nao_visual_servoing_lab/nao_simple_test.py .
cp ../nao_visual_servoing_lab/setup_pynaoqi.bash .
```

In **setup_pynaoqi.bash** set the correct value in NAOQI_PATH, the path to the UE52-VS-IK folder.
In our example, replace :
```
NAOQI_PATH="/home/newubu/Robotics/nao/vnao/plugin-v2"
```
with :
```
NAOQI_PATH="home/someuser/ue52_nao_lab/UE52-VS-IK"
```
Each time you use a new terminal, first time you will have to execute **setup_pynaoqi.bash** :
```
source setup_pynaoqi.bash
```
Then you can test that you can control the robot and get images from the camera by executing 
```
python3 nao_simple_test.py
```
You will have to edit **nao_simple_test.py** to change the path to the images folder **imgs** in the function 
**nao_drv.set_virtual_camera_path()**. In our example we will change :
```
nao_drv.set_virtual_camera_path("/home/newubu/Robotics/nao/ue52_nao_lab/UE52-VS-IK/imgs")
```
with :
```
nao_drv.set_virtual_camera_path("/home/someuser/ue52_nao_lab/UE52-VS-IK/imgs")
```

## driver 
*nao_driver.py* is a class aimed at giving easy access to NAO humanoïd, both for virtual and real robot.
 