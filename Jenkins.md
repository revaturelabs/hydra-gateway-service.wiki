Jenkins

This is the documentation for the Jenkins part of the pipeline. The pictures show an example of what the jenkins build configuration should look like.



	Make sure that you are discarding the old builds so that Jenkins does not run out of memory.

	The repository url should point to one of the microservices in the hydra ecosystem. For the credentials you will need to ask one of the product owners which credentials to use for the git repository. You can also specify which branch to build; this one is currently building the master branch.

Make sure that the GitHub hook trigger is checked so that the builds will automatically start when there is an update to the project.

The POM should not be much of an issue just make sure that if the POM file is not in the root of the project you give it a proper path.

In order to push to cloud foundry you to make sure that the jenkins cloud foundry plugin is installed on the jenkins server. The fields that need to be filled out have to do with where to push the built service. The target in the example is just for pivotal cloud foundry. The product owners should know which credentials, which organization, and which space to use. At the time of writing this the max timeout for jenkins is 180 seconds when it is pushing to PCF. After 180 seconds if jenkins does not receive a message back from PCF it will time out and mark the build as a failure, but that doesn’t mean the PCF deployment failed.





Instead of having the settings for PCF in a manifest.yml file, put them in jenkins and it will take care of the configuration. You can declare what environment variables the service will need as well as any PCF services it will need to run.

Below where the services are declared there is a button labeled advanced, click that button.


After you click the advanced button these extra settings will pop up. The application path needs to be filled with where the .jar file will be living after you build the service. Generally it will be located in your target folder.

In order to trigger a SonarQube build, add a post-build action to trigger a parameterized build on other projects.



Specify a predefined parameter for the branch to run the scan on.  Make sure this is the same branch you are building on in this build.  It is important to note that you can pass environment variables here as well.
