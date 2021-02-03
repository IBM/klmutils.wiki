## install the Nagios NRPE packages


**offline installation:**
```
yum install -y epel-release-latest-7.noarch.rpm
yum install -y nagios-common-4.4.5-7.el7.x86_64.rpm
yum install -y nrpe-4.0.3-2.el7.x86_64.rpm
yum -y install nagios-plugins-2.3.3-2.el7.x86_64.rpm
```

**online install from yum repository**
```
yum install -y epel-release 
or
yum install -y https://dl.fedoraproject.org/pub/epel/epel-release-latest-7.noarch.rpm
yum install -y nagios-common
yum install -y nrpe
yum install -y nagios-plugins
```

After installing the packages above, there are already users nrpe and nagios created: 
```
grep -e nagios -e nrpe /etc/passwd
nagios:x:988:982::/var/spool/nagios:/sbin/nologin
nrpe:x:987:981:NRPE user for the NRPE service:/var/run/nrpe:/sbin/nologin
```

**verify the version installed NRPE package:**
nrpe -V



**Allow NRPE on Firewall**

```
firewall-cmd --add-service=nrpe --permanent
firewall-cmd --reload
```

**Start and Enable NRPE to run on system boot**
```
systemctl start nrpe
systemctl enable nrpe
```

**copy check_klm.sh script and KLM_vXX.def file to Nagios Plugin dir**
```
chmod +x /usr/lib64/nagios/plugins/*klm*
ls -l /usr/lib64/nagios/plugins | grep klm

-rwxr-xr-x. 1 root root 20029 Feb  3 09:54 check_klm.sh
-rwxr-xr-x. 1 root root   349 Feb  3 09:54 klm_v31.def
-rwxr-xr-x. 1 root root   422 Feb  3 09:54 klm_v40.def
-rwxr-xr-x. 1 root root   351 Feb  3 09:54 klm_v41.def
```

**Configure NRPE Agent**

> vi /etc/nagios/nrpe.cfg
```
nrpe_group=nrpe
allowed_hosts=127.0.0.1, Icinga2_Master_server_IP
command_prefix=/usr/bin/sudo
command_timeout=60
dont_blame_nrpe=1   # Values: 0=do not allow arguments, 1=allow command arguments
```

> systemctl restart nrpe



to be continued later ... safing current state ;-)