# Templating engines voor project tech

## Handlebars

Het installeren van handlebars kan op 2 manieren:

![Handlebars-install](images/handlebars-install.png)

Binnen Handlebars gebruik je de `{{}}` tags om javascript te schrijven.

De language guide was onduidelijk en niet makkelijk te volgen. Daarom vond ik dit niet een beginner templating engine. Daardoor ben ik al snel verder gegaan naar andere template engines.

## PUG

Voor PUG is het installeren preces het zelfde als voor EJS

`npm install pug`

Ik vind zelf PUG erg verwarrend omdat je niet de normale HTML syntax hanteerd. Bijvoorbeeld als je een unordered list maakt in PUG

![PUG tags](images/pug.png)

Ik kan begrijpen waarom mensen pug heel handig en snel vinden alleen doe ik het voor nu liever op de symantisch correcte manier zoals hierboven.

## EJS

Voordat je EJS kan gebruiken als templating engine moet je deze eerst installeren met Node Packet Manager (NPM)

Dit doe je door dit commando in je terminal uit te voeren:

`npm install ejs`

![EJS tags](images/ejs-tags.png)

Met EJS kan je tussen de `<% %>` tags javascript schrijven zoals hieronder weergeven:

![EJS tags](images/ejs.png)

Voor mijn project ga ik ejs gebruiken omdat deze het meeste lijkt op html die ik altijd al schrijf.

bronnen:
Getting Started – Pug. (z.d.). Geraadpleegd op 20 maart 2020, van https://pugjs.org/api/getting-started.html

EJS (z.d). Geraadpleegd op 20 maart 2020, van https://ejs.co/#install

Handlebars. (z.d.). Geraadpleegd op 20 maart 2020, van https://handlebarsjs.com/
