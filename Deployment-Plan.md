# Deployment Plan
## Creating a Plan
* Obtain equipment (RPi or AWS).
* Git:  Setting up an environment on deployment host to synchronize changes.
* Java:  Building and running the Web Application on the deployment host.  This involves resolving any dependencies for Web Application.
* Service File:  This involves starting and keeping Java Web Application  running.
* Nginx File:  This is the Reverse Proxy configuration setup directing HTTP(S) requests to Web Application. This setup can support multiple Web Applications.
* DNS routing:  This involves having a friendly domain name to route to the server hosting the Web Application proxy.   Note, port forwarding is required when server has private IP and is behind a router.
* Certbot (certbot --ngiinx):  This is certificate setup to enable your Web Application to be secure.
_________________________________________________________________________________________________________________________________________________________
* Trying to get deployment up as soon as possible. Working on the raspberry pi and getting our files up. Some errors are the jar files and the freenom is down as well.

## Helpful Habits
* Be proactive and work on Deployment a couple days or a week before the due date
* Make sure to ask scrum team, crossover team, or Mr. Mortensen for help

# Deployment Update Procedure
* If project is running, stop running project from spring boot by doing command ctrl+C
* Also stop running nginx by doing the command sudo systemctl stop nginx
* Then do a sudo git pull in your directory
* Once it pulls your lastest project, run sudo mvn package
* It will load up your jar file
* Copy the jar file that was created by the mvn package and run the command sudo java -jar /home/pi/usb-c/target/serving-web-content-0.0.1-SNAPSHOT.jar
* That will load up spring bootand then you can go back to your nginx and do a sudo systemctl start nginx
* Once you have completed all these steps your project should be running on your website successfully 

## Nginx Config
* [Nginx Running Status](https://docs.google.com/document/d/1Ei4OZEkZRD4rnoqA1NBNU6iOBaYLWJ3utBoWIzWbhXc/edit?usp=sharing)
