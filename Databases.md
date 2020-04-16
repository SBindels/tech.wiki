# Databases

### MongoDB

Mongodb stores data in flexable JSON-like documents, so fields can vary form document to document and Data structures can be changed over time.
Because of that its easy to use.

#### local

Met een locale database staat alle data locaal op jou computer/laptop. Het voordeel hiervan is dat je geen internet connectie nodig hebt.

#### Database as a service

Met database as a service werk je vanuit de cloud, alle data binnen jou database is op een externe server opgeslagen. Hierbij werk je in Mongodb Atlas en heb je altijd een internet connectie nodig anders kan je niet verbinden met de database. Ik heb gekozen om te werken met MongoDB Atlas zodat mijn data in de cloud staat, tegenwoordig staat alles toch in de cloud en wordt het hosten van mijn webapplicatie ook de cloud gedaan. Daarnaast heeft Mongodb Atlas een backup en restore functie mocht er data verwijderd worden.

### Compass

MongoDB Compass is een GUI (graphical user interface) voor het visualiseren en organiseren van jou database. En kan je eenvoudig documents aanpassen, clonen of verwijderen. Naast Atlas gebruik ik ook Compass omdat het eenvoudig en snel in gebruik is.

##### dotenv

In dit bestand zet je informatie zoals de database url , wachtwoord en gebruikersnaam.
Dit bestand moet je wel in je `.gitignore` zetten.

### Bronnen:

https://www.mongodb.com/what-is-mongodb

https://www.quora.com/What-is-MongoDB-Compass

https://www.mongodb.com/products/compass
