# Sikkerheds "Features" på Cisco IOS enheder  
Best practise på netværksenheder er at afgrænse adgangen så meget som muligt så man ikke for uautoriserede personer på netværket. Dette gøres for at undgå Crackere eller andre personer med malicious intentioner får adgang til følsome filer, hvad end der er personfølsomme informationer eller virksomheds kritiske informationer der kan give konkurenter et forspring.

Da netværket er "First line of Defence" er dette et vigtigt sted at sørge for at sikkerheden er som den skal være.

1. Det første vi sætter op som sikkerhed er adgangskode til Exec mode, en bruger, Authentication og Autohorization.  
Først bruger vi kommandoen `Enable Secret **ønsket_adgangskode**` til at sikre vores Exec mode. Adgangskoden her er efter eget valg og er vigtig at dokumentere et sikkert sted så man altid kan komme ind på enheden. Som andet skridt opsættes en lokal bruger som man kna bruge til at forbinde via SSH når dette er sat op.  
Vi bruger kommandoen `Username **Admin** Priveledge **15** Secret **ønsket_adgangskode**` som giver en bruger ved navn "admin" priveledge 15 på cisco enheden som er den højenste adgang man kan få. Igen er det vigtigt at gemme koden et sikkert sted.
Efter adgangskode og bruger er sat op, opsættes AAA på følgende måde.  
`aaa new-model` _Enabler AAA access kontrol_  
`aaa authentication login default local` _Denne kommando specifisere en "default" liste over autoriserings metoder der bruges, rækkefølgen der kommer efter default er den rækkefølge der bruges. i dette tilfælde bruges login som referere til den lokale database._  
`aaa authentication login CONSOLE none`  
`aaa authorization exec default local` _Åbner enhedens Exec mode hvis brugeren har adgang til dette_  
`aaa session-id common`  
Når dette er sat op vil man blive bedt om adgangskode når man forsøger at åbne Exec mode og er klar til at forbinde via SSH når det er sat op. 

