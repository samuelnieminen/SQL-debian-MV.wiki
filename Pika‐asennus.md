# Tiivistetyt asennusohjeet
Jos palvelinta ollaan asentamassa aimmin luotuun virtuaalikoneeseen, asennus voidaan tehdä tämän tiivistetyn ohjeen mukaisesti. Ohjeessa ne tehdään `sudo`-komennon avulla

## Käyttäjän luominen
Tehdään ensimmäisestä käyttäjästä `sudoers`-ryhmän jäsen. Jos olet kirjautunut pääkäyttötunnuksella (`root`) voit tehdä luonnin suoraan. Jos olet tavallisena käyttäjänä, vaihda pääkäyttäjäksi ensin. Korvaa `mikav` käyttämälläsi tunnuksella.

```shell
su -l
```

```shell
usermod -aG sudo mikav
```

Käynnistä kone uudelleen ja kirjaudu ensimmäisen käyttäjän tunnuksella.

## Tarvittavien pakettien asennus

Asenna tarvittavat kirjastot:

```shell
sudo apt-get install postgresql postgresql-contrib
```

```shell
sudo apt-get install nginx
```

```shell
sudo apt install git
```

```shell
sudo apt install python3-pip
```

```shell
sudo apt install python3-venv
```
## Tietokannan luonti

Aseta `postgres`-käyttäjän salasana:
```shell
sudo passwd postgres
```
Vaihda käyttäjäksi `postgres`
```shell
sudo su postgres
```

Käynnistä SQL-tulkki:
```shell
psql
```
Luo tietokanta `varasto` ja käyttäjä `stockuser` sekä  määrittele käyttöoikeudet:
```sql
CREATE USER stockuser WITH PASSWORD 'Q2werty7';
CREATE DATABASE varasto;
ALTER DATABASE varasto OWNER TO stockuser;
GRANT ALL PRIVILEGES ON DATABASE varasto TO postgres;
```

Poistu tulkista ja palaa takaisin ensimmäiseksi käyttäjäksi:
```shell
\q
```
```shell
exit
```
```shell
exit
```
## Repositorion kloonaus

Varmista, että olet ensimmäisenä käyttäjänä (`mikav`) kotihakemistossa.

Koloonaa **Githubista** sovelluksen repositorio:
```shell
git clone https://github.com/dildorababaerova/varasto
```

Siirry `varasto`-hakemistoon:
```shell
cd varasto
```

## Virtuaaliympäristön luonti
Luo Python-virtuaaliympäristö:
```shell
python3 -m venv .venv
```
Aktivoi virtuaaliympäristö:
```shell
source .venv/bin/activate
```
## Django
Asenna Djangoprojektin riippuvuudet:
```shell
pip install -r requirements.txt
```
Avaa `.env`-tiedosto **nano** editorilla:
```shell
nano .env
```
Tee seuraavat tiedostoon seuraavat asetukset:
```shell
DB_NAME=varasto
DB_USER=stockuser
DB_PASSWORD=Q2werty7
DB_HOST=localhost
DB_PORT=5432
```
Tallenna ja poistu `ctrl`+`o`, `enter`, `ctrl`+`x`

Suorita migraatio:
```shell
python manage.py migrate
```
Luo staattiset elementit:
```shell
python manage.py collectstatic
```

## Gunicorn-asennus
Asenna Gunicorn-palvelin:
```shell
pip install gunicorn
```
## Palveluiden automaattinen käynnistys
Siirry hakemistoon `/etc/systemd/system/`
```shell
cd /etc/systemd/system/
```
Luo tiedosto `gunicorn.socket`:
```shell
sudo nano gunicorn.socket
```
Lisää tiedostoon seuraavat rivit:
```shell
[Unit]
Description=gunicorn socket

[Socket]
ListenStream=/run/gunicorn.sock
# Our service won't need permissions for the socket, since it
# inherits the file descriptor by socket activation.
# Only the nginx daemon will need access to the socket:
SocketUser=www-data
SocketGroup=www-data
# Once the user/group is correct, restrict the permissions:
SocketMode=0660

[Install]
WantedBy=sockets.target
```
Tallenna muutokset `ctrl`+`o`, `enter`, `ctrl`+`x`

Luo tiedosto `gunicorn.service`
```shell
sudo nano gunicorn.service
```
Lisää tiedostoon seuraavat rivit:
```shell
[Unit]
Description=gunicorn daemon
Requires=gunicorn.socket
After=network.target

[Service]
# gunicorn can let systemd know when it is ready
Type=notify
NotifyAccess=main
# the specific user that our service will run as
User=mikav
Group=mikav
# this user can be transiently created by systemd
# DynamicUser=true
RuntimeDirectory=varasto
WorkingDirectory=/home/mikav/varasto
ExecStart=/home/mikav/varasto/.venv/bin/gunicorn order_from_stock.wsgi
ExecReload=/bin/kill -s HUP $MAINPID
KillMode=mixed
TimeoutStopSec=5
PrivateTmp=true
# if your app does not need administrative capabilities, let systemd know
# ProtectSystem=strict

[Install]
WantedBy=multi-user.target
```
Tallenna muutokset `ctrl`+`o`, `enter`, `ctrl`+`x`

Tee symbolinen linkki soketille

```shell
sudo systemctl enable --now gunicorn.socket
```

# NGINX-konfiguraatio
Siirry hakemistoon `/etc/nginx/sites-enabled/`:
```shell
cd /etc/nginx/sites-enabled/
```
Muokkaa tiedostoa `default`:
```shell
sudo nano default
```
Muokkaa oletussivun lataus `location /` muotoon:

```shell
        # Redirect home to Gunicorn server's socket defined in etc/systemd/system/gunicorn.sock
	location / {
        	proxy_pass http://unix:/run/gunicorn.sock;
    	}

```
Luo määritys staattisille tiedostoille:
```shell
        # Redirect path to static files to correct directory
        location /static/ {
                alias /home/mikav/varasto/staticfiles/;
        }
```
Tallenna muutokset `ctrl`+`o`, `enter`, `ctrl`+`x`

Anna tarvittavat oikeudet ensimmäisen käyttäjän kotihakemistoon:
```shell
sudo chmod 711 /home/mikav
```
Anna tarvittavat oikeudet ensimmäisen käyttäjän varastohakemistoon:
```shell
sudo chmod 711 /home/mikav/varasto
```
Anna tarvittavat oikeudet ensimmäisen staattisiin tiedostoihin:
```shell
sudo chmod 755 /home/mikav/varasto/staticfiles
```
Käynnistä kone uudelleen ja testaa toimivatko sivut oikein.