# Initial setup

Som det første skal man installere suricata som en ekstra package, da den ikke er installeret pr default.

Dette gøres via Web-gui under System -> Package manager. 

Vores er installeret her som man kan konstatere:

![](https://i.imgur.com/qXbro5F.png)


# Vores opsætning

Efter vi har kørt vores DMZ zone op, har vi placeret en Ubuntu Virtuel maskine i Zonen.
Herpå har vi sat Apache op på med en standard eksempel side.

Suricata overvågningen er sat op til at overvåge WAN interfacet.

![](https://i.imgur.com/6u2fPby.png)

Som udgangspunkt, laver man enten sine egne regler/signatures eller benytter sig af andres. 
Vi har valgt at benytte os af ETopen pakken som blive opdateret løbende, med de seneste trusler.

![](https://i.imgur.com/hEBGWZT.png)


Under Categories på interfacet, har vi valgt at enable dette rule set 

![](https://i.imgur.com/wbowAW0.png)


Nedenstående regel er enabled, som den er nu vil den bare alert(IDS mode)

![](https://i.imgur.com/95tAbMa.png)


For at få reglen i IPS mode gøres følgende:

![](https://i.imgur.com/FcgXGfy.png)



![](https://i.imgur.com/9NAVQQM.png)


Reglen blocker nu hvis man prøver at eksekvere følgende Cross-site scripting forsøg i url på sin browser udefra

`http://[target]/imc/login.jsf?loginForm%3a_link_hidden_=&javax.faces.ViewState=%3C/textarea%3E%3Cscript%3Ealert(1)%3C/script%3E`


Dette er testet og virker meget fint

![](https://i.imgur.com/v6oJXmP.png)