Our web application Swapify is currently working on AWS Server (region Frankfurt) with Ubuntu 18.04.3 LTS. 

IP address of the server: **18.193.17.141**

Web domain: [http://18.193.17.141/](http://18.193.17.141/) 

Will be [http://swapify.fri.uniza.sk/](http://swapify.fri.uniza.sk/) in future.


## AWS Management Console
To create and manage AWS VM EC2 instances, sign-in ID and password provided by our AWS account owner is required.

AWS console URL: [signin.aws.amazon.com/console](https://signin.aws.amazon.com/console)

Sign in as **IAM user**.


## Login to VM EC2 instance
**Requirements:**
* WinSCP, PuTTY or other.
* Swapify SSH key (recieved from AWS EC2 instance creator)


**Create new connection in WinSCP**

1. New Site

   **File protocol:** SFTP

   **Host name:** 18.193.17.141

   **Port number:** 22

   **User name:** ubuntu

   **Password:** (empty)

2. Add SSH key "**swapify.ppk**"

   Go to **Advanced...** in WinSCP New Site settings

   Select SSH -> Authentication

   Add path to Private key file (add path to your **swapify.ppk**)

   Click **OK** and **Save**

   Login setup is completed and you can now use WinSCP or right-click on your site and Open in PuTTY :)


***

**Note:**
Using default *.pem key for SSH connection is also possible.

(*.pem key is generated after creation of new EC2 instance)

1. Copy your .pem key into **C:/Users/YourUsername/.ssh/** (hidden folder)

2. Add identity using Git-Bash console (or other) in this folder and run command:

   **$** ssh-add ~/.ssh/swapify-key.pem

3. You can login using your Git-Bash with command:

   **$** ssh -i swapify-key.pem ubuntu@18.193.17.141

***
### .pem to .ppk conversion

**PuTTY Key Generator(PuTTYgen):**
Conversions -> import key (your *.pem (BEGIN RSA ... END RSA FILE))

**passphrase:** leave it empty

***

## Swapify location on EC2 instance

Our application is located in **/home/ubuntu/Swapify**

**/home/ubuntu/Swapify_settings** folder contains **appsettings.json** with setting and passwords for email server


***


# Docker & how to build applcation

Swapify application runs using docker containers. Here is brief guide on how to build and run application.

**/home/ubuntu/Swapify/data** contains data for MongoDB and preserves them, even after application is turned off and containers deleted.

**/home/ubuntu/Swapify/logs** contains error logs from BE


After Swapify files are copied to server, you can build and run the application :)

Use **"sudo su"** for root access.

root@ip-xxx-xx-xx-xx:/home/ubuntu/Swapify#

## Build & run

**#** docker-compose up -d


## Stop

**#** docker-compose down

## Rebuild

**#** docker-compose down

**#** docker rmi swapify-app -f

**#** docker system prune

**#** docker-compose up -d





