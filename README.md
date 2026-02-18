# High Availability Architect with PHP Application

This project provides a simple way to set up and manage high-availability architectures using Ansible, It includes a sample playbook that installs and configures HAProxy on a server, as well as a template for an index.html file that can be used to verify that the HAProxy setup is working correctly.
and install mysql server and phpmyadmin on two servers and create a replication between them and load balance between them using mysql router proxy.

---

## Architecture Diagram

![architecture diagram image](arch.png)

---

## Requirements on Ubuntu

- Update the package index and install necessary packages for Ansible and SSH
  `sudo apt install -y sshpass openssh-server`
- install ansible on the control node using the command `sudo apt install -y ansible`
- install apache2 web server on two servers and create an index.html file on each of them to test the load balancing of HAProxy
- install mysql server and create two databases db1 and db2 with a user that has access to both of them
- install phpmyadmin to manage the databases easily

## Todo

- Deploy and install mysql server
- Deploy and install phpmyadmin
- Create mysql replication between db1 and db2
- Create an Application using db to display the data from db1 and db2
- Deploy MysqlRoouter proxy to load balance between db1 and db2

## Fix issue of php session directory

- create the session directory for php and set the permissions for it

```bash
  sudo chown www-data:www-data /var/lib/php/sessions
  sudo chmod 700 /var/lib/php/sessions
```

- or using this playbook to create the session directory and set the permissions for it

```yaml
- name: Ensure session directory exists
  file:
    path: "{{ php_session_path }}"
    state: directory
    owner: www-data
    group: www-data
    mode: "0700"

- name: Set session.save_path
  lineinfile:
    path: "{{ php_ini_path }}"
    regexp: "^session.save_path"
    line: 'session.save_path = "{{ php_session_path }}"'
    backup: yes

- name: Ensure open_basedir contains session directory
  lineinfile:
    path: "{{ php_ini_path }}"
    regexp: "^open_basedir"
    line: "open_basedir = /usr/share/phpmyadmin/:/usr/share/doc/phpmyadmin/:/etc/phpmyadmin/:/var/lib/phpmyadmin/:/usr/share/php/:/usr/share/javascript/:{{ php_session_path }}/"
    backup: yes

- name: Restart Apache
  service:
    name: apache2
    state: restarted
```

- update the php.ini file to set the session.save_path to /var/lib/php/sessions for the web and cli versions of php

```bash
  php -i | grep session.save_path
  session.save_path => /var/lib/php/sessions => /var/lib/php/sessions
```

## Next enhancements

- Add a sample php application to test the connection to the database servers and display the data from them.
- Add security mTLS between the web servers and database servers
- Convert one db to a master and the other to a slave and test the replication between them
- Add router proxy to load balance between the database servers
- Add monitoring and alerting for the database servers and web servers
- Add backup and restore for the database servers
- Add auto-scaling for the web servers based on the load
- Add a CI/CD pipeline to automate the deployment of the application and infrastructure changes
- Add new nodes easily to the architecture using Ansible inventory and playbooks
- Add self-signed certificates for the HAProxy
- Use Redis for session management instead of the file system to improve performance and scalability
- Add a Rollback mechanism to revert last deployment in case of failure
