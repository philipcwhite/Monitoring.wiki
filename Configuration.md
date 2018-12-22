## Server Configuration

Server configuration is still a work in progress.  The Collector and the Event Engine can be configured via their settings.cfg files which are identical at this point although they will be modified a bit at some point in the future.

* availability_check:300 <- This is the check for when to alert when an agent stops reporting.
* availability_severity:1 <- This is the criticality of the availability alert.  1-Critical, 2-Major, 3-Warning, 4-Informational
* database:monitoring <- This is the database that you will be connecting to.
* dbhost:localhost <- This is the host of the database
* dbpassword:test <- Database password
* dbuser:test <- Database user
* mailactive:0 <- should mail be sent on alerts (0-No, 1-Yes)
* mailadmin:philip.c.white@monitoring <- Default mail account (change this)
* mailserver:localhost <- This is the mail relay that mail is sent through
* mon_port:8888 <- This is the port that the collector listens on.
* secure:1 <- Use SSL (SSL == 1, Non-SSL == 0)
* mon_server:10.211.55.17 -> This is your server address.  While 0.0.0.0 will work for listening, it requires an IP for shutting down the service since it does an internal send to itself to kill the process.

The webserver is currently configured internally in the Python code files (wserver.py).
```Python
class app_vars:
    # Server paths
    app_path = 'C:\\Progra~1\\monitoring\\website\\'
    app_login = '/login'

    # Server configuration
    server_name = 'wServer 0.01b'
    server_ip = '0.0.0.0'
    server_port = 80
    session_expire = 3600

    # SSL settings
    ssl_enabled = False
    cert_key = 'localhost.pem'
    cert_name = 'localhost.crt'
    cert_path = 'C:\\Progra~1\\monitoring\\website\\'

    # Service shutdown settings
    stop_ip = '127.0.0.1'
    stop_loop = False```

## Creating a default web user
In the website directory there is a python script to create a user named create_default_user.py.  By running this you will create a default user named admin with password test.


## Agent Configuration

The agent is also maintained by a settings.cfg file.

* server:10.211.55.17 -> Set monitoring server address 
* port:8888 -> Set monitoring server connection port
* secure:1 -> Enable SSL/TLS 1.2 (SSL == 1, Non-SSL == 0)
* log:0 -> Turn on logging (Not yet fully coded)
* services:Spooler,LanmanServer -> Set services to be monitored (comma seperated list)
