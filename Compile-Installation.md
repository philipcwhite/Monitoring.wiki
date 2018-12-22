## Application Compile/Install Notes

In later releases I plan on packaging this via Innosetup but for now you can install it raw following the steps below.

Windows application installation directories: 
* C:\Progra~1\monitoring\
* C:\Progra~1\monitoring\collect
* C:\Progra~1\monitoring\event
* C:\Progra~1\monitoring\website

MySQL/MariaDB SQL install script included.

If using Python (raw):  

I am currently writing the app on Python 3.7.1.  You must also install pymysql and pywin32.  pymysql is required for the database connection to MySQL/MariaDB.  pywin32 is required for running windows apps as a service.

* pip install pymysql
* pip install pywin32

sc create monitoringcollect displayname="Monitoring Collect Engine" binPath="python.exe C:\Progra~1\monitoring\collect\collect_service.py" type=own error=ignore start=auto

sc create monitoringevent displayname="Monitoring Event Engine" binPath="python.exe C:\Progra~1\monitoring\event\event_service.py" type=own error=ignore start=auto

sc create monitoringweb displayname="Monitoring Website" binPath="python.exe C:\Progra~1\monitoring\website\web_service.py" type=own error=ignore start=auto

For PyInstaller: 

* Compile: pyinstaller -F --hidden-import=win32timezone collect_service.py
* Install: C:\Progra~1\monitoring\collect\collect_service.exe install

* Compile: pyinstaller -F --hidden-import=win32timezone event_service.py
* Install: C:\Progra~1\monitoring\event\event_service.exe install

* Compile: pyinstaller -F --hidden-import=win32timezone web_service.py
* Install: C:\Progra~1\monitoring\web\web_service.exe install

## SQL Install
In HeidiSQL you can run the included monitoring.sql file.  You will also have to set up a default database user.  In our example we use test/test.  