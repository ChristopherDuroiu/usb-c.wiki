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
