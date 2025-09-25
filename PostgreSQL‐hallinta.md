# Hallinnan mahdollistaminen

Jotta pääkäyttäjät pääsevät hallitsemaan PostgreSQL-palvelinta verkkoyhteyden kautta ilman SSH-tunnelointia, on aktivoitava verkkokortti kuuntelemaan TCP-porttia `5432`ja sallittava yhteydet VMWare NAT -verkon IP-osoitteista. Tämä edellyttää muutoksia `postgresql.conf` ja `pg_hba.conf` tiedostoihin. Ne löytyvät `/etc/postgresql/17/main`-hakemistosta. Muokkaaminen vaatii pääkäyttöoikeudet.

## postgresql.conf

Tiedostoon lisätään rivi `listen_addresses` otsikon Connections and authentication alle: 
```
#------------------------------------------------------------------------------
# CONNECTIONS AND AUTHENTICATION
#------------------------------------------------------------------------------

# - Connection Settings -

listen_addresses = '*'          # what IP address(es) to listen on;
                                        # comma-separated list of addresses;
                                        # defaults to 'localhost'; use '*' for all
                                        # (change requires restart)
port = 5432                             # (change requires restart)
max_connections = 100                   # (change requires restart)
#reserved_connections = 0               # (change requires restart)
```



## pg_hba.conf 

Tiedostoon lisätään seuraavat rivit sallimaan tietokantojen käyttö ja replikointi oman lähiverkon `192.168.196.0/24` osoitteista:

```
# Database administrative login by Unix domain socket
local   all             postgres                                peer

# TYPE  DATABASE        USER            ADDRESS                 METHOD

# "local" is for Unix domain socket connections only
local   all             all                                     peer
# IPv4 local connections:
host    all             all             127.0.0.1/32            scram-sha-256
# IPv4 intranet
host    all             all             192.168.196.0/24        scram-sha-256
# IPv6 local connections:
host    all             all             ::1/128                 scram-sha-256
# Allow replication connections from localhost, by a user with the
# replication privilege.
local   replication     all                                     peer
host    replication     all             127.0.0.1/32            scram-sha-256
host    replication     all             192.168.196.0/24        scram-sha-256
host    replication     all             ::1/128                 scram-sha-256

```