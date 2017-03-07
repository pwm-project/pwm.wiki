Installing on Linux server is a breeze. This installation guide is specifically for Ubuntu Server 16.04 LTS. But it should work for any recent Ubuntu or Debian based linux installation, make adjustments as needed. This guide is for using the MySQL database but you can use AD to store settings to but that is not in this guide.

  1. Install L.A.M.P. (Linux, Apache, MySQL & PHP)  

     Install Apache2  
      `sudo apt-get install -y apache2`  
     Install MySQL & configure when prompted (Don't forget your password!)   
      `sudo apt-get install -y mysql-server`  
     Install PHP  
      `sudo apt-get install -y php5 libapache2-mod-php5`  

  2. Install Tomcat8 & Tomcat8 Tools  
     `sudo apt-get install -y tomcat8 tomcat8-docs tomcat8-examples tomcat8-admin`  
     
  3. Install PHPMyAdmin, Not required but helps  

     `sudo apt-get install -y phpmyadmin`  
       In depth installation guide: https://goo.gl/Jb5fHW  

  4. Use PHPMyAdmin to create the pwm dB and pwm user (grant all privilages)  

  5. Install PWM, I installed version 1.8, 1.7.1 is really old and I don't suggest it  
     * Download the latest version from https://github.com/pwm-project/pwm  


Still a work in progress.......
    