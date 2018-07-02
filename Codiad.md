### Install ###
```
  sudo git clone https://github.com/Codiad/Codiad /var/www/html/codiad
  sudo touch /var/www/html/codiad/config.php
  sudo chown www-data:www-data -R /var/www/html/codiad
```

Open your installation with http://your-ip-adress/codiad and finish the installation.

### Config a new project ###
After finished the installation (create a html project)
```
  sudo mkdir /var/www/html
  sudo rm -rf /var/www/html/codiad/workspace/html
  sudo ln -s /var/www/html /var/www/html/codiad/workspace/html
  sudo chown www-data:www-data -R /var/www/html
```
### Source ###
  https://github.com/Codiad/Codiad/archive/v.2.6.6.zip