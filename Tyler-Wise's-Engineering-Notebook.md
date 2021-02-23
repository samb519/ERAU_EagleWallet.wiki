# Engineering Notebook

## 2/2/2021
* Began initial infrastructure setup of servers for mock backend 

## 2/4/2021
* Got server for backend stood up with databases, nginx, and ASP.NET for web hosting
  * Has segmentation faults when compiling dotnet applications

## 2/8/2021
* Worked more on getting the servers working correctly to no result. Going to try to setup with alternate settings on the container

## 2/10/2021
* Worked on SRS

## 2/11/2021
* Got the second version of the container reinitialized with mssql, nginx, and ASP.NET. Trying to use a newer version of Ubuntu for better support and compatibility

## 2/14/2021
* Got the basic API project setup, integrated with git, and configured to have a Swagger Contract that documents the API behaviour
* Finished configuring the container to route traffic through nginx to the dotnet application
* Setup Lets Encrypt with Certbot for HTTPS traffic
  *  This includes automatic renewal of the certificates
* Setup systemd units to keep the API online in case of power outages or application crashes
* Got a simple build/deployment script setup for the API


## 2/16/2021
* Worked more on networking infrastructure and organization

## 2/17/2021
* Worked on SDD
* Got Will setup to begin working on API and DB changes on my network via VPN

## 2/18/2021
* Finished getting the domains setup for the API and the initial security and networking configurations

## 2/22/2021
* Got stored procedures created for creating users and logging in for the DB