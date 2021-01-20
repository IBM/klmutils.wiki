## general info about wsadmin.sh

The IBM GKLM Websphere (traditional, Liberty only in the containerized version) comes with the commandline tool wsadmin.sh to perform actions in the commandline. The examples apply to the distributed version for Linux platforms. 

**Note:** when passing commands with -c then the string must be double quoted

For some commands, the wrapper script raises errors when passing all parameters to the script wsadmin_org.sh, e.g. when using the -c parameter to execute commands inline. e.g.
> bash: -c: line 0: syntax error near unexpected token `('


## query GKLM version
> /opt/IBM/WebSphere/AppServer/bin/wsadmin.sh -username myKLMAdmin -password myPassword -lang jython -c '"print AdminTask.tklmVersionInfo()" '
```
WASX7209I: Connected to process "server1" on node SKLMNode using SOAP connector;  The type of process is: UnManagedProcess
CTGKM0001I Command succeeded.

IBM Security Key Lifecycle Manager Version = 4.0.0.3
IBM Security Key Lifecycle Manager Build Level = 202101080146
WebSphere Application Server Version = 9.0.5.0
DB2 Version = 11.1.4.4
Java Version = JRE 1.8.0_211 IBM J9 VM 2.9
Operating System Version = Linux:3.10.0-1127.el7.x86_64:amd64
```


## query replication status

minimum RBAC assignment:
* Group: klmGUICLIAccessGroup
* Roles: klmView, suppressmonitor, klmBackup, ONESECURE (minimum one device group)

>/opt/IBM/WebSphere/AppServer/bin/wsadmin.sh -username myKLMAdmin -password myPassword -lang jython -c '"print AdminTask.tklmReplicationStatus()"'

```
WASX7209I: Connected to process "server1" on node SKLMNode using SOAP connector;  The type of process is: UnManagedProcess

CTGKM2215I IBM Security Key Lifecycle Manager Replication task is UP. Role set to: MASTER
CTGKM2218I The last completed replication took place at 2020-11-12 11:34:04.0
CTGKM2217I The next scheduled replication is due at 2021-01-05 13:21:03.0
```


## query if a backup must be taken

minimum RBAC assignment:
* Group: klmGUICLIAccessGroup
* Roles: klmView, suppressmonitor, ONESECURE (one device group)

example 1: backup must be taken (see response message: CTGKM1305I)
> /opt/IBM/WebSphere/AppServer/bin/wsadmin.sh -username myKLMAdmin -password myPassword -lang jython -c '"print AdminTask.tklmBackupIsNeeded()"'
```
WASX7209I: Connected to process "server1" on node SKLMNode using SOAP connector;  The type of process is: UnManagedProcess
CTGKM0001I Command succeeded.
CTGKM1305I Cryptographic objects were added or modified since the last backup, or no previous backups exist. Create a backup.
```


example 2: new backup must NOT be taken (see response message: CTGKM1305I)
> /opt/IBM/WebSphere/AppServer/bin/wsadmin.sh -username myKLMAdmin -password myPassword -lang jython -c '"print AdminTask.tklmBackupIsNeeded()"'
```
WASX7209I: Connected to process "server1" on node SKLMNode using SOAP connector;  The type of process is: UnManagedProcess
CTGKM0001I Command succeeded.
CTGKM1304I All keys and certificates have been backed up.
```
**NOTE: the following actions / functions will evaluate the check to either true or false (CTGKM1305I  / CTGKM1304I) after new objects have been added to GKLM** 
* manual backup: false = CTGKM1304I  
* manual triggered full replication: false = CTGKM1304I  
* scheduled full replication: false = CTGKM1304I  
* incremental replication: true = CTGKM1305I, backup is needed

## run check in a loop
```
while [ true ]; do echo; date; /opt/IBM/WebSphere/AppServer/bin/wsadmin.sh -username myKLMAdmin -password myPassword \ 
-lang jython -c '"print AdminTask.tklmBackupIsNeeded()"'; sleep 300; done
```

