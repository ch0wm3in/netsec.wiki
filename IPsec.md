# SITE 1 P1

Vores Site-to-Site IPsec er sat op på følgende måde Phase 1:

![](https://i.imgur.com/Z5xl6tr.png)

De markerede områder er noget vi har ændret selv, blandt andet encryption algorithm, har vi ændret på da den pr default sætter sig til SHA1, som vi nok alle ved ikke er specielt sikkert længere, da det kan bruteforces nemmere. 

Key exchange version, skal matche modpart, den er ikke bagud kompatibel.

Remote gateway, siger sig selv. Dette er modpartens (som regel) WAN facing IP.

Authentication, benytter vi os af PSK som er en forhåndsdelt secret. Det vil sige at man skal gemme koden man benytter og plotte den ind i SITE 2 opsætningen senere hen.

# SITE 1 P2

![](https://i.imgur.com/Z5xl6tr.png)

I Phase 2, efter authentication definerer man hvilke subnets der er local og remote, dette vil som regel være omvendt modsat. 

Under encryption algorithms har vi valgt at gå med AES-GCM, dette betyder for det første at vi **IKKE** skal benytte os af en hash algorithm da det er indbygget, udover det, er der bedre performance i GCM end noget andet da vi så kan benytte os af AES-NI instruktions sættet i Vore i7 cpu'er som markant forbedre throughput over IPsec tunnellen, da kryptering som udgangspunkt gør hastigheden langsommere. 




# SITE 2 P1 og P2


Her vil det næsten være samme opsætning bortset fra 

* Remote gateway IP
* Local og Remote subnet skal byttes rundt på hinanden. 