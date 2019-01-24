## PHP 7.2 on CentOS 7 ##
```
yum update -y
yum install -y https://dl.fedoraproject.org/pub/epel/epel-release-latest-7.noarch.rpm
yum install -y http://rpms.remirepo.net/enterprise/remi-release-7.rpm
yum install -y yum-utils net-tools git
yum-config-manager --enable remi-php72
yum install -y php php-mcrypt php-cli php-gd php-curl php-mysql php-ldap php-zip php-fileinfo
systemctl start httpd.service
```

## Bigbank ##
```
cd /var/www/html
git clone https://github.com/cmadera/bigbank.git
git clone https://github.com/cmadera/monitor.git
cp monitor/monitor.php .
mv bigbank/home/ .
mv bigbank/index.php .
rm -rf bigbank/
```

## MySQL ##
Source: https://www.digitalocean.com/community/tutorials/how-to-install-mysql-on-centos-7
```
wget https://dev.mysql.com/get/mysql57-community-release-el7-9.noarch.rpm
rpm -ivh mysql57-community-release-el7-9.noarch.rpm
yum -y install mysql-server phpmyadmin
systemctl start mysqld
grep 'temporary password' /var/log/mysqld.log
mysql_secure_installation
mysqladmin -u root -p version
```

PHPMyAdmin
```
vi /etc/httpd/conf.d/phpMyAdmin.conf
<Directory /usr/share/phpMyAdmin/>
   AddDefaultCharset UTF-8

   <IfModule mod_authz_core.c>
     # Apache 2.4
     <RequireAny>
       #Require ip 127.0.0.1
       #Require ip ::1
       Require all granted
     </RequireAny>
   </IfModule>
   <IfModule !mod_authz_core.c>
     # Apache 2.2
     Order Deny,Allow
     Deny from All
     Allow from 127.0.0.1
     Allow from ::1
   </IfModule>
</Directory>
systemctl restart httpd.service
```
