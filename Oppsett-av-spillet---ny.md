# Følgende programvare er nødvendig for å kjøre koden:
* Ubuntu 18.04
* PHP7.2-fpm PHP7.2-mysql
* nginX
* MySQL 5+
## Installasjon og oppdatering på Ubuntu server, kjør følgende kommandoer:
> Det krever at du har tilgang til serveren og kan kjøre sudo kommandoer. For å unngå problemer kan du på forhånd av følgende kommandoer kjøre følgende slik at du får lagt inn passordet, skulle det være nødvendig: `sudo date`

    sudo apt-get update
    sudo apt-get upgrade -y
    sudo apt-get install php7.2-fpm php7.2-mysql mysql-server nginx

## Konfigurasjon av de forskjellige programvarene
> For at ting skal fungere med hverandre nå, så må vi redigere noen konfigurasjonsfiler.
### NginX
Først redigerte jeg `/etc/nginx/sites-enabled/default` og tillatte php filer å bli kjørt av php7.2-fpm.
Du må legge inn følgende:

    location ~ \.php$ {
        include snippets/fastcgi-php.conf;
        # With php-fpm (or other unix sockets):
        fastcgi_pass unix:/var/run/php/php7.2-fpm.sock;
    }
### MySQL
For å få opp databasen, kjør følgende kommando:
    cat /var/www/html/database.sql | sudo mysql
Det vil ta noen øyeblikk før hele databasen er kjørt inn.
Deretter trenger du å opprette deg en bruker i databasen som du og senere må legge inn i `/var/www/html/classes/class.php`:
