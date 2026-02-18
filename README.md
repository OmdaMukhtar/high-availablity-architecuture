# High Availability Architect with PHP Application

---

## HA Architect

This project provides a simple way to set up and manage high-availability architectures using Ansible. It includes a sample playbook that installs and configures HAProxy on a server, as well as a template for an index.html file that can be used to verify that the HAProxy setup is working correctly.
![architecture diagram image](arch.png)

## Requirements on Ubuntu

- sudo apt install -y sshpass openssh-server # for the ansible to work properly
- sudo apt install -y ansible

## Todo

- Deploy and install mysql server
- Deploy and install phpmyadmin
- Create mysql replication between db1 and db2
- Create an Application using db to display the data from db1 and db2
- Deploy MysqlRoouter proxy to load balance between db1 and db2

## Fix issue of php session directory

- sudo chown www-data:www-data /var/lib/php/sessions
- sudo chmod 700 /var/lib/php/sessions

- update the php.ini file to set the session.save_path to /var/lib/php/sessions for the web and cli versions of php
  php -i | grep session.save_path
  session.save_path => /var/lib/php/sessions => /var/lib/php/sessions
