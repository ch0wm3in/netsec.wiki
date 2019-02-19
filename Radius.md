# Radius Server
I dette projekt har vi implementeret 2 Radius serverefor at kunne logge på netværksenheder ved at bruge Windows credentials.
Disse er sat op med én på hver lokation og hver fungere kun som server for sin egne lokation. Ideelt set ville vi sætte dem op til at være redundante, men vi valgte ikke at fokusere på dette på grund af tid. Dog er det ikke noget der bør tage meget længere tid da vi har en Site-to-Site VPN forbindelse.
Under forklaring af opsætningen kigger vi kun på Site 1 som eksempel. Den samme opsætning vil skulle opsættes på Site 2 til den sites server med rette IP-adresser. 

## Setup
Vi bruger vores Microsoft ADDS servere (ADRA01, ADRA02) for bruger databasen og sætter en Network Policy Server (NPS) op på denne. 
Da vi bruger disse Radius servere til vores Switches og vores PFSense skal der laves nogle forskellige policies som gør det lidt mere avanceret men ikke meget. Hvordan dette sættes op kommer lidt senere i dette afsnit.


### Windows Server (NPS)
Windows server har en indbygget Radius server funktion der hedder Network Policy Server. Denne funktion bruger vi til at lave denne Radius server.

1. Først installere vi de nødvendige Roller og Features. 
Her installere vi "Active Directory Domain Services" og "Network Policy and Access Services" som vi vil bruge til bruger adgang og Radius.

2. Når disse er installeret, opsætter vi et domæne for at kunne synkronisere bruger databasen mellem de 2 servere. ADRA01 bliver primær domain controller og oprettes først. Efter den er oprettet, tilføjes ADRA02 til det eksistrende domæne og bliver promoted til domain controller. 

3. Efter vi har fået Domænet sat op oprettes eventuelle ønskede brugere og grupper til opsætningen af Radius adgangen. 
For nem hedens skyld har vi brugt Gruppen "Domain Admin" som gruppen der får adgang til at logge på netværksenhederne. Der er oprettet en bruger til os hver dom har adgang til domain admin gruppen. Idealt ville man have specifikke grupper til de forskellige login typer. Dog er både PFSense og Cisco Switchene netværksudstyr og ville muligvis være i samme gruppe. men en specifik gruppe til disse kunne eventuel være "Cisco-Admins" og "PFSense-Admins".

4. Når de ønskede brugere og grupper er oprettet kan man begynde at opsætte radius serveren.
Det første man skal gøre under denne opsætning er at registrere serveren i domænet ved at højre klikke på NPS (local), som vist på nedenstående billede.  
[<img src="https://i.imgur.com/iOjvxcNl.png">](https://i.imgur.com/iOjvxcNl.png)

5. Efter serveren er registreret i domænet tilføjes en "Radius Client" Med et Navn "Friendly name" der bedst identificere enheden der skal forbinde. Herefter tilføjes IP-Adressen på enheden der kommer til at forbinde til serveren. Denne IP-adresse kan enten være en specifik adresse eller et range af adresser. En specifik adresse skrives bare som "172.16.100.1" (Som vi har brugt) eller for et range af adresser kan det defineres som "172.16.100.0/24" eller "172.16.0.0/16" alt efter ens opsætning og hvad man har brug for. Jo færre adresser man tilføjer som har adgang jo bedre og sikre er det. Se billede nedenfor for denne opsætning (Klik for større billede)  
[<img src="https://i.imgur.com/0z1JyHMm.png">](https://i.imgur.com/0z1JyHM.png)

6. Efter man har tilføjet de ønskede Radius Clienter, opsættes en "Network Policy". Hvor Radius Clienter specificere hvilke IP-Adresser der har adgang, så skal man i sin policy specificere hvem der har adgang samt, hvilke rettigheder de skal have på enheden.
Det er her vi bruger gruppen "Domain admins" til at bestemme hvem der er autoriseret til at forbinde til vores netværksudstyr. Dette specificere vi under betingelser "conditions". Da vi både bruger Radius til at logge på vores PFSense og vores cisco switches, laver vi to policies.
[<img src="https://i.imgur.com/GiW1PHw.png">](https://i.imgur.com/GiW1PHw.png)  
Disse polisies er prioriteret fra top til bund, hvor hvis den rammer en policy som matcher ens betingelser, så går den ikke længere ned. Derfor har vi opsat endnu en betingelse under vores Cisco policy der bruger "Friendly Name" som er specificeret under Radius clienter. Ved at standardisere vores navne her kan man lave en general betingelse med et "?" på enden for at match flere enheder. Dette betyder i steder for at lave flere policies, hvor vi har en med "SW01" og en med "SW02" så laver vi en med "SW?" som matcher begge enheder.  
Efter "Conditions" fanen kommer man til Constraints, her har vi mulighed vor at bruge MS-CHAP-v2 på vores PFSense til at kryptere trafikken under autorisering. Dette er ikke en mulighed ved vores Cisco switches, så disse punkter er slået fra på vores policy til Cisco enhederne og i stedet er PAP,SPAP valgt i stedet.  
[<img src="https://i.imgur.com/KX6Mjzb.png">](https://i.imgur.com/KX6Mjzb.png)  
Grunden til at det ikke er muligt at bruge CHAP til denne forbindelse er at vi bruge VTY line, havde vi brugt PPP til at forbinde remotely til enhederne, kunne vi have brugt CHAP. Umiddelbart understøtter Cisco enheder ikke MS-CHAP/MS-CHAP-v2. Da denne forbindelse til netværksenhederne kun vil foregå i vores egne subnet og ikke bliver routet ud på internettet er dette ikke et stort problem.
Når constraints er sat op så mangler vi bare fanen settings hvor vi indstiller hvad Radius serveren sender til netværksenheden for at fortælle den at brugeren er autoriseret.
Her tager vi under "Standard" menu punktet og fjerner alle attributes som er standard og indsætter en ny.   
For PFSense indsættes en "Class" med værdien "admins" som matcher en gruppe på enhederne som giver adgang.
[<img src="https://i.imgur.com/pNPOlOz.png">](https://i.imgur.com/pNPOlOz.png)  
For Cisco Switches indsættes et "Service-Type" attribut med værdien "Login" hvorefter vi under "Vendor Specific" opsætter en attribut ved navn "Cisco-AV-Pair" Vendor "Cisco" og værdien "shell:priv-lvl=15". Denne værdi fortæller Cisco enheden at denne bruger har Priveledge level 15 som er den højeste mulige rettighed.  
[<img src="https://i.imgur.com/wUIO5i0.png">](https://i.imgur.com/wUIO5i0.png)  
Efter Radius Clients og Policies er sat op på serveren er den klar til at netværksenhederne sættes op.

### Netværksenheder
Efter serveren er sat op så er opsætningen på netværksenhederne simple.
Der er i bund og grund bare at indsætte Server IP-adresse og autoriserings metode så spm MS-CHAP-V2 og PAP. og så er man kørende, se nedenstående for mere detalje. 
#### Cisco enheder
Før man begynder at tilslutte enhederne til Radius sereren har vi sat dem op til SSHv2 som beskrevet i [Sikkerhed på Cisco enheder](https://github.com/ch0wm3in/netsec/wiki/Sikkerhed-p%C3%A5-Cisco-enheder) med AAA.
For det Radius specifikke har vi opsat følgende.  
[<img src="https://i.imgur.com/MWcrXWF.png">](https://i.imgur.com/MWcrXWF.png)  
Kommandoen `ip radius source-interface Vlan100`
bruges til at bestemme hvilket interface der bruges og dermed hvilken IP-adresse Radius serveren ser som Source adresse. Det er sat op for bed at kunne forudse hvilken adresse der skulle opsættes under "Radius Clients" under server opsætningen.  
Kommandoen `radius-server host 172.16.100.10 key "Shared Secret"` er brugt til opsætning af anden linje på ovenstående billede. Auth-port og acct-port er standard porte der bliver tilføjet hvis ikke der specificeres andet i kommandoen. Disse er legacy porte til Radius i fælge Microsoft.
Når disse kommandoer er opsat er enheden konfigureret til at kunne bruge Radius serveren men bruger den ikke før Group radius er tilføjet under AAA Authentication og Authorization.   
[<img src="https://i.imgur.com/kGvTqdP.png">](https://i.imgur.com/kGvTqdP.png)  
Den tidligere AAA opsætning fra [Sikkerhed på Cisco enheder](https://github.com/ch0wm3in/netsec/wiki/Sikkerhed-p%C3%A5-Cisco-enheder) fjernes (Bortset fra linjen med "CONSOLE none") og sættes herefter op med nøjagtig samme som på billedet.  
`aaa authentication login default group radius local`  
`aaa authorization exec default group radius local`

#### PFSense
For at autorisere med en PFSense enhed bruges den tidligere nævnede Class "admins" som er en indbygget standard gruppe i PFSense styresystemet. For at sætte en PFSense enhed op til at bruge en Radius server skal man ind under "System/User manager/Authentication Servers" og opsætte følgende. 
[<img src="https://imgur.com/bfOq0dG.png">](https://imgur.com/bfOq0dG.png)  

Efter dette er sat op skal man ind under "System/User manager/Settings" og vælge den opsatte server i stedet for Local Database for at den begynder at bruge sin Radius server. I vores tilfælde er det adra01 vi skulle vælge her som er navnet det blev indtastet ovenfor.
[<img src="https://i.imgur.com/ZZltYGX.png">](https://i.imgur.com/ZZltYGX.png)