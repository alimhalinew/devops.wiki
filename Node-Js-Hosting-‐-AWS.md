# Manual Node Js Hosting

## Below are the following steps..
1. Step1 -- Login in AWS and go to EC2

![image](https://github.com/alimhalinew/devops/assets/38875893/96501b61-9bbe-456f-ac16-47dd64a1e409)

2. Step2- Click on launch a stance link and fill the EC2 details..
![image](https://github.com/alimhalinew/devops/assets/38875893/2bcc3bed-96db-408b-8934-dbc3cf2c38dc)

  After launching the new instance
  ![image](https://github.com/alimhalinew/devops/assets/38875893/5eb1e091-ecb3-4196-910a-96bf740baaeb)


3. Step3- Click Elastic Ip link -create elastic ip (static Ip) and bind with your instance, because static does not change If the instance started.  
  
   ![image](https://github.com/alimhalinew/devops/assets/38875893/9f07ffaf-e138-436c-aded-2bcaa39eb2d3)

4. Step4 - connect instance 
    
  ![image](https://github.com/alimhalinew/devops/assets/38875893/c113f253-1056-46dd-b2a7-09b1bc756ca5)

5.  step5 - open terminal - paste 
    
  ![image](https://github.com/alimhalinew/devops/assets/38875893/45e316ae-1667-4bb8-91d4-fa9b03f167a8)
6. Step6 - update package and dependencies 
   
  ![image](https://github.com/alimhalinew/devops/assets/38875893/b7aee3a1-f085-46b9-b3bb-18162a5390c6)

7. Step7 - Install Node and NPM
  
  ```shell
  curl -sL https://deb.nodesource.com/setup_18.x | sudo -E bash -
  sudo apt-get update
  sudo apt install nodejs
  node --version
  ```
8. Step8 - Create workspace folder and Clone your project from Github
  > 
  ```shell
   mkdir workspace
   cd workspace
   git clone https://github.com/piyushgargdev-01/short-url-nodejs
  ```
9. Step8 - Run your application
  ```shell
   npm install
   node server.js
  ```











