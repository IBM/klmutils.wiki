by default, Websphere is picking up the operating system language and settings and uses this as for the Java Virtual Machine environment. 
This may cause log files and wsadmin commands to be displayed in a different language than English, including date/time formating.

If desired, you may change the log and wsadmin cli language as shown below. This also influences the language of REST API calls. 


**change the Java Virtual Machine settings to use English language and US date / time format**

* open the Websphere Intergrated portal: https://a.b.c.d:9083/ibm/console
* login as wasadmin user
* select: Servers > WebSphere application servers > server1 
* from the right menu: > server infrastructure > Process definition > java virtual machine
* append in the textbox "Generic JVM arguments": 
> -Duser.language=en -Duser.region=US
* clock OK and save
* logout of WAS and restart the server

**example of German response messages** 
>  /opt/IBM/WebSphere/AppServer/bin/wsadmin_org.sh -username myKLMAdmin -password myPassword -lang jython -c "print AdminTask.tklmReplicationStatus()"

```
WASX7209I: Connected to process "server1" on node SKLMNode using SOAP connector;  The type of process is: UnManagedProcess

CTGKM2215I Die IBM Security Key Lifecycle Manager-Replikationstask ist aktiv. Role set to: MASTER
CTGKM2218I Die letzte abgeschlossene Replikation fand statt am/um 2020-11-12 11:34:04.0
CTGKM2217I Die nächste geplante Replikation läuft am/um 2021-01-05 16:20:39.0
```


**example of English / US response messages** 
>  /opt/IBM/WebSphere/AppServer/bin/wsadmin_org.sh -username myKLMAdmin -password myPassword -lang jython -c "print AdminTask.tklmReplicationStatus()"

```
WASX7209I: Connected to process "server1" on node SKLMNode using SOAP connector;  The type of process is: UnManagedProcess

CTGKM2215I IBM Security Key Lifecycle Manager Replication task is UP. Role set to: MASTER
CTGKM2218I The last completed replication took place at 2020-11-12 11:34:04.0
CTGKM2217I The next scheduled replication is due at 2021-01-05 16:43:48.0
```

**example of Frensch/ FR response messages** 
> -Duser.language=fr -Duser.region=FR

>  /opt/IBM/WebSphere/AppServer/bin/wsadmin_org.sh -username myKLMAdmin -password myPassword -lang jython -c "print AdminTask.tklmReplicationStatus()"

```
CTGKM2215I La tâche de réplication d'IBM Security Key Lifecycle Manager est LANCEE. Role set to: MASTER
CTGKM2218I La dernière réplication effectuée a eu lieu à la date/heure 2020-11-12 11:34:04.0
CTGKM2217I La prochaine réplication planifiée aura lieu à la date/heure 2021-01-05 16:53:21.0
```