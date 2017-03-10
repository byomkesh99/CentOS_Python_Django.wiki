Welcome to the CentOS_Python_Django wiki!

- - - - - - - - - - - - - - - - - - - - - - - - - - - - - -
#### This is the installation process for Python 3.6 #### |
- - - - - - - - - - - - - - - - - - - - - - - - - - - - - -

**CentOS release 6.8**
~~~~~~~~~~~~~~~~~~~
Steps: After the installation of CentOS

1) yum -y update  
2) yum groupinstall -y 'development tools'

3) yum install -y zlib-devel bzip2-devel openssl-devel xz-libs wget

4) wget https://www.python.org/ftp/python/3.6.1/Python-3.6.1rc1.tar.xz          # Python download under /root/

5) xz -d Python-3.6.1rc1.tar.xz  
6) tar -xvf Python-3.6.1rc1.tar
7) cd Python-3.6.1rc1

8) ./configure --prefix=/usr/local     # Run the configure
9)  make                               # compile and install it
10) make altinstall   
11) python3.6 -V                       # Checking Python version:

## Note: After installation of python3.6, it installs pip3.6 and setuptools along with it

Installation part of Django
~~~~~~~~~~~~~~~~~~~~~~~~~~~

12) mkdir /root/django-Project
13) cd  /root/django-Project
14) pip3.6 install django==1.10.6 (latest one as per date 10/March/2017)
15) django-admin startproject mysite (under django-Project )
16) cd mysite
17) python3.6 manage.py runserver       # It will give the following error, to correct the error move ahead from step 18

"django.core.exceptions.ImproperlyConfigured: Error loading either pysqlite2 or sqlite3 modules (tried in that order): No module named '_sqlite3'"

18) yum install sqlite-devel
19) pip3.6 install pysqlite    # Not supported by python3.6

20) cd /root/Python-3.6.1rc1
21) make
22) make altinstall
23) in the command prompt hit #python3.6
24) >>>import sqlite3 (if it works then try to run django app)
25)  python3.6 manage.py runserver

you will see the following output:
-------------------------------------------------------------------------------------------------------------------> 
Performing system checks...

System check identified no issues (0 silenced).

You have 13 unapplied migration(s). Your project may not work properly until you apply the migrations for app(s): admin, auth, contenttypes, sessions.
Run 'python manage.py migrate' to apply them.

March 10, 2017 - 13:52:35
Django version 1.10.6, using settings 'mysite.settings'
Starting development server at http://127.0.0.1:8000/
Quit the server with CONTROL-C---------------------------------------------------------------------------------------------------------------------.
> 

Now you are good created app directory & run the dev server
#python3.6 manage.py startapp polls
#python3.6 manage.py runserver

 
 All looks good