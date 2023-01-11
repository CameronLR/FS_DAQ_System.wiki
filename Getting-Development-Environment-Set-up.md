## Overview
This is a guide to setting up your computer to start working on FS_DAQ's system. It is recommended to use the same tools as described in this guide to make set-up and development easiest.

## Software Requirements
To get started you will first have to install [VSCode](https://code.visualstudio.com/download) for your specific system.

You will also need to install [Git] (https://git-scm.com/book/en/v2/Getting-Started-Installing-Git) to interact with this repo

## Creating Repo Clone
To set up this repo clone, I recommend using git bash, which would have been installed in the previous step. Open git bash and cd to the directory you would like to create your local git clone. Then run the following - 
```
git clone https://github.com/CameronLR/FS_DAQ_System.git
```

## Installing VSCode's platformio plugin
For the development of our Nano and Teensy code, we are using platformio. There is a very useful plugin that is available on VSCode that allows for easy set-up and development.

To install, click on extensions on the left-hand side of the VSCode IDE; search for "PlatformIO IDE" and click install. 

## Setting up platformio with FS_DAQ project
Both Teensy and Nano are set up as separate platformio projects, each this their own platformio.ini set-up files. These files describe to platformio the boards, framework, and libraries specified for that project.

To set up each project you will have to click on the platformio extension which should now be on the left bar, then click "Projects & Configuration". Now click "Add Existing" in the top right and select either the nano directory or teensy directory (both should have a `platformio.ini` file inside). The project may not appear straight away but once they do you can then open it.

## Building and Running software using platformio
Go into the directory you want to build and at the bottom you should see some buttons specific to platformio. One will say something like Default(xxxx), make sure this is on the target you want to build. Then to build click the tick in the bottom bar. To upload the software onto the target press the right arrow.