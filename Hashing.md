# Hashing

Hashing wordt gebruikt om wachtwoorden in op te slaan. Hierbij wordt het wachtwoord opgeslagen in een hash. Wanneer er ingelogd wordt, wordt de hash van het wachtwoord vergeleken met de hash in de database. Je kan dus controleren of iemand het juiste wachtwoord ingevoerd hebt zonder dat wachtwoord opgeslagen is.

## MD5 hashing

MD5 hashing heeft altijd een 128bit code uit als output genereren. Ook mogen twee verschillende files nooit dezelfde hash genereren. Een MD5 hash is ook herbruikbaar, dat wil zeggen dat een gehashte file of tekst altijd dezelfde hash genereren. De hash is ook niet terug te draaien.

![hashen](images/hashing.png)

## SALT

Salt is a fixed-length cryptographically-strong random value that is added to the input of hash functions to create unique hashes for every input, regardless of the input not being unique. A salt makes a hash function look non-deterministic, which is good as we don't want to reveal password duplications through our hashing (Auth0, 2018).

![salting](images/salting.png)

Zoals in de afbeelding hierboven te zien is, wanneer je gebruik maakt van een salt kan je geen twee de zelfde hashes hebben. Omdat de salt dus telkens anders is maakt het niet uit of mensen te zelfde wachtwoorden hebben. De geadviseerde lengte van een goede salt is 11 bytes. Binnen Bcrypt is de default 10, hierom heb ik binnen mijn applicatie de salt op de default gelaten.

bronnen:

Hoeve, A. (2017, 24 maart). Hoe werkt encryptie en hashing? Geraadpleegd op 16 april 2020, van https://www.byte.nl/kennisbank/onderhoud/gegevens-beveiligen-met-encryptie-en-hashing

Adding Salt to Hashing: A Better Way to Store Passwords. (2018, 3 mei). Geraadpleegd op 15 april 2020, van https://auth0.com/blog/adding-salt-to-hashing-a-better-way-to-store-passwords/

https://www.npmjs.com/package/bcrypt

Traversy Media. (2018). Node.js With Passport Authentication | Full Project [Videobestand]. Geraadpleegd van https://www.youtube.com/watch?v=6FOq4cUdH8k&t=3923s
