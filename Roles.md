You can find individual and specific usage on the individual READMEs of each role. This page will give an overview of what the role is doing.

# Current roles: 
- [External dependent roles](#External-dependent-roles) 
- [config-lims-repo](#config-lims-repo)
- [config-lims-admins](#config-lims-admins)
- [config-lims-us3-users](#config-lims-us3-users) 
- [config-lims-apache](#config-lims-apache) 
- [config-lims-php](#config-lims-php)
- [config-lims-database](#config-lims-database)
- [config-lims-lims](#config-lims-lims)
- [config-lims-slurm](#config-lims-slurm)
- [config-lims-firewall](#config-lims-firewall)


# External dependent roles
- [geerlingguy.repo-epel](https://github.com/geerlingguy/ansible-role-repo-epel) 
  - installs epel on the server
  - required by a number of roles 
- [geerlingguy,cerbot](https://github.com/geerlingguy/ansible-role-certbot)
  - Does the certbot standalone setup when not using self-signed certificates
  - required by the config-lims-apache role

# config-lims-repo
- Calls the geerlingguy.repo-epel role to install epel on the server 
- enables PowerTools 

# config-lims-admins
- Create the main us3 admin users: gegorbet, alexey, ehb54 and demeler
- Adds their public ssh keys to authorized_keys

# config-lims-us3-users
This role will:
- Create the us3 user on the system and some associated folders. 
- Clone the the [mysql repository](https://github.com/ehb54/us3_sql) for us3 into the folder `/home/us3/lims/database/sql` 
- Clone the [grid control repository](https://github.com/ehb54/us3lims_gridctl) into the folder `/home/us3/lims/bin`. 
- Create cronjobs for gridctl 
- Creates a system daemon file for us3-listen. 

# config-lims-apache 
This role will: 
- Install apache and the ssl module 
- Create the ssl certificates either self-signed or via certbot depending on whether `self-signed` is set to yes or no, by default it will do certbot (this may be changed in the future). 
- Template the typical http.conf file setting user to us3 and group to apache
- Create the basic appropriate vhost config file with the naming scheme `http-<servername>.conf` and `http-severname.conf` 

# config-lims-php 
This role will: 
- Install php and some other dependencies such has imagick 
- Compile imagick 
- Template the php.ini file 
- Template the php-fpm.conf 
- Template www.conf

# config-lims-database
This role will: 
- Install mariadb and some other dependencies 
- Create a mariadb systemd override file for limits 
- Set the initial root password for the database if not already set - **Initial run only**
- Remove anon users - **Initial run only**
- Create a set of databases and tables - **Initial run only**
  - newus3 
    - Adds tables 
    - Adds default admins via a generated sql file
  - gfac
    - adds tables 
- Create grants for the following users: 
  - us3_newuser
  - gfac
  - us3php 
  - us3_notice
  - Note: The Role is set to [append privileges](https://docs.ansible.com/ansible/latest/modules/mysql_user_module.html#parameter-append_privs). This is to prevent it from removing the permissions for the databases that are created post setup. [ A method to deal with this should be in the pipes ]
- Configure ssl for the server 
  - Note: this currently uses the [Certs from ultrascan3's etc](https://github.com/ehb54/ultrascan3/tree/master/etc/mysql) to keep compatibility with [ultrascan3](https://github.com/ehb54/ultrascan3). 

# config-lims-lims
- Clones/updates the repositories for the php web content on the server:  
  - [webinfo](https://github.com/ehb54/us3lims_webinfo) - $webroot/uslims3
  - [common](https://github.com/ehb54/us3lims_common) - $webroot/common
  - [newlims](https://github.com/ehb54/us3lims_newinst) - $webroot/uslims/us3lims_newlims 
- It templates each config.php.template from each repository with the appropriate values 
  - This is currently a manual process that requires me to copy the current repository config.php.template and rewrite it for ansible. I will try my best to keep this as up to date as changes come in for the varying repositories. 
- Finally it changes permissions for the entire $webroot to the owership: `us3:apache`
  - This is mostly because when issuing a git clone/pull it'll change ownership to root see [#51601](https://github.com/ansible/ansible/issues/51601)

# config-lims-slurm 
- Installs slurm dependencies 
- Creates the munge key if not present 
- Gets the slurm source from: https://download.schedmd.com/slurm/slurm-<$specified slurm version>.tar.bz2
- Compiles and builds the slurm source and installs it
- Creates the slurm log dir and spool folder if not already there
- Templates the slurm.conf
- Checks for md5/sha1 if specified. 

# config-lims-firewall
- Opens up the firewall for select services, currently: 
  - ssh 
  - mysql 
  - http/https

