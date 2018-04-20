Config SSH jail for SFTP in
	
`vi /etc/ssh/sshd_config`

`Subsystem sftp internal-sftp`
`Match	Group	sftponly`
	`ChrootDirectory	%h								`
	`#ForceCommand	/usr/lib/openssh/sftp-server`
	`#AllowTcpForwarding	no`

Create the group who will be jailed
`groupadd sftponly`

Create users
`useradd	<user>`
`passwd <password>`
`usermod	-aG sftponly <user>`

Block access via ssh
`usermod	<user> -s /bin/false`

Controle	de	permissão	de	acesso	a	pasta	HOME	do	usuário	deve	
ser	ROOT
chown	root:root	<pasta_que_sera_a_root_de_acesso>
**	Tem	que	ser	root/root
chmod	755	-R	<pasta_que_sera_a_root_de_acesso>
**	Tem	que	ser	755	na	pasta	anterior	a	que	o	usuario	pode	escrever
chown	<usuario>:sftponly	<sub_pasta>/
chmod	775	<sub_pasta>/
Alterar	a	home	do	usuario	
usermod	-d	<caminho>		<usuario>