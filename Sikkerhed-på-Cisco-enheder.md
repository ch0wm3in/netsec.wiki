# Sikkerheds "Features" på Cisco IOS enheder  
Best practise på netværksenheder er at afgrænse adgangen så meget som muligt så man ikke for uautoriserede personer på netværket. Dette gøres for at undgå Crackere eller andre personer med malicious intentioner får adgang til følsome filer, hvad end der er personfølsomme informationer eller virksomheds kritiske informationer der kan give konkurenter et forspring.

Da netværket er "First line of Defence" er dette et vigtigt sted at sørge for at sikkerheden er som den skal være.

## Adgangskode, Bruger & AAA  
Det første vi sætter op som sikkerhed er adgangskode til Exec mode, en bruger, Authentication og Autohorization.  
### Adgangskode
Først bruger vi kommandoen `Enable Secret "ønsket_adgangskode"` til at sikre vores Exec mode. Adgangskoden her er efter eget valg og er vigtig at dokumentere et sikkert sted så man altid kan komme ind på enheden. Som andet skridt opsættes en lokal bruger som man kna bruge til at forbinde via SSH når dette er sat op.  
### Bruger
Vi bruger kommandoen `Username "Admin" Priveledge "15" Secret "ønsket_adgangskode"` som giver en bruger ved navn "admin" priveledge 15 på cisco enheden som er den højenste adgang man kan få. Igen er det vigtigt at gemme koden et sikkert sted.
### AAA
Efter adgangskode og bruger er sat op, opsættes AAA på følgende måde.  
`aaa new-model` _Enabler AAA access kontrol_  
`aaa authentication login default local` _Denne kommando specifisere en "default" liste over autoriserings metoder der bruges, rækkefølgen der kommer efter default er den rækkefølge der bruges. i dette tilfælde bruges login som referere til den lokale database._  
`aaa authentication login CONSOLE none` _Denne spicificere at gruppen CONSOLE ikke bruger authentication, den forbinder til enheden før Exec mode som herefter er sikret med adgangskode._ 
`aaa authorization exec default local` _Åbner enhedens Exec mode hvis brugeren har adgang til dette_  
`aaa session-id common`  
Når dette er sat op vil man blive bedt om adgangskode når man forsøger at åbne Exec mode og er klar til at forbinde via SSH når det er sat op. (Se udsnit af Running Config nedenfor.)  
[<img src="https://i.imgur.com/TUHgeIk.png">](https://i.imgur.com/TUHgeIk.png)

## Navngivning  
Nu er enheden sikret mest basalt, hvorefter vi opsætter enhedens navn og dets domæne. med følgende kommandoer:  
`hostname "switch_name"`  
`ip domain-name "domain_name"`  

## Password Encryption, ACL, Lines & Banner  
Som det næste sikre vi adgangskoder for at stå som "clear text" i config, vi opsætter ACL og console/VTY lines samt Banner.  
### Password Encryption
Kommandoen `service password-encryption` sørger for at alle kommandoer der bruger "Password" som parameter, at denne ikke står som læselig tekst i konfigurationen så en kode som Cisco kunne komme til at se sådanne ud: "$1$wBK/$YdLBccl4CXeaGFEtMEQWS0"  
### ACL
Herefter opsættes en Access liste til brug af SSH så dette kun er tiladt på godkendte subnet. Vi bruger extended for at specificere protokollen der bruges i dette tilfælde bruge vi "TCP" ACL sættes op med kommandoerne nedenfor.
`ip access-list extended VTY-SSH` _VTY-SSH er et selv valgt navn som bruges til at sikre SSH adgang_  
` permit tcp 172.16.99.0 0.0.0.255 any eq 22` _Tillader management subnettet på site 1_  
` permit tcp 172.17.99.0 0.0.0.255 any eq 22` _Tillader management subnettet på site 2_  
[<img src="https://i.imgur.com/WoTnyYl.png">](https://i.imgur.com/WoTnyYl.png)  
### Console & VTY lines
Console sættes op på følgende måde:  
`Line Console 0` _Åbner Console config_  
` password **ønsked_adgangskode**` _Denne ville normalt være plain text uden service "password-encryption"_  
` logging synchronous` _"Nice to have" funkrion da den skifter linje efter den logger noget i CLi'en_  
` login authentication CONSOLE` _Specificere at den skal bruge listen CONSOLE til authentication_   
VTY Sættes op på følgende måde:  
`Line VTY 0 15` _Åbner config for alle 16 VTY linjer_  
` password **ønsked_adgangskode**` _Denne ville normalt være plain text uden service "password-encryption"_  
` logging synchronous` _"Nice to have" funkrion da den skifter linje efter den logger noget i CLi'en_  
` transport input ssh` _Gør at kun SSH forbindelser er tilladt_
` access-class VTY-SSH in` _Specificere at den skal bruge tidligere ACL til indgående forbindelser_  
Console og VTY ser sådanne ud i Config:  
[<img src="https://i.imgur.com/frKI9CH.png">](https://i.imgur.com/frKI9CH.png)  
### Banner
Til sidst sættes banneren op. Denne sættes op for at give en besked nrå der logges på men yder ikke noget spicielt sikkerhed. Dette sættes op med følgende kommando:  
`banner login ^` _Login bruges for at vise banneren ved SSH login, "^" starter banner indholdet_  
`--------------------------------------` _ønsket indhold_  
`---  !! No Unauthorised Access !!  ---` _ønsket indhold_ "Mellemrum mangler"  
`---  !!      User: Admin       !!  ---` _ønsket indhold_ "Mellemrum mangler"  
`--------------------------------------^` _ønsket indhold + "^" slutter banner indholdet_  
Tegnet "^" kan være hvilket som helst tegn så længe den ikke indgår i Banner indholdet.  
Outputtet ser sådanne ud:  
[<img src="https://i.imgur.com/J9Tbw1P.png">](https://i.imgur.com/J9Tbw1P.png)  

## SSHv2 & RSA Key
Efter vi nu har sikret enheden med adgangskode og bruger samt sikret VTY linjerne kan iv nu sætte SSH op. 
Det første vi skal have gjort her er at generere en RSA key. Her er det vigtigt at man har indtastet Hostname og ip domain-name, ellers vil det ikke virke.  
Denne generere vi med kommandoen `crypto key generate RSA` hvorefter man bliver bedt om at intaste det ønskede antal bits i dets modulus, det ser sådanne ud:  
[<img src="https://i.imgur.com/sjB4blK.png">](https://i.imgur.com/sjB4blK.png)  
Efter det ovenstående billede indtastes de 1024 hvor efter der genereres en nøgle.
Nu kan SSHv2 sættes op med nogle få kommandoer, og så skulle det være muligt at logge på via SSH.
Kommandoerne til at opsætte SSH er følgende:  
`ip ssh time-out 60` _Lukker forbindelser efter 60 sekunders inaktivitet Standard er 10 minutter_  
`ip ssh authentication-retries 2` _Specificere antallet af genforsøg til kode indtast, 3 er standard._  
`ip ssh logging events` _Logger forbindelses forsøg._  
`ip ssh version 2` _Version 2 er ikke standard men er mere sikker, og forslås at den sættes op._  
[<img src="https://i.imgur.com/HuCDuFc.png">](https://i.imgur.com/HuCDuFc.png)  
Ovenfor ses et eksempel på vores SSH setup hvor vi ikke har brugt `ip ssh time-out 60` da vi var træt af at skulle logge ind igen efter vi have været inde og undersøge noget, men best practice er at sætte denne op

## Access Afgrænsning & Port Security
Tidligere har vi sat op så selve netværksenheden er sikker for personer der forsøger at få adgang til den, men vi har ikke sikret selve netværket. 
For at sikre netværket bruger vi port security, samt forskellige best pratice konfigurationer på porte der ikke bliver brugt.

### Access afgrænsning.
1. Det første vi gjorde var at sikre alle porte som standrd.  
Dette gjorde vi ved at tage en range af interfaces og sætte dem om på følgende måde. (Både på FastEthernet og Gigabit Ethernet)
`interface range fastethernet 2/0/1-48` _åbner config for alle fastethernet porte, på en gang_  
`description Security Shutdown` _Dette er bare et lavel der giver hurtig overblik på interfacet_  
`switchport host` _Dette er en indbygget makro, der sætter interfacet til Access mode, spanning-tree portfast, og slukker for port channels._  
`Switchport mode access vlan 500` _Dette sætter interfacet i vlan 500 som vi har lavet til "sort hul"_  
[<img src="https://i.imgur.com/vDAJJQG.png">](https://i.imgur.com/vDAJJQG.png)  
2. Herefter difinere vi vores Access porte til det lokale client netværk. Vi skal nu bare ændre beskrivelsen og Vlan access som følgende:  
`interface range fastethernet 2/0/33-46` _Vores ønskede access porte_  
`description Client 10 Access` _Informere om at det er client access på VLAN 10_  
`switchport mode access vlan 10` _Tildeler vores interfaces til vlan 10_  
`no shutdown` _Åbner for porten til brug af clienter_  
Det vil komme til at se sådanne ud:  
[<img src="https://i.imgur.com/odIpQWn.png">](https://i.imgur.com/odIpQWn.png)  
3. Vores VLAN kan ses nedenfor med navn og status.  
[<img src="https://i.imgur.com/xTwc2Yp.png">](https://i.imgur.com/xTwc2Yp.png)  
Som der kan ses så har vi Vlan, 10,90,99,100,500,666 sat op. Vlan 99 er sat op på samme måde som VLAN 10 men med port security og vises i sektionen med port security. Som man kan se har vi navgivet vores VLAN 500 til Blackhole og denne er suspenderet. Dette betyder at man ikke kan få netværk hvis man sidder i en port med access til dette vlan, som en ekstra sikkerhed. VLAN 10,90,99,100 routes via SVI'er men VLAN 500,666 gør ikke. VLAN 666 er vores DMZ som derfor kører gennem vores Firewall for at begrænse adgangen derigennem.

### Port security
Port security bruges til at afgrænse hvilke clienter samt antallet af forskellige klienter der må få adgang til en port. Vi har sat port security op på vores management VLAN 99 access porte. disse porte er sat op på følgende måde:  
`interface range fastethernet 2/0/47-48` _Vores range af management access porte, begrænset til 2_  
`description Management Access` _Igen til lette at kunne overskue i Running config_  
`switchport access vlan 99` _Tildeler portene til VLAN 99_  
`switchport port-security` _Aktivere port security på portene_  
`switchport port-security maximum 10` _Begrænser antallet af Macadresser til 10_  
`switchport port-security mac-address sticky` _Sættes til dynamisk at gemme mac adresser._  
Når dette er sat op så er der port security, og mere sikkerhed på det lokale netværk.  
[<img src="https://i.imgur.com/WuuVgDF.png">](https://i.imgur.com/WuuVgDF.png)  
Ovenfor ses et eksempel på denne port-security opsætning og at der er 2 MAC adresser der er gemt på porten. 