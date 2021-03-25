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

## 2/24/2021
* Started getting email server initialized

## 2/25/2021
* Finished setting up email server but its not working. Still need to figure out why

## 3/2/2021
* Did a lot of digging into the email server issues, it looks like Spectrum is blocking self-hosted emails from their home use customers so I will need to put something in AWS for it

## 3/4/2021
* Developed the framework for payment and integrated it into the database

## 3/9/2021
* Got all of the database scripts organized into git and finalized structure
* Integrated the payment framework into the API

## 3/10/2021
* Worked on the test plan

## 3/11/2021
* Got my AWS account setup so I can try to setup the email server and began working on the AWS internal setup

## 3/16/2021
* Kept working on the AWS configuration and worked on getting the initial email configuration built

## 3/24/2021
* Worked more on the email server and got all and DNS records in place. For some reason mail is not leaving the EC2 so I need to look into what might be restricting outgoing mail.