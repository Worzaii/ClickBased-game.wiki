# Forord:
Jeg vil anta at du har pakket ut zip-filen med alt innholdet ut i følgende mappe: `/var/www/html` på en linux distribusjon.

## Følgende trenger du:
* Ubuntu 18.04
* PHP7.2-fpm PHP7.2-mysql
* nginX
* MySQL 5+
# Installasjon og oppdatering på Ubuntu server, kjør følgende kommandoer:
> Det krever at du har tilgang til serveren og kan kjøre sudo kommandoer. For å unngå problemer kan du på forhånd av følgende kommandoer kjøre følgende slik at du får lagt inn passordet, skulle det være nødvendig: `sudo date`

    sudo apt-get update
    sudo apt-get upgrade -y
    sudo apt-get install php7.2-fpm php7.2-mysql mysql-server nginx

# Konfigurasjon av de forskjellige programvarene
> For at ting skal fungere med hverandre nå, så må vi redigere noen konfigurasjonsfiler.
## NginX
Først redigerte jeg `/etc/nginx/sites-enabled/default` og tillatte php filer å bli kjørt av php7.2-fpm.
Du må legge inn følgende:

    location ~ \.php$ {
        include snippets/fastcgi-php.conf;
        # With php-fpm (or other unix sockets):
        fastcgi_pass unix:/var/run/php/php7.2-fpm.sock;
    }
## MySQL
> For å få opp databasen, kjør følgende kommando:

    cat /var/www/html/database.sql | sudo mysql

Det vil ta noen øyeblikk før hele databasen er kjørt inn.
Deretter trenger du å opprette deg en bruker i databasen som du og senere må legge inn i `/var/www/html/classes/class.php`:

    create user 'mafia'@'localhost' identified by 'mafia';
    grant all on mafia_no_net.* to 'mafia'@'localhost';
    flush privileges;

Sjekk om du kommer inn og kan se databasen med tabellene:
Gjør dette i Linux bash

    mysql -umafia -pmafia
    show databases;
    use mafia_no_net;
    show tables;

Hvis dette fungerte og du ser tabellene i databasen, opprett deg en bruker:
> Her har jeg bare lagt inn diverse nødvendige data i forhold til hvordan databasen ble satt opp før oppgradering.
> Du kan selv endre Admin og Admin som er brukernavn og passord, skulle det være nødvendig.

    INSERT INTO mafia_no_net.users
    (user,pass,mail,status,profile,
    modgrunn,modav,ip,regip,reghostname,
    hostname,lastdato,regdato,note,
    vervetav,kodehem) VALUES('Admin',
    MD5(SHA1("Admin")),'webserver.local',
    '1','','','','','','','',
    UNIX_TIMESTAMP(),UNIX_TIMESTAMP(),'',0,'');

# Problemer og annet?
Et spørsmål som nylig ble stilt var i forhold til skriverettigheter på en fil: `feil.txt`.
Det skyldtes skriverettigheter.
Hvis du kjører følgende kommando i linux, så skal det rette seg:

    sudo chown -R www-data.www-data /var/www/html