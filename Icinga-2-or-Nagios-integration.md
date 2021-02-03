The following steps describe exemplarily the installation and configuration of the check_klm.sh script for integration with Icinga or Nagios, based on the NRPE plugin. The steps below cover the client configuration. 

## Install the Nagios NRPE packages


**Offline installation:**
```
yum install -y epel-release-latest-7.noarch.rpm
yum install -y nagios-common-4.4.5-7.el7.x86_64.rpm
yum install -y nrpe-4.0.3-2.el7.x86_64.rpm
yum install -y nagios-plugins-nrpe-4.0.3-2.el7.x86_64.rpm
```

**Online install from yum repository**
```
yum install -y epel-release 
or
yum install -y https://dl.fedoraproject.org/pub/epel/epel-release-latest-7.noarch.rpm

yum install -y nagios-common
yum install -y nrpe
yum install -y nagios-plugins-nrpe
```

After installing the packages above, there are already users nrpe and nagios created: 
```
grep -e nagios -e nrpe /etc/passwd
nagios:x:988:982::/var/spool/nagios:/sbin/nologin
nrpe:x:987:981:NRPE user for the NRPE service:/var/run/nrpe:/sbin/nologin
```

**Verify the version installed NRPE package:**

> nrpe -V

```
NRPE - Nagios Remote Plugin Executor
Version: 4.0.3
```



## Integrate the check_klm script into the NRPE plugin

**Allow NRPE on Firewall**

```
firewall-cmd --add-service=nrpe --permanent
firewall-cmd --reload
```

**Start and enable NRPE to run on system boot**
```
systemctl start nrpe
systemctl enable nrpe
```

**Copy the check_klm.sh script and KLM_vXX.def file to the Nagios Plugin directory**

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

**Add the command which the Nagios or Icinga server should be allowed to execute**
> vi /etc/nagios/nrpe.cfg
```
command[check_klm_all]=/usr/lib64/nagios/plugins/check_klm.sh -a
command[check_klm_pid]=/usr/lib64/nagios/plugins/check_klm.sh -p
command[check_klm_backup_needed]=/usr/lib64/nagios/plugins/check_klm.sh -b
command[check_klm_filesystems]=/usr/lib64/nagios/plugins/check_klm.sh -f
command[check_klm_ports]=/usr/lib64/nagios/plugins/check_klm.sh -l
```

**Modify the sudoers file**
> visudo
```
nrpe    ALL= /usr/lib64/nagios/plugins/check_klm.sh, NOPASSWD: /usr/lib64/nagios/plugins/check_klm.sh
```

> systemctl restart nrpe

**Verify that the NRPE plugin can execute the desired check_klm option on localhost**

*As root user*
> /usr/lib64/nagios/plugins/check_nrpe -H 127.0.0.1 -t 60 -c check_klm_all

*As nrpe user*

The result should be identical, otherwise there are permission issues, e.g. for lsof as non-root user or permissions on wsadmin.sh

> sudo su - nrpe -c '/usr/lib64/nagios/plugins/check_nrpe -H 127.0.0.1 -t 60 -c check_klm_all'
```
utility name:                 /usr/lib64/nagios/plugins/check_klm.sh
utility version:              0.58
checking agains KLM version:  40
using config file:            klm_v40.def

OK       check_api_status     API endpoint /SKLM/rest/v1/health reported good state: "overall": true
OK       check_filesystems    filesystem /opt/IBM/WebSphere has more than 4 GB free space: 6 GB
OK       check_filesystems    filesystem /tmp has more than 4 GB free space: 14 GB
OK       check_filesystems    filesystem /home/sklmdb40 has more than 4 GB free space: 11 GB
OK       check_ports          Websphere HTTPS port 9083 OK
OK       check_ports          GKLM SSL port 1441 OK
OK       check_ports          GKLM IPP port 3801 OK
OK       check_ports          GKLM KMIP port 5696 OK
OK       check_ports          GKLM HTTPS GUI port 9443 OK
OK       check_ports          DB2 default port 50060 OK
OK       check_ports          Replication port 2222 (role clone OK
OK       check_processes      WebSphere Application server PID: 20433
OK       check_processes      DB2 database watchdog PID: 1836
OK       check_isBackupNeeded CTGKM1304I All keys and certificates have been backed up.
OK       main                 highest returncode
```

