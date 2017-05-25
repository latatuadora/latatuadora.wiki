```### Mysql installation/configuration.<a name="database"></a> <sub><sub><sub><sub>[Index](#index)</sub></sub></sub></sub>

First we need to install mysql on an empty system, we're considering an **Ubuntu/Debian AWS Machine**, this tutorial may differ considering the *NIX system to be used.
To install _mysql_ on your system, just type on your terminal prompt:

```bash
sudo apt-get update
sudo apt-get install mysql-server
```
First, you'll want to run the included security script. This changes some of the less secure default options for things like remote root logins and sample users.

```bash
sudo mysql_secure_installation
```

This will prompt you for the root password you created in step one. You can press ENTER to accept the defaults for all the subsequent questions, with the exception of the one that asks if you'd like to change the root password. You just set it in step one, so you don't have to change it now.

Next, we'll initialize the MySQL data directory, which is where MySQL stores its data. How you do this depends on which version of MySQL you're running. You can check your version of MySQL with the following command.


```bash
sudo mysql -u root -p
```
This will ask you for the password you already set and will log you in to the Mysql server. Now it's time to create a new user to log into the database without using the sudo privileges, to do this, just follow the next SQL statements.

> Don't forget to change the username and the password on the code below!

```SQL
CREATE DATABASE core_latatuadora;
```
Logout from mysql server.