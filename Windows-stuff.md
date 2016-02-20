TODO:
change domain admin password (for domain controller and for FTP server)
change local administrator password
update the pc
disable all ICMP6 and IPV6 firewall rules
edit default domain policy GPO for all authenticated users that audits events (after 2 login attempts lockout accounts, need to be enabled again by me, log all logins on the server)
create user account and administrator account with different names, none with domain privs.
disable domain admin account




disable local admin account:
net user administrator /active:no

create rule for firewall (change name, action, protocol, and port, accordingly):
netsh advfirewall firewall add rule name="Open Port 80" dir=in action=allow protocol=TCP localport=80

change language to english:
intlcfg.exe -all 