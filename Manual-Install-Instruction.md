- [ ] Pre-Install Commands
	- [ ] Update and Upgrade Packages 
		- [ ] <code>apt-get update && apt-get upgrade</code> / <code>yum update && yum upgrade</code>
- [ ] Install Commands
	- [ ] Changing Default Port
		- [ ] Replace **PORTNUMBER** with whatever port you want, we recommend something above 48,000
		- [ ] <code>sed -i "0,/RE/s/.*Port .*/Port **PORTNUMBER**/g" /etc/ssh/sshd_config</code>
		- [ ] Now restart your ssh service
			- [ ] Debian Based Systems
				- [ ] <code>service ssh restart</code>
			- [ ] Centos
				- [ ] <code>service sshd restart</code>
	- [ ] Installing Dependencies
		- [ ] Debian Based Systems
			- [ ] <code>apt-get update</code>
			- [ ] <code>apt-get install wget make zlib1g-dev libssl-dev policycoreutils gcc -y</code>
		- [ ] Centos
			- [ ] <code>yum update</code>
			- [ ] <code>yum groupinstall ‘Development Tools’</code>
			- [ ] <code>yum install wget zlib zlib-devel openssl-devel libssh-devel -y</code>
	- [ ] Creating new Directories
		- [ ] <code>mkdir -p /usr/local/source/openssh</code>
		- [ ] <code>mkdir /var/log/ssh-honeypot</code>
	- [ ] Configuring new SSH services
		- [ ] Downloading OpenSSH
			- [ ] <code>wget -P /usr/local/source/openssh
ftp://ftp4.usa.openbsd.org/pub/OpenBSD/OpenSSH/portable/openssh-7.2p1.tar.gz</code>
			- [ ] <code>cd /usr/local/source/openssh</code>
			- [ ] <code>tar -xf /usr/local/source/openssh/openssh-7.2p1.tar.gz</code>
		- [ ] Copying Original Files 
			- [ ] <code>mv /usr/local/source/openssh/openssh-7.2p1/auth-passwd.c /usr/local/source/openssh/openssh-7.2p1/auth-passwd.c.orig</code>
			- [ ] <code>mv /usr/local/source/openssh/openssh-7.2p1/sshd.c /usr/local/source/openssh/openssh-7.2p1/sshd.c.orig</code>
			- [ ] <code>mv /usr/local/source/openssh/openssh-7.2p1/auth2-pubkey.c /usr/local/source/openssh/openssh-7.2p1/auth2-pubkey.c.orig</code>
		- [ ] Modifying SSH 
			 - [ ] Replace **STARTINGDIR** with the file path to the downloaded github files
			 - [ ] <code>cp **STARTINGDIR**/build/auth-passwd.c /usr/local/source/openssh/openssh-7.2p1/auth-passwd.c</code>
			 - [ ] <code>cp **STARTINGDIR**/build/sshd.c /usr/local/source/openssh/openssh-7.2p1/sshd.c</code>
			 - [ ] <code>cp **STARTINGDIR**/build/auth2-pubkey.c /usr/local/source/openssh}/openssh-7.2p1/auth2-pubkey.c>/code>
			 - [ ] <code>cd /usr/local/source/openssh/openssh-7.2p1</code>
			 - [ ] <code>./configure</code>
			 - [ ] <code>make</code>
			 - [ ] <code>make install</code>
			 - [ ] <code>cp sshd /usr/local/sbin/sshd-new</code>
			 - [ ] <code>chmod a+rx sshd /usr/local/sbin/sshd-new</code>
	- [ ] Configuring Ports with the new SSH service




