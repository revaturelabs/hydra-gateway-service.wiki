# Angular 4 Jenkins Integration

## Prerequisites

* [Install NodeJS](https://nodejs.org/en/download/package-manager/)

* [Install webpack](https://webpack.js.org/guides/installation/)

* [Add Push to Cloud Foundry Plugin (if using PCF as platform)](https://wiki.jenkins.io/display/JENKINS/Cloud+Foundry+Plugin)

## Configuration

##### 1. Go to your build configuration on Jenkins: (assuming you have a setup project to build the application)

##### 2. Add a Pre Build step - select Execute Shell Script

![prebuild_image](https://raw.githubusercontent.com/wiki/revaturelabs/hydra-gateway-service/images/Angular/prebuild_shell.png)

##### 3. Add the following script

![prebuild_script](https://raw.githubusercontent.com/wiki/revaturelabs/hydra-gateway-service/images/Angular/prebuild.png)

* cd [client-side] (not necessarily client-side, navigate to folder that houses angular project)
* npm version - (optional, just to make sure npm is installed correctly)
* rm -r node_modules (**CHECK NOTE**: if you want to get fresh dependencies)
* rm package-lock.json (**CHECK NOTE**: if you want to get fresh dependencies)
* mkdir node_modules (**CHECK NOTE**: create a new node_modules folder for new dependencies)
* cd node_modules (**CHECK NOTE**: navigate into the node_modules folder)
* sudo npm install --unsafe-perm node-sass (**CHECK NOTE**: install [node-sass](https://github.com/sass/node-sass/blob/f2df3d90093adcc10dfbbefc74d3e32cdba82d2c/TROUBLESHOOTING.md#cannot-find-module-rootinstalljs) which is required to npm install)
* npm install uglifyjs-webpack-plugin (**CHECK NOTE**: install uglifyjs-webpack-plugin which is required to build)
* cd .. (**CHECK NOTE**: navigate out to the client-side directory)
* sudo npm install (**CHECK NOTE**: install all dependencies )
* npm run build --prod ( builds and moves the built files into the appropriate folder within the spring boot application)
**NOTE**: ALL ITEMS WITH **CHECK_NOTE** MUST BE RUN TOGETHER OR NOT AT ALL FOR THE BUILD TO WORK CORRECTLY. The purpose of these is to install node_modules in case new modules are added to the project or if you want to make a clean build

##### 4. Setup Build Configuration

![build](https://raw.githubusercontent.com/wiki/revaturelabs/hydra-gateway-service/images/Angular/build.png)

**Note**: not necessarily “spring-boot-server”. Replace with name of spring boot application

##### 5. Add Post Build Step of pushing to PCF (platform for deployment)

![cloudfoundry](https://raw.githubusercontent.com/wiki/revaturelabs/hydra-gateway-service/images/Angular/postbuild_shell.png)

##### 6. Setup Push to Cloud Foundry

![cloudfoundry](https://raw.githubusercontent.com/wiki/revaturelabs/hydra-gateway-service/images/Angular/cloudfoundry.png)

