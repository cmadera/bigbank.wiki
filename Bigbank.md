## CentOS 7 ##
```
  yum install https://dl.fedoraproject.org/pub/epel/epel-release-latest-7.noarch.rpm
  yum install http://rpms.remirepo.net/enterprise/remi-release-7.rpm
  yum install -y yum-utils
```

One of the programs provided by yum-utils is yum-config-manager, which you can use to enable Remi repository as the default repository for installing different PHP versions as shown.

```  yum-config-manager --enable remi-php70```   [Install PHP 7.0]

If you want to install PHP 7.1 or PHP 7.2 on CentOS 7, just enable it as shown.

```  yum-config-manager --enable remi-php72```

Now install PHP 7 with all necessary modules with the command below.

```  yum install -y php php-mcrypt php-cli php-gd php-curl php-mysql php-ldap php-zip php-fileinfo

  systemctl start httpd.service```


## Bigbank ##
```
  cd /var/www/html

  git clone https://github.com/cmadera/bigbank.git

  git clone https://github.com/cmadera/monitor.git

  cp monitor/monitor.php .

  mv bigbank/home/ .

  mv bigbank/index.php .

  rm index.html

  rm -rf bigbank/
```