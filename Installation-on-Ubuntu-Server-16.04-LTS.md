Installing on Linux server is a breeze. This installation guide is specifically for Ubuntu Server 16.04 LTS. But it should work for any recent Ubuntu or Debian based linux installation, make adjustments as needed. This guide is for using the MySQL database but you can use AD to store settings to but that is not in this guide.

  1. Install L.A.M.P. (Linux, Apache, MySQL & PHP)  

     * Install Apache2  
      `sudo apt-get install -y apache2`  
     * Install MySQL & configure when prompted (Don't forget your password!)   
      `sudo apt-get install -y mysql-server`  
     * Install PHP  
      `sudo apt-get install -y php5 libapache2-mod-php5`  

  2. Install Tomcat8 & Tomcat8 Tools  
     `sudo apt-get install -y tomcat8 tomcat8-docs tomcat8-examples tomcat8-admin` 
     * Edit tomcat permissions to use a browser to install war files, pwm in this case later on  
       `sudo vi \TOMCAT_HOME\conf\tomcat-users.xml`  
      Make your file look like the following, changing username and password. Used to login to gui, step 6.
         `<role rolename="manager-gui"/>`  
         `<role rolename="admin-gui"/>`  
         `<role rolename="manager-script"/>`  
         `<user username="username" password="password" roles="manager-gui,admin-gui,manager-script"/>`  
     
  3. Install PHPMyAdmin, Not required but helps manage MySQL with a browser gui  

     `sudo apt-get install -y phpmyadmin`  
      * In depth installation guide: https://goo.gl/Jb5fHW  

  4. Install openSSH to allow using sFTP  
      `sudo apt-get install -y openssh-server`  
      * Make a backup copy of config (just in case)
         `sudo cp /etc/ssh/sshd_config /etc/ssh/sshd_config.factory-defaults`  
      That's it, SSH should be working. You can use FileZilla with sFTP to copy or edit files  

  5. Use PHPMyAdmin to create the pwm dB and pwm user (grant all privilages)  

  6. Install PWM, I installed version 1.8, 1.7.1 is really old and I don't suggest it  
      * Download the latest version from https://github.com/pwm-project/pwm  
      * Go to http://server-ip:8080/manager/html in your browser and login when prompted  
      * Use the gui to install the pwm war file, if issues then use FileZilla to upload to the webapps folder  
          located at `/var/lib/tomcat8/webapps/` on my install  

  7. Setup Environmental Variables  
      * 
     


Still a work in progress.......
    