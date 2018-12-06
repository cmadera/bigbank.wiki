### Install Ubuntu ###
```
  sudo git clone https://github.com/Codiad/Codiad /var/www/html/codiad
  sudo touch /var/www/html/codiad/config.php
  sudo chown www-data:www-data -R /var/www/html/codiad
```
### Install CentOS 7 ###
```
  yum install -y php-mbstring
  service httpd restart
  git clone https://github.com/Codiad/Codiad /var/www/html/codiad
  touch /var/www/html/codiad/config.php
  chown apache:apache -R /var/www/html/codiad
  chcon -t httpd_sys_rw_content_t /var/www/html/codiad/data/
  chcon -t httpd_sys_rw_content_t /var/www/html/codiad/plugins/
  chcon -t httpd_sys_rw_content_t /var/www/html/codiad/themes/
  chcon -t httpd_sys_rw_content_t /var/www/html/codiad/workspace/
  chcon -t httpd_sys_rw_content_t /var/www/html/codiad/config.php
```

Open your installation with http://your-ip-adress/codiad and finish the installation.

### Config a new project ###
After finished the installation (create a html project)
```
  sudo rm -rf /var/www/html/codiad/workspace/html
  sudo ln -s /var/www/html /var/www/html/codiad/workspace/html
  sudo chown www-data:www-data -R /var/www/html

  # CentOS
  chcon -t httpd_sys_rw_content_t /var/www/html
```
### Source ###
  https://github.com/Codiad/Codiad/archive/v.2.6.6.zip
