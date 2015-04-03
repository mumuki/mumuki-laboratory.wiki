##  Error: Is the server running on host “localhost” and accepting TCP/IP connections on port 5432?
This error is really common among others. It often happens to appear just after you began to migrate the database -or create them- [rake db:create db:migrate, for example] , or when you are trying to set-up the server for tests [rails server]. There are many "things" that could potentially cause this type of error, we will try to cover the common ones here:
* 1.  An installation of **postgresql** that went bad.
* 2.  An installation of **postgresql** that went well, but is un-expectedly misconfigurated.

### Situation #1:
It is often resolved by un-installing **postgresql** and re-installing it. This problem is usually caused by having an old installed version, or, a corrupted one. For Ubuntu users, by terminal, the "recipe" should be:

* 1) Un-install **postgresql**: sudo apt-get remove postgresql. _If you happen to have trouble with dependency, you will need to remove any program that depends on **postgresql**, and then, remove it._
* 2) Re-install **postgresql**: sudo apt-get install postgresql. _After installing, just to check it is well installed, in case it didn't, start the **postgresql service** (sudo service postgresql start) , and go to **/var/run** and check if the directory **postgresql** exists. If it exists, it all went correct._

### Situation #2
This situation is rare, but it also causes trouble. While you should think that, after a fresh and successful installation, your **postgresql** is set to work, you may need to check its configuration. There are cases which have the **listen_address** not set, or set wrongly. To see if that's the real cause, go to the installation directory of **postgresql** (in Ubuntu it should be **/etc/postgresql/_(your installed postgresql version)_/main)** and open **postgresql.conf**. This file, among other things, allow us to modify certain connection settings. The one that cares us the most is the **listen_address**. This setting will define **which IPs the server will answer on**. If it appears to be commented, un-comment it.

**#listen_address = "localhost"**.
Should be:
**listen_address = "localhost"**.

If it happens to be set to "localhost", set it to " * ", where the " * " means that the server **will answer on** any given IP. It should be:

**listen_address = " * "**

Another useful file is **pg_hba.conf**. Since we are not going deep in its use, which you can read [here](http://www.postgresql.org/docs/9.1/static/auth-pg-hba-conf.html), the things you should check is that in the **IPv4 local connections** you should have:

**host    all             all             127.0.0.1/32            md5**

Since this file is read and write protected, you can edit it by running this command line: **sudo gedit pg_hba.conf**.

## Error: the role 'mumuki' does not exist.
While this error may have a quick solution by creating the role **mumuki** in the database, in this case we will treat the problem where the role **postgres** doesn't exist.

It is known to be caused for having different "versions" of **postgresql** installed on top of the **postgresql** itself. For example: **postgres-xc**, **postgres-xc-common** or **postgres-xl**. Having this versions mixed generates trouble to locate the correct configuration files for the service, or just locating the missing role. The solution to this problem is:
* 1) Un-install **postgres-xl**. _In case you have it installed_
* 2) Un-install **postgres-xc-common**. _In case you have it installed_
* 3) Un-install **postgres-xc**. _In case you have it installed_
* 4) Un-install **postgresql**.
* 5) Install **postgresql**. _Probably it will install the latest version, which is good!_
* 6) Enter the **postgres role**: sudo su postgres
* 7) Enter **psql**: psql
* 8) Create the user **mumuki** with password **mumuki**: create role mumuki with createdb login password 'mumuki';
* 9) Exit the **psql** and **postgres role**: CTRL + D
* 10) Run the migrations: rake db:create db:migrate
* 11) Run the server: rails server _(just to test the app)_

Note: The server could be hosted in localhost:3000 instead of localhost:5432, which is not a problem.