Pivotal Cloud Config
Pre-requisites: 

![config service](https://raw.githubusercontent.com/wiki/revaturelabs/hydra-gateway-service/images/CloudConfig/config_server.png)

A private Github or Gitlab repo
The cloud config service from the pivotal marketplace


Configuration:

![pcf cloud config settings](https://raw.githubusercontent.com/wiki/revaturelabs/hydra-gateway-service/images/CloudConfig/config_settings.png)

Navigate to the settings tab of the config server and toggle the Enter JSON option. 

![https on gitlab](https://raw.githubusercontent.com/wiki/revaturelabs/hydra-gateway-service/images/CloudConfig/https_gitlab.png)

Get your https link from gitlab/github and use it for your uri in the JSON. Then put your username and password in as shown in the above picture, then click update and the config server will update and attempt to connect to the repo. If you click the manage link at the top right, it’ll tell you there whether or not the server is successfully up.
Use:

![yml](https://raw.githubusercontent.com/wiki/revaturelabs/hydra-gateway-service/images/CloudConfig/yml.png)

Finally, in the bootstrap.yml files of each service simply reference the service name and config server uri as shown above.

To get the config uri, bind an app to it in PCF, then navigate to that bound apps settings and look for the following option:

![env show](https://raw.githubusercontent.com/wiki/revaturelabs/hydra-gateway-service/images/CloudConfig/envvars.png)

Within the ENV VARS, look for the “p-config-server” portion, there you will find the uri.

![env vars](https://raw.githubusercontent.com/wiki/revaturelabs/hydra-gateway-service/images/CloudConfig/config_uri.png)

On the private repo itself, you simply make .yml files for every service, using the name you specified in the bootstrap and it will now use the config server to find it’s yml.



