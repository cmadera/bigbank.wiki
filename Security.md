Config SSH jail for SFTP in
	
`vi /etc/ssh/sshd_config`

	Subsystem sftp internal-sftp
	Match	Group	sftponly
		ChrootDirectory	%h								`
		#ForceCommand	/usr/lib/openssh/sftp-server
		#AllowTcpForwarding	no


Create the group who will be jailed

	groupadd sftponly

Create users

	useradd	<user>
	passwd <password>
	usermod	-aG sftponly <user>

Block access via ssh

	usermod	<user> -s /bin/false

Access control folder user HOME do usuário must be ROOT

	chown	root:root	<root_access_folder>

**	Must be	root/root

	chmod	755	-R	<root_access_folder>

**	Give access to each user to each folder

	chown	<usuario>:sftponly	<sub_pasta>/

	chmod	775	<sub_pasta>/

Change user home

	usermod	-d <path>	<user>
