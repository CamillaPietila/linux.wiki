```
## Asennetaan aputyökaluja
dnf -y install nano wget net-tools

## Apache asennus
dnf -y install httpd
# Määritellään www-palvelun palomuutiasetukset
firewall-cmd --add-service=http
firewall-cmd --add-service=https
firewall-cmd --runtime-to-permanent 

## PHP asennus
dnf -y install php
# käynnistetään Apache uudelleen ja tarkistetaan php-fpm toimivuus
systemctl restart httpd 
systemctl status php-fpm 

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

## Asennetaan lopun WordPress alustan tarvitsemat php-modulit
dnf -y install php-pear php-mbstring php-pdo php-gd php-mysqlnd php-enchant enchant hunspell 
# Muutetaan tiedostoa lisäämällä tiedoston loppuun
nano /etc/php-fpm.d/www.conf 
---

php_value[max_execution_time] = 600
php_value[memory_limit] = 2G
php_value[post_max_size] = 2G
php_value[upload_max_filesize] = 2G
php_value[max_input_time] = 600
php_value[max_input_vars] = 2000
php_value[date.timezone] = Europe/Helsinki

---
# Käynnistetään palvelu uudelleen
systemctl restart php-fpm 

# Luodaan Wordpress tietokanta ja tunnus kannan käyttöön
mysql
---
create database testi; 
grant all privileges on testi.* to wpuser@'localhost' identified by 'Q2werty'; 
flush privileges; 
exit
---

## Ladataan wordpress ja puretaan ladattu paketti /var/www hakemiston alle
wget https://wordpress.org/latest.tar.gz 
tar zxvf latest.tar.gz -C /var/www/ 
# Korjataan wordpress hakemiston oikeudet alihakemistoineen
chown -R apache. /var/www/wordpress 
# Määritellään wordpress palvelun asetukset Apacheen
nano /etc/httpd/conf.d/wordpress.conf
---
Timeout 600
ProxyTimeout 600
Alias /wordpress "/var/www/wordpress/"
<Directory "/var/www/wordpress">
    Options FollowSymLinks
    AllowOverride All
    Require all granted
</Directory>
---

# Käynnistetaan Apache uudelleen
systemctl restart httpd 
## Määritellään SeLinux poikkeukset
setsebool -P httpd_can_network_connect on 
setsebool -P domain_can_mmap_files on 
setsebool -P httpd_unified on 

## Siirrytään selain-pohjaiseen loppu-asetusten säätöön
http://palvelin-osoite/wordpress

****************************************************************************
## Vaihtoehtoinen apache-palvelumääritys, omalla koneen nimellä
nano /etc/httpd/conf.d/wordpress.conf
---
<VirtualHost *:80>
     ServerAdmin admin@firma.com
     DocumentRoot /var/www/wordpress
     ServerName wordpress.firma.com
     ServerAlias intra.firma.com
     <Directory /var/www/wordpress>
          Options FollowSymlinks
          AllowOverride All
          Require all granted
     </Directory>

     ErrorLog /var/log/httpd/wordpress_error.log
     CustomLog /var/log/httpd/wordpress_access.log combined
</VirtualHost>
----
```