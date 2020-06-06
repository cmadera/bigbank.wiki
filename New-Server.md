### Rename Debian Hostname
```
vi /etc/hosts
vi /etc/hostname
```

### Add user
```
adduser user
vi /etc/sudoers
user ALL=(ALL) NOPASSWD: ALL
```

### No root login
```
vi /etc/ssh/sshd_config
PermitRootLogin no
/etc/init.d/ssh restart
```


