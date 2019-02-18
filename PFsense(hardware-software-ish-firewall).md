# Initial setup

Når man har bootet og fulgt installationen af Pfsense fra et medie af, skal man som udgangspunkt opsætte 2 zoner.
WAN og LAN

Man vil på shell blive præsenteret for en guided opsætning som spørger efter hvilket interface der hvad. 
--Billede her--

Pr. default vil WAN prøve at trække en IP via DHCP, dette kan først ændres senere.

Efter ovenstående sætter man LAN zonen op, her vil den pr. default sætte 192.168.1.0/24 som standard subnet, og give en DHCP service hertil. 
Dette kan også først ændres efter initial setup. 

# Vores ændringer