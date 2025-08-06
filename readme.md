# DNS-Driven WordPress

## Introduction:

WP-DNS is a cloud-based WordPress hosting solution that demonstrates how to seamlessly integrate a WordPress application with Amazon Route 53 for domain name resolution. In this project, a WordPress website is hosted on an Amazon EC2 instance, and a custom domain is mapped to the server using Route 53, ensuring easy access through a user-friendly URL.


## Architecture:

![img](./img/WP-R53.drawio.png)


## Prerequisites:

- Registered Domain Name.

- AWS free tier account.

- Security group.


## Step-by-step guide:

Step-1:

First launch one EC2 instance named "Wordpress"

![img](./img/instance.png)

Step-2:

ssh server and perform certain operations using following commands:-

- yum update -y

- yum install https mariadb105-server php -y

- systemctl start httpd mariadb php-fpm

- systemctl enable httpd mariadb php-fpm

- cd /var/www/html/

- sudo wget https://wordpress.org/latest.tar.gz

- tar -xvzf "filename"

- yum install php8.4-mysqlnd.x86_64

After this check your application by running public ip of your server.

![img](./img/trial%20wp.png)


Step-3:

create database named "wordpress"

then click on lets go button and enter the details asked

Before submitting the details grant permissions to wordpress directory as "chmod -R 777 wordpress"

![img](./img/enter%20details.png)

Step-4:

Run the installation and again fill the details and then login in wordpress app

![img](./img/wp%20home%20page.png)

Our application is ready,now we need to mapp it with domain name.

Step-5:

Go to route 53 service.Create their hosted zone.

![img](./img/create%20hosted%20zone.png)
Their will be two default records created after creating hosted zone.  

Step-6:

Then create record as follows:

![img](./img/create%20record.png)

In value you have to add the public ip your application server.

Now in hostinger or any other domain name seller page you have to change the name servers as they need to know here the traffic should be directed.

![img](./img/Screenshot%202025-07-14%20165952.png)

After changing name servers it will take some time about 4-5mins to make record of that.

Step-7:

Now go to your server side and open httpd.conf file to make one change.

As our wordpress has seperate directory we have to make default path as "/var/www/htnml/wordpress"

Step-8:

Finally check by searching domain name on browser your wordpress application has been mapped.

![img](./img/final%20output.png)

## Summary:

WP-DNS Connect demonstrates how to deploy a WordPress application on AWS and map it to a custom domain using Amazon Route 53. This project walks through the entire process — from launching an EC2 instance and installing WordPress, to configuring DNS records in Route 53 for seamless access via a friendly domain name.

By completing this project, you gain hands-on experience with:

Hosting dynamic applications using EC2

Managing domain names with Route 53

Setting up security and storage using AWS tools

Understanding real-world web architecture and cloud integration


