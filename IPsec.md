# SITE 1 P1

Vores Site-to-Site IPsec er sat op på følgende måde Phase 1:

![](https://i.imgur.com/Z5xl6tr.png)

De markerede områder er noget vi har ændret selv, blandt andet encryption algorithm, har vi ændret på da den pr default sætter sig til SHA1, som vi nok alle ved ikke er specielt sikkert længere, da det kan bruteforces nemmere. 

Key exchange version, skal matche modpart, den er ikke bagud kompatibel.

Remote gateway, siger sig selv. Dette er modpartens (som regel) WAN facing IP.

Authentication, benytter vi os af PSK som er en forhåndsdelt secret. Det vil sige at man skal gemme koden man benytter og plotte den ind i SITE 2 opsætningen senere hen. 




