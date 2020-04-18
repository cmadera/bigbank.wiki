### Rename Debian Hostname
```
vi /etc/hosts
vi /etc/hostname
```

### Install sudo
```
apt-get update
apt install sudo
```

### Add user
```
adduser x
vi /etc/sudoers
```

### No root login
```
vi /etc/ssh/sshd_config
PermitRootLogin no
/etc/init.d/ssh restart
```


