# Deployment Plan
## Creating a Plan
* Obtain equipment (RPi or AWS).
* Git:  Setting up an environment on deployment host to synchronize changes.
* Java:  Building and running the Web Application on the deployment host.  This involves resolving any dependencies for Web Application.
* Service File:  This involves starting and keeping Java Web Application  running.
* Nginx File:  This is the Reverse Proxy configuration setup directing HTTP(S) requests to Web Application. This setup can support multiple Web Applications.
* DNS routing:  This involves having a friendly domain name to route to the server hosting the Web Application proxy.   Note, port forwarding is required when server has private IP and is behind a router.
* Certbot (certbot --ngiinx):  This is certificate setup to enable your Web Application to be secure.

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

## Prepare Java Web Application for Internet access
<details>
  <summary>Establish a service to enable Java Web Application to always run on Server!</summary>
To run and start application automatically it will require a the JAR file from previous step to run from a .service file. 
In this service file we are providing details of the java runtime service: 
* start after “network.target” has been started
* the ExecStart is the same as command you validated to executes JAR

Create a 'service' file as administratr: 
* sudo nano <filename> 
* change nighthawk_csa reference or jar file name as applicable to your project
* replace User=pi with User=ubuntu if on AWS

File is located at /etc/systemd/system/nighthawk_csa.service. 
```
[Unit]
Description=Java
After=network.target

[Service]
User=ubuntu
Restart=always
ExecStart=java -jar /home/ubuntu/nighthawk_csa/target/csa-0.0.1-SNAPSHOT.jar

[Install]
WantedBy=multi-user.target 
```    

Run and enable your service file
```
$ sudo systemctl start nighthawk_csa
$ systemctl status nightawk_csa
```

If succesfull, enable your service file to be persistant on machine
```
$ sudo systemctl enable nighthawk_csa

```
</details>

<details>
  <summary>Enable Nginx to retrieve Java Web Application on external request (Reverse Proxy)!</summary>
  
File is located at /etc/nginx/sites-available/nighthawk 
```
server {
    listen 80;
    listen [::]:80;
    server_name nighthawkcodingsociety.com;

    location / {
        proxy_pass http://localhost:8080;
    }
}
```
Link configuration to enabled location and test to make sure there are no errors:

    $ sudo ln -s /etc/nginx/sites-available/nighthawk_csa /etc/nginx/sites-enabled
    $ sudo nginx -t

If there are no errors, restart NGINX so the changes take effect:

    $ sudo systemctl restart nginx

Advanced, if you setup a second application, you will need a subdomain (csa) and alter runtime port (8081).  File is located at /etc/nginx/sites-available/nighthawk_csa 
```
server {
    listen 80;
    listen [::]:80;
    server_name csa.nighthawkcodingsociety.com;

    location / {
        proxy_pass http://localhost:8081;
    }
}
```
  
</details>
    

## Prepare Internet to route to Nginx server
<details>
  <summary>Goto freenom.com and register your public IP Address to a Domain!</summary>

```diff
- Domain and Public IP Address match your nginx configuration files 
+ REPLACE freenom config with your-domain and your-public-ip, make one or more a records for each project
```

#### This illustration shows configuration of A records within the domain.  As an advanced configuration, it shows configurations of CNAME records which are used for setting up subdomains.  All records resolve to the same IP address.
<img src="https://github.com/nighthawkcoders/flask-idea-homesite/blob/master/assets/dns.png" width="600">
</details>


<details>
  <summary>Port Forward your public IP address access to your Nginx/RPi server!</summary>

```diff
- Your Public IP Address needs to connect to your host on Private IP network through Port Forwarding 
+ PROCESS will vary on every home network, but basic premiss is to Port forward HTTP external port 80 to your Private Host (aka RPi) on internal port 80.  Also HTTPS external port 443 to Private HOST internal port 443
```

#### This illustration shows configuration of HTTP, as well as some other common service to access a Private IP host computer through port forwarding.  It is always recommended to minimize access points from internet to your home network.
<img src="https://github.com/nighthawkcoders/nighthawk_csp/blob/master/static/assets/portforward.png" width="600">

#### This illustration shows configuration of HTTPS, required for SSL
<img src="https://github.com/nighthawkcoders/flask-idea-homesite/blob/master/assets/SSLPortForward.png" width="600">

</details>