# Apache palvelimen asentaminen (Raspille)

`sudo apt-get update`

`sudo apt-get install apache2 -y`

Testaa websivu selaimella

Anna pi:lle oikeudet html- kansiolle 

`cd /var/www/html`

`sudo chown pi: -R html`

# Asenna php

`sudo apt-get install php libapache2-mod-php php-xml -y`

