# Netværksovervågning
Som overvågnings tool til dette projekt har vi valgt at bruge PRTG. PRTG er let at sætte op og understøtter flere forskellige funktioner, deriblandt Syslog.

## PRTG
PRTG er kort sagt et overvånings værktøj der kan overvåge netværket uden at der er brug for at installere en agent på de maskiner man vil overvåge. 
Den har mulighed for at auto discover, og dette starter den med som det første når den er installeret. Herefter kan man selv sætte enheder op i PRTG som man kan bede den om at autodiscover på også, eller sætte dem manuelt op med de sensore man har brug for. 

### Opsætning
For at sætte PRTG op kan man logge på deres egen hjemmeside og [downloade](https://www.paessler.com/download/prtg-download) programmet, hvorefter man installere det på en Windows server.

Installationen er hurtig og let og efter det er installeret begynder den på at autodiscover som nævnt tidligere.  
Med det ovenstående download link får man en trial nøgle hvor man kan sætte sine enheder op med. Indtil denne 30 dages trial er over har man et uendelig antal sensore man kan bruge, men den gratis version af programmet begrænser en til kun 100 sensore.

Billede af vores setup kan ses nedenfor. på dette billede kan man se nogle af vores netværks enheder og servere. Umiddelbart er de advarsler der ses på billedet på grund af Certifikat mangler som vi har valgt at ignorere til dette projekt.
Nogle af enhederne har mange sensore 20+ hvor andre har meget få. Her skal man ind og vurdere hvad der er vigtig for firmaet at overvåge. 
