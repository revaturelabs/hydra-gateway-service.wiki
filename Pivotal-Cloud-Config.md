Pivotal Cloud Config
Pre-requisites: 

A private Github or Gitlab repo
The cloud config service from the pivotal marketplace


Configuration:

Navigate to the settings tab of the config server and toggle the Enter JSON option. 

Get your https link from gitlab/github and use it for your uri in the JSON. Then put your username and password in as shown in the above picture, then click update and the config server will update and attempt to connect to the repo. If you click the manage link at the top right, it’ll tell you there whether or not the server is successfully up.
Use:

Finally, in the bootstrap.yml files of each service simply reference the service name and config server uri as shown above.

To get the config uri, bind an app to it in PCF, then navigate to that bound apps settings and look for the following option:


Within the ENV VARS, look for the “p-config-server” portion, there you will find the uri.

On the private repo itself, you simply make .yml files for every service, using the name you specified in the bootstrap and it will now use the config server to find it’s yml.



