#Getting Started with KAPA Development

====
## Preparation
1. Get familiarized yourself with Ruby on Rails (Current Kapa is based on Rails 3.1)
2. Establish GitHub account.
3. Install Git on your machine and set up your Git profile.

## Checkout Source Code
1. Checkout source code.
```
git clone https://github.com/uhm-coe/kapa.git
```
2. Copy app_config.yml to the “config/” directory.

## Setup Development Server
Current KAPA is being tested with Ubuntu 12.04 and Ruby 1.9.3.  We found that using vagrant is very useful for keeping our development environment consistent.  While it is possible to set up your own development environment, we highly recommend to use the box.
 
1. Follow this instruction and install Virtual Box and Vagrant.
```
2. Go to the application directory and start virtual machine.  Please 
```
cd kapa
vagrant up
```
3. SSH to the virtual machine.
```
vagrant ssh
```
6. Go to the application directory in the virtual machine and run setup commands.
```
cd /vagrant
rake db:setup
```
Now, you are running KAPA application on your machine.  Open a web browser and try entering following URLs.
1. http://localhost:8080
2. Login with the following credential.
```
uid: admin
password: admin
```