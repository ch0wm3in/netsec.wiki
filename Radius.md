# Radius Server
I dette projekt har vi implementeret 2 Radius serverefor at kunne logge på netværksenheder ved at bruge Windows credentials.
Disse er sat op med én på hver lokation og hver fungere kun som server for sin egne lokation. Ideelt set ville vi sætte dem op til at være redundante, men vi valgte ikke at fokusere på dette på grund af tid. Dog er det ikke noget der bør tage meget længere tid da vi har en Site-to-Site VPN forbindelse.

## Setup
Vi bruger vores Microsoft ADDS servere (ADRA01, ADRA02) for bruger databasen og sætter en Network Policy Server (NPS) op på denne. 
Da vi bruger disse Radius servere til vores Switches og vores PFSense skal der laves nogle forskellige policies som gør det lidt mere avanceret men ikke meget. Hvordan dette sættes op kommer lidt senere i dette afsnit.

### Windows Server (NPS)
Windows server har en indbygget Radius server funktion der hedder Network Policu Server. Denne funktion bruger vi til at lave denne Radius server.

1. Først installere vi de nødvendige Roller og Features. 
Her installere vi "Active Directory Domain Services" og "Network Policy and Access Services" som vi vil bruge til bruger adgang og Radius.

2. Når disse er installeret, opsætter vi et domæne for at kunne synkronisere bruger databasen mellem de 2 servere. ADRA01 bliver primær domain controller og oprettes først. Efter den er oprettet tilføjes ADRA02 til det existrende domæne og bliver promoted til domain controller. 

3. Efter vi har fået Domænet sat op oprettes eventuelle ønskede brugere og grupper til opsætningen af Radius adgangen. 
For nemhedens skyld har vi brugt Gruppen "Domain Admin" som gruppen der får adgang til at logge på netværksenhederne. Der er oprettet en bruger til os hver dom har adgang til domain admin gruppen. Idelt ville man have specifike grupper til de forskellige login typer. Dog er både PFSense og Cisco Switchene netværksudstyr og ville muligvis være i samme gruppe. men en spicifik gruppe til disse kunne evnetuel være "Cisco-Admins" og "PFSense-Admins".

4. Når de ønskede brugere og grupper er oprettet kan man begynde at opsætte radius serveren.
Det første man skal gøre under denne opsætning er at registrere serveren i domænet ved at højre klikke på NPS (local), som vist på nedestående billede.

[<img src="https://i.imgur.com/iOjvxcNl.png">](https://i.imgur.com/iOjvxcNl.png)

5. Efter serveren er registreret i domænet tilføjes en "Radius Client" Med et Navn "Friendly name" der bedst identificere enheden der skal forbinde. Herefter tilføjes IP-Adressen på enheden der kommer til at forbinde til serveren. Denne IP-adresse kan enten være en spicifik adresse eller et range af adresser. En spicifik adresse skrives bare som "172.16.100.1" (Som vi har brugt) eller for et range af adresser kan det defineres som "172.16.100.0/24" eller "172.16.0.0/16" alt efter ens opsætning og hvad man har brug for. Jo færre adresser man tilføjer som har adgang jo bedre og sikre er det. Se billede nedenfor for denne opsætning (Klik for større billede)

[<img src="https://i.imgur.com/0z1JyHMm.png">](https://i.imgur.com/0z1JyHM.png)

6. Efter man har tilføjet de ønskede Radius Clienter, opsættes en "Network Policy". Hvor Radius Clienter spicificere hvilke IP-Adresser der har adgang, så skal man i sin policy spicificere hvem der har adgang samt, hvilke rettigheder de skal have på enheden.
Det er er vi bruger gruppen "Domain admins" til at 

