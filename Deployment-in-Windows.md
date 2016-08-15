#Development in Windows 
### Step 1: Install packages

The first thing we need to do is to install all the software packages that are going to need during the rest of the installation and deployment process. Type the following commands to do so:

####Setting up Python in Windows

1. Visit the official  [ Python download page](https://www.python.org/downloads/) and grab the Windows installer. Choose the 32-bit version. A 64-bit version is available, but there are compatibility issues with some modules you may want to install later.

2. Run the installer and accept all the default settings, including the "Add python.exe to path" directory it creates.
poner imagen de Add python.exe to path

![Image of TrixDiscover](https://github.com/BlueStudent/trixdiscovercms/blob/73a02b6fd7bdc2bd565d8fc9fee3d6a886b80820/docs/images/browser/python-install.png)


3. Sometimes the path is not well, set the system’s PATH variable to include directories that include Python components and packages we’ll add later. To do this:

   * Open the Control Panel 
   * In the Control Panel, search for and open System.
   * In the dialog box, select Advanced System Settings.
   * In the next dialog, select Environment Variables.
   * In the User Variables section, edit the PATH statement to include this (if there is no PATH variable, click NEW to create one):

```
C:\Python27;C:\Python27\Lib\site-packages\;C:\Python27\Scripts\;

```
4. Now, you can open a command prompt (Charms Bar | Search | cmd) and type:
```
C:\> python
```
5. That will load the Python interpreter:
```
Python 2.7.12 (v2.7.12:d33e0cf91556, Jun 27 2016, 15:19:22) [MSC v.1500 32 bit (Intel)] on win32
Type "help", "copyright", "credits" or "license" for more information.
>>>
```
Because of the settings you included in your PATH variable, you can now run this interpreter — and, more important, a script — from any directory on your system.

writes  `exit()` plus Return to exit the interpreter and get back to a C: prompt.

####Install Django 
[Pip](https://pypi.python.org/pypi/pip) is another package installer that improves on setuptools. Having pip and setuptools will cover most of your installation needs, so go ahead and add pip. Now that you’ve installed setuptools, you can add pip by typing the following at any Windows command prompt (not in the Python interpreter):
```
sudo easy_install pip 
```
Creating the virtual environment
`virtualenv env`
Activate the virtual environment
`env\Scripts\activate`
Install django
`pip install django==1.9.8` 

####Install psycopg2 
Need to install Psycopg is a PostgreSQL adapter for the Python programming language. It is a wrapper for the libpq. 
```
pip install psycopg2
```

### Step 2: Clone repository
The Django CMS project code is allocated in a GitHub repository, fortunately, to get this code you only need to type a couple of commands:

```
mkdir GitHub
cd GitHub
git clone https://github.com/BlueStudent/trixdiscovercms.git 
```
Once you have downloaded the project code, follow the instructions of the next step to create the PostgreSQL database.

### Step 3: Backup the project data
Let's create a copy of the Django CMS database that we are importing, the one in the production server. So, we need to create a connection to the server via SSH, then access to the PostgreSQL session, and finally create the backup of the database.

| Credentials   |                | 
| ------------- |:--------------:| 
| Username      | trixdiscover   | 
| Password      | trixdiscover   | 
| Name DB       | trixdiscovercms|

To do this we must first download putty.exe
We run and ask where we want to connect  host name: root@www.trixdiscover.com and port: 22 we click on connect. 

![Image of PuTTy](https://github.com/BlueStudent/trixdiscovercms/blob/master/docs/images/browser/putty.png)

Enter the password: trixdiscover and once inside we write the following commands.
```
su - postgres
pg_dump trixdiscovercms > backup.sql
exit
```
The backup file is stored in the /var/lib/postgresql/ directory. You need this location to copy the backup file you have created in your local machine or new server in the following step.

###Step 4: Get the backup file 
Now, you need to dowload the backup file. To download the file installed [WinSCP](https://winscp.net/eng/download.php)

The host root@www.trixdiscover.com , the port: 22 and the password: trixdiscover.
Enter trixDiscover/backup select the last backup, give download :+1:  and select the route.

![Image of TrixDiscover](https://github.com/BlueStudent/trixdiscovercms/blob/master/docs/images/browser/WinSCP.png)


### Step 5: Create PostgreSQL database
At this step, you already have installed PostgreSQL in your computer, so you only need to create the database and the credentials to access to the manager. Given that the Django CMS project is already configured to work with PostgreSQL, you need to consider the following specific credentials:

| Credentials   |                | 
| ------------- |:--------------:| 
| Username      | trixdiscover   | 
| Password      | trixdiscover   | 
| Name DB       | trixdiscovercms|

```
psql
CREATE USER trixdiscover WITH PASSWORD 'trixdiscover';
CREATE DATABASE trixdiscovercms;
GRANT ALL PRIVILEGES ON DATABASE trixdiscovercms TO trixdiscover;
```
### Step 6: Restore backup database
To restore the database is necessary that you start with credentials spql trixdiscovercms,once inside the database type the following command :
>*Note* \i directory_where_you_downloaded_your_file/sql_file_name.sql

```
\i C:/Users/usuario/Desktop/backup.sql
```
Ready has been restored database you (;

### Step 7: Install Django CMS packages and dependencies

It's time to install the Django CMS dependencies. You first need to activate the virtual environment where the pip installer is allocated (You will see the prefix `(env)` when this happened). Then, with the command `(env) sudo pip install -r requirements.txt` you indicate the file which contains the Django CMS dependencies and `pip` installs them all, just type: 


>**NOTE:** In windows it is necessary to create a virtual environment because linux is different line `virtualenv ent`creates the virtual environment to enter is `ent\Scripts\activate`

```
cd trixdiscovercms
virtualenv ent
ent\Scripts\activate
(ent) cd project
(ent) pip install -r requirements.txt
```
### Step 8: Run the new server
Finally, you are almost ready to run the project in your computer or the new server. But first, you need to migrate the database in the Django CMS project (this step is basically to avoid any warning message when you run the server by the first time). So, locate the Django CMS code, activate the virtual environment, make migrations, and finally run the server. Like this:

```
ent\Scripts\activate
(ent) cd /project 
(ent) python manage.py migrate
(ent) python manage.py runserver 
```
