Go here, [RabbitMQ](http://www.rabbitmq.com/), to read about RabbitMQ. This page will mostly be focused on how to setup your RabbitMQ instance on PCF.

In order to get started with RabbitMQ on Pivotal Cloud Foundry (PCF) we can either set up our own RabbitMQ server or use PCF’s own messaging service. PCF has a service called CloudAMQP on the service marketplace with five different plans for you choose from. They are in order of ascending price, Little Lemur, Tough Tiger, Big Bunny, Roaring Rabbit, and Power Panda. Little Lemur and Tough Tiger are hosted on shared servers so you will not have admin rights to your RabbitMQ Instance. Being an admin allows you to configure your instance with json documents so you can upload your settings rather than doing it manually. Also in order to get any sort of connection count you will need to at least get a Big Bunny plan. For the remainder of this we will be talking about the plans that allow you to have admin rights. 

After you decide what plan to go with you will be given access to the CloudAMQP management console. You get there by clicking on your CloudAMQP service in PCF and then clicking the link outlined below.

![CloudAMQP Dashboard](https://raw.githubusercontent.com/wiki/revaturelabs/hydra-gateway-service/images/CloudAMQP/CloudAMQP_Dash.jpg)

After clicking that link to will be brought to the CloudAMQP manager page. This is different from the RabbitMQ manager gui which you can get to from this page.

![CloudAMQP Dashboard](https://raw.githubusercontent.com/wiki/revaturelabs/hydra-gateway-service/images/CloudAMQP/CloudAMQP_Manager_GUI.png)

So after clicking on the RabbitMQ Manager button you are taken to the rabbit MQ gui which looks like this.

![RabbitMQ Dashboard](https://raw.githubusercontent.com/wiki/revaturelabs/hydra-gateway-service/images/CloudAMQP/RabbitmanGUI.png)


The current screen is the overview screen that gives you statistics and a quick summary of happening in your RabbitMQ instance. The connections tab shows you the active connectections other applications have made with your server. The channels tab is self explanatory. The Exchanges tab and the Queues tab contain lists of their respected element, and you can create new ones within those pages. The admin tab contains administrative controls for the RabbitMQ instance.

When you scroll down on the overview page you see three more dropdowns which are Ports and Contexts, Export Definitions, and Import Definitions. The ones we care about the most are the import and Export definitions as seen below.

![RabbitMQ Settings](https://raw.githubusercontent.com/wiki/revaturelabs/hydra-gateway-service/images/CloudAMQP/RabbitImportExport.png)

On order to export all configuration details that this instance relies on just click the Download Broker definitions to get a json file with all of the details. Import works the same way but in reverse. Choose a properly formatted json file and click the upload broker definitions file to configure your instance.

FAQ:
	If you make new queues and cannot see them go into the admin tab and click the user you are currently signed in as. Then look to see if you have another virtual host and set your permissions so that you have full access. (Can only do this as admin)

