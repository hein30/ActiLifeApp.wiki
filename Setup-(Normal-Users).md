This software requires **Java Runtime Environment** (requires Java 9 on high-screen resolution devices for proper rendering of the application) and **OpenJSCAD** installed on the machine. 

## Java Installation
Download [required version](http://www.oracle.com/technetwork/java/javase/overview/index.html) on Oracle website, and follow the instructions from the installer.

## OpenJSCAD Installation
OpenJSCAD is a software that generates .stl(ASCII) files from .jscad files. An online version of this can be found [here](https://openjscad.org). In order to automate the 3D model generation, we need to install an offline version in our local machine. The installation process is as follow: 

1. Install Node.js
2. Install Git
3. Install OpenJSCAD

### 1. Node.js Installation
Download and install appropriate version of [here](https://nodejs.org/en/download/). It is generally a better idea to use LTS versions rather the current versions. 
Node.js installation for linux is different. 

Check if Node.js has been installed correctly by opening a command terminal and running the below commands.
    node -v
    npm -v 


### 3. OpenJSCAD Installation
After successful installation of node.js, open command terminal and enter the following line to install OpenJSCAD. 

    npm install -g @jscad/openjscad

