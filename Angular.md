# Angular 4 Jenkins Integration

## Prerequisites

* [Install NodeJS](https://nodejs.org/en/download/package-manager/)

* [Install webpack](https://webpack.js.org/guides/installation/)

* [Add Push to Cloud Foundry Plugin (if using PCF as platform)](https://wiki.jenkins.io/display/JENKINS/Cloud+Foundry+Plugin)

## Configuration

1. Go to your build configuration on Jenkins: (assuming you have a setup project to build the application)

2. Add a Pre Build step - select Execute Shell Script

![prebuild_image](https://raw.githubusercontent.com/wiki/revaturelabs/hydra-gateway-service/images/Angular/add_prebuild.png)

3. Add the following script

![prebuild_script](https://raw.githubusercontent.com/wiki/revaturelabs/hydra-gateway-service/images/Angular/prebuild.png)

Npm version - there to make sure you npm installed correctly (optional)
Cd [client-side] - navigate to folder housing angular application. Not necessarily client-side *****
Npm install - command to create and install all node modules as needed with the angular package *****
Cd node_modules - navigate to the node_modules folder to make sure the next command installs the module in the correct context *****
Sudo npm install --unsafe-perm -g node-sass - if you are running the first time you will need to run this command. This installs a node module that allows you to run npm install in all later builds (dependent on EC2 operating system) *****
https://github.com/sass/node-sass/blob/f2df3d90093adcc10dfbbefc74d3e32cdba82d2c/TROUBLESHOOTING.md#cannot-find-module-rootinstalljs
Npm install uglifyjs-webpack-plugin - install / update the package to allow the angular package to work properly *****
Npm run build --prod - command to create and build the angular project
Cd .. - navigate back out of the client-side folder 

NOTE: lines with ***** need to be commented out after the initial run!!!!!

	Setup Build Configuration

	Note: not necessarily “spring-boot-server”. Replace with name of spring boot application

	Add Post Build Step of pushing to PCF (platform for deployment)


	Setup Push to Cloud Foundry

