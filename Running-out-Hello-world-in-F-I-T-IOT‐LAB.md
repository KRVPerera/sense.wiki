# Hello world
This is the simple Hello World application in RIOT of examples. But since we have our own environment setup and scripts set to run the sense project, it is good to start with the Hello World tutorial first.

## Login to FIT IOT-LAB
First, create an account and ensure you have access to the FIT IOT-Lab ssh frontend. If you don't know about FIT IOT-Lab checkout their design here.
https://www.iot-lab.info/docs/getting-started/design/

SSH access
Use this link setup ssh access to IOT Lab https://www.iot-lab.info/docs/getting-started/ssh-access/

## Cloning
Just to make it simple clone this repository in the home folder of the IOT Lab
```bash
git clone git@github.com:KRVPerera/sense.git
cd sense
git submodule update --init
```
That is because we will be using the default `~/shared` folder in the IOT Lab. 

## Setup
Add below line to the `.bashrc ` file.
```.bashrc
source $HOME/sense/setup.sh
```

## Hello
Now from within the sense project home folder. Just run `make hello`. You should see the firmware building and running as an experiment in IOT test bed. You should see below the hello message being printed on the shell. You can type ctrl+c to exit the shell.

```console
#-------------------------------------------------------#
#----- This is group 12 talking Hello world - (   1)  --#
#-------------------------------------------------------#

You are running RIOT on a(n) iotlab-m3 board.
This board features a(n) stm32 MCU.

#-------------------------------------------------------#
#----- This is group 12 talking Hello world - (   2)  --#
#-------------------------------------------------------#

You are running RIOT on a(n) iotlab-m3 board.
This board features a(n) stm32 MCU.
^C
Waiting that experiment 384685 gets in state Running,Terminated,Stopped,Error
Job ID 384685 State: "Running"
Stopping Job ID 384685
{
    "id": 384685,
    "status": "Delete request registered"
}
```

## No errors
You are good to go for the project setup.

## Have errors
If you had trouble please follow this simple example given by FIT IOT LAB first to get an idea. Then you will understand your issue.
https://www.iot-lab.info/learn/getting-started/microcontroller/ 
