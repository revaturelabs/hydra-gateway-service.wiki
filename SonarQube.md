# SonarQube Jenkins integration

SonarQube is a code quality analysis tool.

## Prerequisites

### Plugins

SonarQube Scanner for Jenkins

https://docs.sonarqube.org/display/SCAN/Analyzing+with+SonarQube+Scanner+for+Jenkins

Http Request Plugin (For optional custom slack web-hooks) https://wiki.jenkins.io/display/JENKINS/HTTP+Request+Plugin

## Configuration

Jenkins - Global tool configuration
Add SonarQube scanner

![](https://raw.githubusercontent.com/wiki/revaturelabs/hydra-gateway-service/images/SonarQube/1.png)

Jenkins - Configure System
	Setup SonarQube servers

![](https://raw.githubusercontent.com/wiki/revaturelabs/hydra-gateway-service/images/SonarQube/2.png)

Setup quality gates

![](https://raw.githubusercontent.com/wiki/revaturelabs/hydra-gateway-service/images/SonarQube/3.png)

### Build Configuration

Add “Execute SonarQube Scanner” as a build step with the appropriate analysis properties:
![](https://raw.githubusercontent.com/wiki/revaturelabs/hydra-gateway-service/images/SonarQube/6.png)


### Code Quality

Set up a quality gate where you indicate quality specifications for code.  In Jenkins, you can fail a build if it doesn’t meet the required specifications for this gate using the name of the gate.

### Reports

Navigate to reports via the SonarQube dashboard!  These will be contained in the project specified in the previous steps.

![](https://raw.githubusercontent.com/wiki/revaturelabs/hydra-gateway-service/images/SonarQube/7.png)

You can also set up quality gates here for use in future scans

![](https://raw.githubusercontent.com/wiki/revaturelabs/hydra-gateway-service/images/SonarQube/5.png)

## Triggering the Build

Add a post build action to a service and link it to the corresponding test!  This works well because we can abstain from a code analysis if the build fails if we so choose.  Additionally, the process can be reversed where the Sonar build triggers the actual build and the sonar build is triggered by a push to the repository.  The advantage of this is that the main build won’t even happen if the code analysis fails enforcing a certain code quality for the entire ecosystem.

Parameters can be passed in via the build trigger to specify a branch to test on if setup in the sonar build.  An example of this is shown in the screenshot below:



### Slack Integration
	
	Post the completed analysis on slack! For this install the incoming webhooks plugin to slack and get the link required for posting to a channel.  Next add a post-build action to the end of the Sonar job.  This will be a post request.

![](https://raw.githubusercontent.com/wiki/revaturelabs/hydra-gateway-service/images/SonarQube/8.png)

Click the advanced, and use the following as an example of what to post to slack!

![](https://raw.githubusercontent.com/wiki/revaturelabs/hydra-gateway-service/images/SonarQube/9.png)

Slack has some pretty thorough documentation on message formatting.  (This might be a good start!)  Environment variables are used to automatically add a name and number to the build text.

Jenkins can give you even more control by allowing for conditional build steps.  This could lead to different messages based on the status of the build.  For example, one could send a different message or post to a different channel if a build fails a quality gate letting the devs know they need to have another look at whatever they just pushed.

Furthermore, later versions of SonarQube have built-in webhooks which with a little tinkering could allow for the analysis results to be directly posted to slack. (version 6.2 and up)
