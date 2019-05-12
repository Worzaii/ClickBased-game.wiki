# Oppsett av spillet
Når du har satt opp spillets filer i en mappe og har en webserver som støtter både MySQL og PHP, så kan du begynne å sette opp databasen slik:
Endre _/classes/class.php_ som ligger i mappen med scriptene, der du setter inn din egen databaseoppsett. Eks: root som bruker uten passord.
Etterpå må du manuelt føre inn databasen som ligger som "database.sql" i din root directory (Det vil si der scriptene ligger).
Vær ops på at database.sql vil prøve å lage egen database kalt mafia_no_net og bruke denne som standard! Hvis du vil endre dette, så må du endre en del script.

Når dette er gjort, så må du enten gå inn på PHPMyAdmin eller kjøre inn SQL spørring mot databasen via et annet program.
Kjør inn følgende spørring:

`INSERT INTO mafia_no_net.users(user,pass,mail,status,profile,modgrunn,modav,ip,regip,reghostname,hostname,lastdato,regdato,note,vervetav,kodehem) VALUES('Admin',MD5(SHA1("Admin")),'webserver.local','1','','','','','','','',UNIX_TIMESTAMP(),UNIX_TIMESTAMP(),'',0,'');`

Ignorer feil som oppstår, men påse at brukeren er opprettet.
Status er den som bestemmer hva brukeren er i spillet, 1 i dette tilfellet er administrator.

Du skal nå kunne logge inn via [LocalHost](http://localhost) med brukernavnet Admin og passordet du satt ovenfor.
Hvis det oppstår feil, bruk Chrome sitt "inspect" verktøy og gå på fanen "Network". Dette er et nyttig verktøy for å sjekke hva som sendes når du prøver å logge inn.