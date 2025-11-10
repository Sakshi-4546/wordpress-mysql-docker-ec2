#  Deploying WordPress with MySQL using Docker on AWS EC2

## 📘 Project Overview
In this project, I deployed a *WordPress website* using *Docker containers* on an *AWS EC2 instance*.  
The setup includes two containers — one for *MySQL database* and another for *WordPress*.  
The WordPress site was successfully accessed using the *EC2 public IP address* in the browser.

---
## Tools & Technologies

- AWS EC2
- Docker
- WordPress
- MySQL
---

##  Steps to Create the Project

### Step 1 :- Launch EC2 Instance
- Launch an *EC2 instance* (Ubuntu or Amazon Linux).  
- Open ports *80 (HTTP)* and 443(HTTPS)  

![](./Img/Screenshot%20(77).png)
### Step 2 :- Connect to the instance using SSH.
- Update the package 

![](./Img/Screenshot%20(78).png)

### Step 3 :- Install Docker

![](./Img/Screenshot%20(79).png)
### Step 4 :- Start docker and check status

![](./Img/Screenshot%20(80).png)

### Step 5 :- Write the command sudo su to become root user and  *Create mysql container*
- Check the container and image of mysql 

![](./Img/Screenshot%20(81).png)

### Step 6 :- Go inside the mysql container and check wordpress database is created or not

![](./Img/Screenshot%20(82).png)

### Step 7 :- Create wordpress container

![](./Img/Screenshot%20(83).png)

### Step 8 :- Access Wordpress
- Open your browser and go to :
http://<your-ec2-public-ip>
- You'll see the Wordpress language seletion page.

![](./Img/Screenshot%20(84).png)

### Step 9 :- Complete the installation to create your site

![](./Img/Screenshot%20(85).png)

## Conclusion :-
Successfully deployed a WordPress website using Docker containers on AWS EC2 .
This project demonstrates how to run and link containers directly for web application setup.

---



