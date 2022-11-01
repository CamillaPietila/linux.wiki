```
## Asennetaan aputyökaluja
dnf -y install nano wget net-tools dnf curl unzip vim yum-utils

## Apache asennus
dnf -y install httpd
# Määritellään www-palvelun palomuutiasetukset
firewall-cmd --add-service=http
firewall-cmd --add-service=https
firewall-cmd --runtime-to-permanent 

## Asennetaan MariaDB Palvelin
dnf -y install mariadb-server 
# Määritellään oletus merkistö tietokannalle
nano /etc/my.cnf.d/charset.cnf
---
[mysqld]
character-set-server = utf8mb4

[client]
default-character-set = utf8mb4
---
## määritellään MariaDB käynnistymään automaattisesti
systemctl enable --now mariadb 
# Suoritetaan oletusasetusten palautus-scripti
mysql_secure_installation 
# Määritellään MariaDB palomuutiasetukset
firewall-cmd --add-service=mysql 
firewall-cmd --runtime-to-permanent 

## Määritellään osticket tietokanta ja tunnus-asetukset
mysql
---
CREATE DATABASE ost_db;
GRANT ALL PRIVILEGES ON ost_db.* TO ost_user@localhost IDENTIFIED BY "Q2werty";
FLUSH PRIVILEGES;
exit
---

## Asennetaan kaksi lisärepositoryä (Remi ja Epel)
dnf -y install epel-release
dnf -y install https://rpms.remirepo.net/enterprise/remi-release-9.rpm

# Resetoidaan PHP moduli-asetukset ja asennetaan PHP 8.0 Remi-reposta
dnf module reset php -y
dnf module install php:remi-8.0 -y

# Asennetaan muut tarvittavat php-modulit
dnf -y install php php-{fpm,mysqlnd,pear,cgi,common,curl,gettext,zip,opcache,apcu,imap,intl,gd,bcmath} -y

# Luodaan osTicket kansio ja puretaan ladattu sovellus sinne
cd
wget "https://github.com/osTicket/osTicket/releases/download/v1.17/osTicket-v1.17.zip"
cd /var/www
mkdir osTicket
cd osTicket/
unzip /root/osTicket-v1.17.zip 

# Luodaan asetus-tiedosto
cd upload/include/
cp ost-sampleconfig.php ost-config.php

# Määritellään osTicket hakemiston oletus-oikeudet apachelle
chown -R apache:apache /var/www/osTicket

# Määritellään osTicket sivuston apache-asetukset
nano /etc/httpd/conf.d/osT.conf
---
Timeout 600
ProxyTimeout 600

Alias /ost "/var/www/osTicket/upload"
<Directory "/var/www/osTicket">
    Options FollowSymLinks
    AllowOverride All
    Require all granted
</Directory>
---
## Käynnistetään Apache uudelleen
systemctl restart httpd


## Siirrytään selain-pohjaiseen loppu-asetusten säätöön
http://palvelin-osoite/ost

## Ja asennuksen jälkeinen siivous
chmod 0644 /var/www/osTicket/upload/include/ost-config.php
rm -Rf /var/www/osTicket/upload/setup

**********************************************************************
## Vaihtoehtoinen apache-palvelumääritys, omalla koneen nimellä
nano /etc/httpd/conf.d/osT.conf
---
<VirtualHost *:80>
     ServerAdmin admin@firma.com
     DocumentRoot /var/www/osTicket/upload
     ServerName helpdesk.firma.com
     ServerAlias ticket.firma.com
     <Directory /var/www/osTicket/>
          Options FollowSymlinks
          AllowOverride All
          Require all granted
     </Directory>

     ErrorLog /var/log/httpd/osticket_error.log
     CustomLog /var/log/httpd/osticket_access.log combined
</VirtualHost>
----

```