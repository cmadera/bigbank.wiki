## Servers config ##

### Initial setup ###
Remove erro on

`vi /etc/apt/sources.list`

Update and install sudo

`apt-get update && apt-get -y upgrade`

### Install Apache PHP  ###
`  apt-get install -y apache2 libapache2-mod-php5 php5 php5-curl`

### SSL Cert Installation ###
#### Debian ####
Add repository

`vi /etc/apt/sources.list`

`deb http://ftp.debian.org/debian jessie-backports main`

Update and install

`  apt-get update`

`  apt-get install python-certbot-apache -t jessie-backports`

`  certbot --apache -d bigbank.com.br`

#### CentOs ####

`  yum install epel-release  httpd mod_ssl python-certbot-apache`

`  certbot -i apache -a webroot -w /var/www/html -d bigbank.com.br`

### Add user ###
  apt-get install sudo

  adduser user

  passwd password

  sudo adduser $1 sudo


### Install MySQL ###
  apt-get update && sudo apt-get upgrade

  apt-get install mysql-server php5-mysql phpmyadmin mcrypt

  mysql_secure_installation

### Git ###
  sudo apt-get install git

### Source ###
  http://www.vivaolinux.com.br/dica/PHP-+-Apache-+-MySQL-no-Ubuntu-1204-Instalacao-rapida
  https://www.digitalocean.com/community/tutorials/how-to-install-linux-apache-mysql-php-lamp-stack-on-debian-8

## Server Monitor Installation (SRVMON) ##

### Download and copy to the server ###
  http://www.phpservermonitor.org/download/

* Unzip on: /var/www/html 

  tar xvzf phpservermon-3.1.1.tar.gz

* You may need that

  sudo apt-get install php5-curl

  sudo service apache2 restart

* Configurar o Timezone do PHP

  Usando o TimeZone de aqui: http://php.net/manual/en/timezones.america.php

  sudo nano /etc/php5/apache2/php.ini

  sudo service apache2 restart

* Criar o banco de dados no http://*.bigbank.com.br/phpmyadmin

### Config ###
* Criar usuário srvmon e dar acesso ao banco

* Seguir o passo a passo do http://*.bigbank.com.br/phpmyadmin

* Configurar o cron para que atualize o status dos servidores
  -- Incluir o update automático no cron
  crontab -e

  */10 * * * * root /usr/bin/php /var/www/html/srvmon/cron/status.cron.php

* Reiniciar o cron

  sudo service cron restart


