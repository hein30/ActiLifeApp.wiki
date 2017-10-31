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

Check if Node.js has been installed correctly by opening a command terminal and run the following commands one after another.
     
    node -v
    npm -v 

A successful installation should look very similar to the following screenshot. ![Successful node.js installation ](https://i.imgur.com/QJutQOh.png)


### 2. Git Installation 
Another prerequisite software needed to download and install OpenJSCAD. Download [here](https://git-for-windows.github.io/) and install using the default settings. 

Check if Git has been installed properly by running the following command in the terminal.

    git -v

A successful installation should look very similar to the following screenshot. ![Successful Git installation](https://i.imgur.com/ZfUDTWv.png)


### 3. OpenJSCAD Installation
After successful installation of node.js, open command terminal and enter the following line to install OpenJSCAD. 

    npm install -g @jscad/openjscad

Check if OpenJSCAD has been installed successfully by running the following command in the terminal. 

    openjscad

A successful installation should look very similar to the following screenshot. ![Successful openjscad installation](https://i.imgur.com/Y1sogeF.png)