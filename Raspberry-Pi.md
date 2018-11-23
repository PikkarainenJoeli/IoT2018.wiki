Asenna Pi:lle seuraavat komponentit

`sudo apt-get update -y`

`sudo apt-get upgrade -y`

`sudo apt-get install python3-dev python3-psutil -y`

`sudo apt-get install bluez bluez-hcidump -y`

`pip3 install --user ruuvitag_sensor`

`pip3 install --user mysql-connector-python`

Luo pi:n kotikansioon kansio ruuvi, jonne tallennetaan käytettävät python koodit

`sudo mkdir /home/pi/ruuvi`

RuuviTag:n tietojen tallentaminen ajoitetusti tietokantaan

`crontab -e`

Lisää sivun loppuun rivi

`*/1 * * * * python3 /home/pi/ruuvi/tagilogger.py`