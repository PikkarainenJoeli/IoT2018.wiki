# Apache palvelimen asentaminen (Virtuaalipalvelimelle)

`sudo apt-get update -y`

`sudo apt-get upgrade -y`

`sudo apt-get install apache2 -y`

Testaa websivu selaimella

Anna pi:lle oikeudet html- kansiolle 

`cd /var/www/html`

`sudo chown pi: -R html`

# Asenna MariaDB

`sudo apt-get install software-properties-common`

`sudo apt-key adv --recv-keys --keyserver hkp://keyserver.ubuntu.com:80 0xF1656F24C74CD1D8`

`sudo add-apt-repository 'deb [arch=amd64,arm64,ppc64el] http://mirror.netinch.com/pub/mariadb/repo/10.3/ubuntu bionic main'`

`sudo apt update -y`

`sudo apt upgrade -y`

`sudo apt install mariadb-server -y`

Tarkista tietokannan tila

`sudo systemctl status mariadb`

`sudo apt install mariadb-client -y`

Poista tietokannan oletusarvot ja testikanta

`sudo mysql_secure_installation`

Anna pi:lle oikeudet tietokantaan

`sudo mysql –p`

`GRANT ALL PRIVILEGES ON * . * TO  'pi'@'192.168.45.%' IDENTIFIED BY  '<kannan salasana>' WITH GRANT OPTION MAX_QUERIES_PER_HOUR 0 MAX_CONNECTIONS_PER_HOUR 0 MAX_UPDATES_PER_HOUR 0 MAX_USER_CONNECTIONS 0 ;`

Luo tietokanta

`CREATE DATABASE sensorData;`

`exit`

Salli tietokantaan pääsy verkosta

`sudo nano /etc/mysql/my.cnf`

Kommentoi kohta: bind-address = 127.0.0.1

Lisää palomuuriin sääntö

`sudo iptables -I INPUT 1 -p tcp --dport 3306 -j ACCEPT`

Käynnistä tietokantapalvelu uudelleen

`sudo systemctl restart mariadb.service`

# Asenna PHP

`sudo apt install php libapache2-mod-php php-mysql php-xml -y`

Muokkaa apachen konffitiedostoa

`sudo nano /etc/apache2/mods-enabled/dir.conf`

Siirrä index.php listan alkuun

Käynnistä apache uudelleen

`sudo systemctl restart apache2`

