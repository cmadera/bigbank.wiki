# Config SSH jail

## Config SSH jail for SFTP in
	
`vi /etc/ssh/sshd_config`

	Subsystem sftp internal-sftp
	Match	Group	sftponly
		ChrootDirectory	%h								`
		#ForceCommand	/usr/lib/openssh/sftp-server
		#AllowTcpForwarding	no


## Create the group who will be jailed

	groupadd sftponly

## Users
### Create
	useradd	<user>
	passwd <password>
	usermod	-aG sftponly <user>

### Block user access via ssh

	usermod	<user> -s /bin/false

## Folder
### User HOME must be ROOT

	chown	root:root	<root_access_folder>

### Must be root/root

	chmod	755	-R	<root_access_folder>

## Give access to each user to each folder

	chown	<usuario>:sftponly	<sub_folder>/

	chmod	775	<sub_folder>/

## Then, change user HOME

	usermod	-d <path>	<user>
