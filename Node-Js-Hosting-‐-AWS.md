# Manual Node Js Hosting

## Below are the following steps..
### 1. Step1 -- Login in AWS and go to EC2

![image](https://github.com/alimhalinew/devops/assets/38875893/96501b61-9bbe-456f-ac16-47dd64a1e409)

### 2. Step2- Click on launch a stance link and fill the EC2 details..
![image](https://github.com/alimhalinew/devops/assets/38875893/2bcc3bed-96db-408b-8934-dbc3cf2c38dc)

  After launching the new instance
  ![image](https://github.com/alimhalinew/devops/assets/38875893/5eb1e091-ecb3-4196-910a-96bf740baaeb)


### 3. Step3- Click Elastic Ip link -create elastic ip (static Ip) and bind with your instance, because static does not change If the instance started.  
![image](https://github.com/alimhalinew/devops/assets/38875893/d3c03914-8d69-4675-908f-fe83962423f3)
![image](https://github.com/alimhalinew/devops/assets/38875893/23bba89c-0e57-4123-bf26-e312e86ab94d)
![image](https://github.com/alimhalinew/devops/assets/38875893/c6a0c556-665f-4e0e-8950-0eb621ae4dbb)


  
### 4. Step4 - connect instance 
    
  ![image](https://github.com/alimhalinew/devops/assets/38875893/c113f253-1056-46dd-b2a7-09b1bc756ca5)

### 5.  step5 - open terminal - paste 
    
  ![image](https://github.com/alimhalinew/devops/assets/38875893/45e316ae-1667-4bb8-91d4-fa9b03f167a8)
### 6. Step6 - update package and dependencies 
   
  ![image](https://github.com/alimhalinew/devops/assets/38875893/b7aee3a1-f085-46b9-b3bb-18162a5390c6)

### 7. Step7 - Install Node and NPM
  
  ```shell
  curl -sL https://deb.nodesource.com/setup_18.x | sudo -E bash -
  sudo apt-get update
  sudo apt install nodejs
  node --version
  ```
### 8. Step8 - Create workspace folder and Clone your project from Github
  > 
  ```shell
   mkdir workspace
   cd workspace
   git clone https://github.com/piyushgargdev-01/short-url-nodejs
  ```
### 9. Step9 - Run your application
  ```shell
   npm install
   node server.js
  ```
### 10. Step10 - PM2 install

>PM2 is an advanced process manager for NodeJS applications that allows you quickly start, control, or stop your node processes. It runs as a daemon on the server and will make sure your app is available 24/7/365!
  ```shell
   sudo npm i pm2 -g
   pm2 start index
  # Other pm2 commands
   pm2 show app
   pm2 status
   pm2 restart app
   pm2 stop app
   pm2 logs (Show log stream)
   pm2 flush (Clear logs)
  ```
### 11. Step11 - nginx install and configure

>NGINX is open-source web server software used for reverse proxy, load balancing, and caching. It provides HTTPS server capabilities and is mainly designed for maximum performance and stability. It also functions as a proxy server for email communications protocols, such as IMAP, POP3, and SMTP
 
 ```shell
   sudo apt install nginx
   sudo vim /etc/nginx/sites-available/default
   ```
** if you have have multiple domain on save server, you add below configuration **
server {
    listen 80;
    server_name domain1.com www.domain1.com;

    location / {
        proxy_pass http://localhost:3000;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
    }
}

server {
    listen 80;
    server_name domain2.com www.domain2.com;

    location / {
        proxy_pass http://localhost:3002;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
    }
}

** Before restarting Nginx, check the syntax of your configuration files:**
 ```shell
   sudo nginx -t
   ```
** Afrer changing **
 ```shell
   sudo systemctl restart nginx
   ```


### 12. Step12 - SSL certificate - using nginx **
 ```shell
sudo apt-get install certbot python3-certbot-nginx
sudo certbot --nginx -d your_domain.com -d www.your_domain.com

 ```

#---------------------React App----------------------------

#Step 1
   
![image](https://github.com/alimhalinew/devops/assets/38875893/b11be264-a07a-4798-a990-628f78fb056c)
![image](https://github.com/alimhalinew/devops/assets/38875893/cbd3db78-d31b-4cde-a3ff-a00cd4b22c98)
![image](https://github.com/alimhalinew/devops/assets/38875893/95c7a681-91d4-412e-be86-ccc3d469e61f)
![image](https://github.com/alimhalinew/devops/assets/38875893/980d3184-c90e-4547-b203-87ea8fc546de)

Step2
![image](https://github.com/alimhalinew/devops/assets/38875893/75bca461-6a3a-4815-91bb-5de2aa0b50b6)












