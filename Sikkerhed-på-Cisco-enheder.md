# Sikkerheds "Features" på Cisco IOS enheder  
Best practise på netværksenheder er at afgrænse adgangen så meget som muligt så man ikke for uautoriserede personer på netværket. Dette gøres for at undgå Crackere eller andre personer med malicious intentioner får adgang til følsome filer, hvad end der er personfølsomme informationer eller virksomheds kritiske informationer der kan give konkurenter et forspring.

Da netværket er "First line of Defence" er dette et vigtigt sted at sørge for at sikkerheden er som den skal være.

1. Det første vi sætter op som sikkerhed er adgangskode til Exec mode, en bruger, Authentication og Autohorization.  
Først bruger vi kommandoen `Enable Secret **ønsket_adgangskode**` til at sikre vores Exec mode. Adgangskoden her er efter eget valg og er vigtig at dokumentere et sikkert sted så man altid kan komme ind på enheden. Som andet skridt opsættes en lokal bruger som man kna bruge til at forbinde via SSH når dette er sat op.  
Vi bruger kommandoen `Username **Admin** Priveledge **15** Secret **ønsket_adgangskode**` som giver en bruger ved navn "admin" priveledge 15 på cisco enheden som er den højenste adgang man kan få. Igen er det vigtigt at gemme koden et sikkert sted.
Efter adgangskode og bruger er sat op, opsættes AAA på følgende måde.  
`aaa new-model` _Enabler AAA access kontrol_  
`aaa authentication login default local` _Denne kommando specifisere en "default" liste over autoriserings metoder der bruges, rækkefølgen der kommer efter default er den rækkefølge der bruges. i dette tilfælde bruges login som referere til den lokale database._  
`aaa authentication login CONSOLE none` _Denne spicificere at gruppen CONSOLE ikke bruger authentication, den forbinder til enheden før Exec mode som herefter er sikret med adgangskode._ 
`aaa authorization exec default local` _Åbner enhedens Exec mode hvis brugeren har adgang til dette_  
`aaa session-id common`  
Når dette er sat op vil man blive bedt om adgangskode når man forsøger at åbne Exec mode og er klar til at forbinde via SSH når det er sat op. (Se udsnit af Running Config nedenfor.)  
[<img src="https://i.imgur.com/TUHgeIk.png">](https://i.imgur.com/TUHgeIk.png)

2. Nu er enheden sikret mest basalt, hvorefter vi opsætter enhedens navn og dets domæne. med følgende kommandoer:  
`hostname **Switch_name**`  
`ip domain-name **domain_name**`  

3. Som det næste sikre vi adgangskoder for at stå som "clear text" i config, vi opsætter ACL og console/VTY lines samt Banner.  
Kommandoen `service password-encryption` sørger for at alle kommandoer der bruger "Password" som parameter, at denne ikke står som læselig tekst i konfigurationen så en kode som Cisco kunne komme til at se sådanne ud: "$1$wBK/$YdLBccl4CXeaGFEtMEQWS0"  
Herefter opsættes en Access liste til brug af SSH så dette kun er tiladt på godkendte subnet. Vi bruger extended for at specificere protokollen der bruges i dette tilfælde bruge vi "TCP" ACL sættes op med kommandoerne nedenfor.
`ip access-list extended VTY-SSH` _VTY-SSH er et selv valgt navn som bruges til at sikre SSH adgang_  
` permit tcp 172.16.99.0 0.0.0.255 any eq 22` _Tillader management subnettet på site 1_  
` permit tcp 172.17.99.0 0.0.0.255 any eq 22` _Tillader management subnettet på site 2_  
[<img src="https://i.imgur.com/WoTnyYl.png">](https://i.imgur.com/WoTnyYl.png)  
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
Til sidst sættes banneren op. Denne sættes op for at give en besked nrå der logges på men yder ikke noget spicielt sikkerhed. Dette sættes op med følgende kommando:  
`banner login ^` _Login bruges for at vise banneren ved SSH login, "^" starter banner indholdet_  
`--------------------------------------` _ønsket indhold_  
`---  !! No Unauthorised Access !!  ---` _ønsket indhold_ "Mellemrum mangler" 
`---  !!      User: Admin       !!  ---` _ønsket indhold_ "Mellemrum mangler"  
`--------------------------------------^` _ønsket indhold + "^" slutter banner indholdet_  
Tegnet "^" kan være hvilket som helst tegn så længe den ikke indgår i Banner indholdet.  
Outputtet ser sådanne ud:  
[<img src="https://i.imgur.com/J9Tbw1P.png">](https://i.imgur.com/J9Tbw1P.png)  

4. 