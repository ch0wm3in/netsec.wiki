# Netværks overvågning
Som overvågnings tool til dette projekt har vi valgt at bruge PRTG. PRTG er let at sætte op og understøtter flere forskellige funktioner, deriblandt Syslog.

## PRTG
PRTG er kort sagt et overvågnings værktøj der kan overvåge netværket uden at der er brug for at installere en agent på de maskiner man vil overvåge. 
Den har mulighed for at auto discover, og dette starter den med som det første når den er installeret. Herefter kan man selv sætte enheder op i PRTG som man kan bede den om at autodiscover på også, eller sætte dem manuelt op med de sensorer man har brug for. 

### Opsætning
For at sætte PRTG op kan man logge på deres egen hjemmeside og [downloade](https://www.paessler.com/download/prtg-download) programmet, hvorefter man installere det på en Windows server.

Installationen er hurtig og let og efter det er installeret begynder den på at autodiscover som nævnt tidligere.  
Med det ovenstående download link får man en trial nøgle hvor man kan sætte sine enheder op med. Indtil denne 30 dages trial er over har man et uendelig antal sensorer man kan bruge, men den gratis version af programmet begrænser en til kun 100 sensorer.

Billede af vores setup kan ses nedenfor. på dette billede kan man se nogle af vores netværks enheder og servere. Umiddelbart er de advarsler der ses på billedet på grund af Certifikat mangler som vi har valgt at ignorere til dette projekt.
Nogle af enhederne har mange sensorer 20+ hvor andre har meget få. Her skal man ind og vurdere hvad der er vigtig for firmaet at overvåge.  
[<img src="https://i.imgur.com/IrmGLzd.png">](https://i.imgur.com/IrmGLzd.png)  
Efter den den normale og lette installation, er det op til en selv og indstille systemet efter behov. 
En indstilling vi har lavet i dette tilfælde er at vi har lavet en Syslog Receiver, som kan modtage alle Syslog beskeder der bliver sendt til serveren, men mere om det senere. 
Vi har med PRTG oplevet at det har været langsom at arbejde med, men er sikker på at dette er på grund af begrænsede resurser da vi visualisere på skolens hardware. 

## Network Time Protocol "NTP"
Med opsætning af vores PFSense følger der automatisk en NTP server med som man kan bruge. Denne PFSense har vi sat op til at hente tiden fra dk.pool.ntp.org. 
Herefter har vi brugt vores PFSense som NTP server til vores Switches så tiden passer på de Syslog beskeder der kommer ind til vores PRTG server.
#### Billede af NTP på PFSense:  
[<img src="https://imgur.com/aeQ1ht5.png">](https://imgur.com/aeQ1ht5.png)

For at sætte switchen op med en til at modtage tid er det vigtigt at man fortæller den noget information omkring sommer tid og tidszone. Dette sættes op med følgende 2 kommandoer:  
`clock summer-time CEST recurring last Sun Mar 02:00 last Sun Oct 03:00` _Indstilling af summertid_  
`clock timezone CET 1` _Indstilling af tidszone_  
Efter disse informationer er sat op, mangler man bare følgende kommando for at førdiggøre NTP opsætningen:  
`ntp peer 172.16.10.1` _Opkoling til NTP server_  
Herefter er NTP sat op på switchen og tiden skulle nu gerne passe så fremt sommertid og tidszone er sat rigtigt op.  

## Syslog
For at lave en Syslog server har vi opsat en sensor på vores PRTG server. Denne Syslog server lytter på port 514 som set nedenfor. Som standard står den til at fjerne data der er ældre end 32 dage. Dette har vi sat til 6 timer for ikke at enden med at vores drev bliver fyldt for hurtigt.

[<img src="https://i.imgur.com/7RCA67y.png">](https://i.imgur.com/7RCA67y.png)  
Udover at vælge hvor langt tid den skal gennem filerne og hvilken port den skal lytte på kan man også opsætte hvilke beskeder den skal gemme og hvilke af disse skal give advarsler og alarmer (Se nedenfor).
[<img src="https://i.imgur.com/rPs7pjO.png">](https://i.imgur.com/rPs7pjO.png)  

I forbindelse med vores sikkerheds opsætning på Cisco udstyrret har vi inkluderet at den skal logge ændringer via kommandoen, `ip ssh logging events`. Med en Syslog receiver sat op og Cisco enheden er sat til at logge, så er vi klar til at sætte Cisco udstyret op til at sende denne logning til vore Syslog server, dette gøres på følgende måde:
`logging 172.16.90.10` _Sætter Logning på vores PRTG server, på standard port 514_  
`logging trap 7` _Specificere at den skal logge alle 8 typer af meddelelser 0-7_  
`service timestamps log datetime localtime` _Sætter enheden til at sende dato med_  
Efter dette er sat op på Cisco enheden sender den nu Syslog meddelelser til PRTG serveren og logger det således:  
[<img src="https://i.imgur.com/RCFZ7Fo.png">](https://i.imgur.com/RCFZ7Fo.png) 