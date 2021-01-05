

The IBM GKLM traditional (non-liberty) Websphere comes with the commandline tool wsadmin.sh to perform actions in the commandline. 
The examples apply to the distributed version for Linux platforms. 

The GKLM application replaced the original wsadmin.sh script with a wrapper script to set some customized parameters. 

>  /opt/IBM/WebSphere/AppServer/bin/wsadmin.sh 

calls 

>/opt/IBM/WebSphere/AppServer/bin/wsadmin_org.sh


For some commands, the wrapper script raises errors when passing all parameters to the script wsadmin_org.sh, e.g. when using the -c parameter to execute commands inline. e.g.
> bash: -c: line 0: syntax error near unexpected token `('


**query GKLM version**
> /opt/IBM/WebSphere/AppServer/bin/wsadmin_org.sh -username myKLMAdmin -password myPassword -lang jython -c "print AdminTask.tklmVersionInfo()" 
```
WASX7209I: Connected to process "server1" on node SKLMNode using SOAP connector;  The type of process is: UnManagedProcess
CTGKM0001I Command succeeded.

IBM Security Key Lifecycle Manager Version = 4.0.0.2
IBM Security Key Lifecycle Manager Build Level = 202007180150
WebSphere Application Server Version = 9.0.5.0
DB2 Version = 11.1.4.4
Java Version = JRE 1.8.0_211 IBM J9 VM 2.9
Operating System Version = Linux:3.10.0-1127.el7.x86_64:amd64
```



**query replication status**
>/opt/IBM/WebSphere/AppServer/bin/wsadmin_org.sh -username myKLMAdmin -password myPassword -lang jython -c "print AdminTask.tklmReplicationStatus()"

```
WASX7209I: Connected to process "server1" on node SKLMNode using SOAP connector;  The type of process is: UnManagedProcess

CTGKM2215I IBM Security Key Lifecycle Manager Replication task is UP. Role set to: MASTER
CTGKM2218I The last completed replication took place at 2020-11-12 11:34:04.0
CTGKM2217I The next scheduled replication is due at 2021-01-05 13:21:03.0
```