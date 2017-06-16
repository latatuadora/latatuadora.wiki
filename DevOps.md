
# Basic Stack

-MySQL 5.7

-NVM

-Sailsjs 

-Foreverjs

# MySQL Installation/Configuration


First update your package index and install the `mysql-server` package.

```
sudo apt-get update
sudo apt-get install mysql-server
```
This will ask you for the password you already set and will log you in to the MySQL server. 

## Configuring MySQL

Now it's time to create a new user to log into the database without using the sudo privileges, to do this, just follow the next SQL statements.
```
CREATE USER 'username'@'localhost' IDENTIFIED BY 'some_password';
GRANT ALL PRIVILEGES ON * . * TO 'username'@'localhost';
FLUSH PRIVILEGES;
CREATE DATABASE latatuadora_core;
```


# Install NVM

Installation script

```
wget -qO- https://raw.githubusercontent.com/creationix/nvm/v0.33.2/install.sh | bash
export NVM_DIR="$HOME/.nvm"
[ -s "$NVM_DIR/nvm.sh" ] && \. "$NVM_DIR/nvm.sh"  # This loads nvm
[ -s "$NVM_DIR/bash_completion" ] && \. "$NVM_DIR/bash_completion"
```
To download, compile, and install the latest release of node, do this:
```
nvm install 7.5
```
# Sails Installation

To install the latest stable release of sails, you will need to run:
```
 npm install sails -g
```
Clone the repositori and install node depencencies with command:

```
npm install
```
# Install Forever
For install forever you need to run:
```
 npm install forever -g
```

For deploy project run:
```
 forever start app.js
```