# OwnCloud

This Lab consists of the steps required to set up Own Cloud in Cent OS 7.0.

# Installing OwnCloud
OwnCloud is a web suite that provides a cloud storage over the network, where data can be uploaded via web browser or using software client. Data will be stored on the server and can be downloaded or accessed any time with browser or desktop client or smartphone app.

## Prerequisites:
You need to install PHP, Apache web server and MySQL server on CentOS 7.
MariaDB is a community-developed fork of the MySQL relational database management system intended to remain free under the GNU GPL.
1.Use the following command to install php, mariadb in your Server.

yum install httpd php php-mysql mariadb-server mariadb sqlite php-dom php-mbstring php-gd php-pdo wget

![](https://github.com/SewmiGitHub/Images/blob/master/Owncloud/1.JPG)

2.Set SELinux to allow OwnCloud to write the data using the following command.

setsebool -P httpd_unified 1

![](https://github.com/SewmiGitHub/Images/blob/master/Owncloud/2.JPG)

3.Use the following commands to allow apache in firewall.

firewall-cmd --permanent --zone=public --add-service=http

firewall-cmd --permanent --zone=public --add-service=https

firewall-cmd --reload

![](https://github.com/SewmiGitHub/Images/blob/master/Owncloud/3.JPG)

![](https://github.com/SewmiGitHub/Images/blob/master/Owncloud/4.JPG)

4.Start Apache and MariaDB.

systemctl start httpd.service

systemctl start mariadb.service

![](https://github.com/SewmiGitHub/Images/blob/master/Owncloud/5.JPG)

5.You need to Auto start the services at system start-up.

systemctl enable httpd.service

systemctl enable mariadb.service

![](https://github.com/SewmiGitHub/Images/blob/master/Owncloud/6.JPG)

![](https://github.com/SewmiGitHub/Images/blob/master/Owncloud/7.JPG)

## Downloading and Setting up OwnCloud:
1.Use the following command to download OwnCloud.

wget https://download.owncloud.org/community/owncloud-7.0.0.tar.bz2

![](https://github.com/SewmiGitHub/Images/blob/master/Owncloud/8.JPG)

2.Extract the downloaded archive.

tar -jxvf owncloud-7.0.0.tar.bz2 -C /var/www/html/

![](https://github.com/SewmiGitHub/Images/blob/master/Owncloud/9.JPG)

3.You need to allow the web server to read and write the files on cloud directory using the following command.

chown -R apache.apache /var/www/html/owncloud/

![](https://github.com/SewmiGitHub/Images/blob/master/Owncloud/10.JPG)

## Create the Database:
1.To start MariaDB, execute the following commands:

service mysqld restart

systemctl start mariadb.service

To autostart MariaDB, execute the following command:

systemctl enable mariadb.service

2.After you started MariaDB (do this only once), execute the following command:

/usr/bin/mysql_secure_installation


Provide the following response to the step in the installation process.
•	Enter current password for root (enter for none): - Simply just enter because no password is set.
•	Set root password? [Y/n]:- Type Y and Enter for setting up the root password.
•	New password: - Type new password and Enter.
•	Re-enter new password: - Re-Type new password and Enter.
•	Remove anonymous users? [Y/n]:- Type Y to Remove anonymous user and press Enter.
•	Disallow root login remotely? [Y/n]:- Type Y to disable root login remotely and press Enter.
•	Remove test database and access to it? [Y/n]:- Type Y to remove test database and press Enter.
•	Reload privilege tables now? [Y/n] :- Type Y to save the changes and press Enter

![](https://github.com/SewmiGitHub/Images/blob/master/Owncloud/21.JPG)

![](https://github.com/SewmiGitHub/Images/blob/master/Owncloud/11.JPG)

![](https://github.com/SewmiGitHub/Images/blob/master/Owncloud/12.JPG)

3.Login to MySQL server using the following command.

mysql -u root –p

![](https://github.com/SewmiGitHub/Images/blob/master/Owncloud/13.JPG)

4.Create database called “clouddb” using the following command.

create database clouddb;

![](https://github.com/SewmiGitHub/Images/blob/master/Owncloud/14.JPG)

5.Allow “clouddbuser” to access the “clouddb” database on localhost with predefined password.

grant all on clouddb.* to 'clouddbuser'@'localhost' identified by 'password';

![](https://github.com/SewmiGitHub/Images/blob/master/Owncloud/15.JPG)

## Configuring the Apache server:
1.Create an external config file instead of modifying main file using the following command.

vi /etc/httpd/conf.d/owncloud.conf

![](https://github.com/SewmiGitHub/Images/blob/master/Owncloud/16.JPG)

2.Add the following lines of code to the file.
<IfModule mod_alias.c>
Alias /owncloud /var/www/html/owncloud
</IfModule>
<Directory “/var/www/html/owncloud”>
Options Indexes FollowSymLinks
AllowOverride All
Order allow,deny
allow from all
</Directory>

![](https://github.com/SewmiGitHub/Images/blob/master/Owncloud/17.JPG)

3.Restart all services related to Apache server.

systemctl restart httpd.service

![](https://github.com/SewmiGitHub/Images/blob/master/Owncloud/19.JPG)

## Configuring ownCloud:
1.Open up web browser, point a URL to http://your-ip-address/owncloud ( http://Your-custom-domain). Browser will automatically take you to ownCloud setup page where it must be configured before going to live.

![](https://github.com/SewmiGitHub/Images/blob/master/Owncloud/22.JPG)

2.Enter admin user name, password, and data folder location and database details. You can choose any one of the database from SQLite or MySQL. If you choose SQLite database, you do not require to enter database details. Whereas MySQL database requires database user, password and data base name.

![](https://github.com/SewmiGitHub/Images/blob/master/Owncloud/23.JPG)

![](https://github.com/SewmiGitHub/Images/blob/master/Owncloud/24.JPG)

3.Home page will look like this, you can start uploading the contents using upload button.

![](https://github.com/SewmiGitHub/Images/blob/master/Owncloud/25.JPG)
