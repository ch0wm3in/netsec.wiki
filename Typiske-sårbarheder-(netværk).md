# CAM tabel angreb

## Scenarie

En god switch holder en cam tabel over kendte mac adresser og associere dem med en port. Hvis en potentiel hacker, laver et program til at skifte MAC-adresser mange gange i sekundet, vil vedkommende kunne fylde cam tabellen meget hurtigt op, og derved få switchen til at gå i flood mode samt at den bliver meget varm. 


## Udbedring
Best-practice i dette tilfælde ville være at sætte port sikkerhed op på alt der har med klienter at gøre, dvs. at eksempelvis få sticky mac op at køre med begrænsning på hvor mange gange adressen må skifte i et tidsinterval.
Hvis port security udløses, går porten i error tilstand og derved vil den potentielle hacker ikke kunne komme videre derfra. 


# DTP spoofing

## Scenarie
I dette tilfælde kan en hacker få lov til at sætte en dtp enabled port til at gå i trunking tilstand, såfremt at den er i dynamic desireable eller auto, hvilket vil sige at hackeren nu har adgang til native vlan, hvor han nu eksempelvis kan undgå ACL's som var sat på hans gamle VLAN for at undgå han kom i kontakt med et andet givent vlan.

## Udbedring

Slå DTP fra på alt der har med klienter at gøre.



# Ubrugte porte

## Scenarie
IT manden har glemt at slå nogle ubrugte porte fra, som pr default var i native vlan 1 samt at de havde dtp slået til. 
Hackeren har nu ubegrænset adgang over forskellige vlans.

## Udbedring
Slå ubrugte porte fra, og sæt dem over i et "blackhole" vlan.




