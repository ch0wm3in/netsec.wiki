# Initial setup

Når man har bootet og fulgt installationen af Pfsense fra et medie af, skal man som udgangspunkt opsætte 2 zoner.
WAN og LAN

Man vil på shell blive præsenteret for en guided opsætning som spørger efter hvilket interface der hvad. 

![](https://www.christofvg.be/2019/01/12/pfSense-on-Azure-Part-2-Install-pfSense/pfSense%20configuration%202.png)

Pr. default vil WAN prøve at trække en IP via DHCP, dette kan først ændres senere.

Efter ovenstående sætter man LAN zonen op, her vil den pr. default sætte 192.168.1.0/24 som standard subnet, og give en DHCP service hertil. 
Dette kan også først ændres efter initial setup. 

# IP Scopes

Som det første kører vi 172.16.0.0/12 subnet i begge sites, som så er yderligere subnettet til 172.16.0.0/16 til Site 1, og 172.17.0.0/16 til Site 2.
Vi har valgt ikke at give hvert VLAN en Zone på Firewall, derfor kører ting som Monitornet/Managment net, Klient net og Server net via LAN zonen, hvis de eksempelvis skal ud på Internettet, dog vil pakker aldrig nå Firewall hvis der routes imellem disse subnets, da det håndteres af vores Layer 3 switches.(Dette gælder ikke DMZ!)

For at kunne få disse subnets ud af PF eller over til andres steder, skal de defineres som regel.
Under hver zone på PFsense, har man en zone hvor i der kan laves regler, ligesom man kender det fra Cisco ACL, vil der være implicit deny, hvis ingen regel matcher. 

![](https://i.imgur.com/dn1dZBF.png)

I ovenstående regel har vi tilladt 172.16.0.0/16 net udfra LAN zonen, som er linket til et fysisk interface der går i 172.16.10.0/24 net.

Her er PF01 sat som 172.16.10.1, og så har SW01 et Routing-SVI med IP 172.16.10.2

SW01 har Connected-locally router imellem VLAN's og PF01 som gateway-of-last-resort. 

På PF01, har vi lavet statiske ruter ind til de subnets den ikke selv router
![](https://i.imgur.com/U4OBkig.png)

# DMZ

Vores DMZ zone er et fysisk interface på PF01 med ip adresse 172.16.66.1
Webserveren er fysisk over på en anden bare-metal host end pf01, måden hvorpå vi så har fået disse ført logisk sammen på, er ved at vi har lavet et trunk link op til Host 2, vi har så gjort Hosten opmærksom på at det er et trunk link og så kan vi så konfigurere de virtuelle netværkskort til at "tagge" trafikken, dette er selvfølgelig noget der bliver sat i bare-metal host og ikke i selve operativ systemet.

Fra zonen af opretter vi regler som dette:
![](https://i.imgur.com/IYMOpVI.png)

Den første opretter laver et "pass" på en regel om at hosts i DMZ nettet godt må kontakte DNS service på modsatte interface. 

Næste regel laver et "inverse" match som basically betyder "anything but this" hvilket vil sige vi opretter et "pass" regel hvor at den tillader alt bortset fra en ip list hvor alle RFC1918 adresser er defineret. 

Da en PFsense firewall er statefull, vil udefrakommende hosts sagtens kunne kontakte den og den svare tilbage men aldrig omvendt. 

