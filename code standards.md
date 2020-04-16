# Code standards

Binnen dit onderzoek is er gekeken naar de schillende code standaarden van Airbnb, Google en Eslint.
Dit onderzoek is samen gedaan met Jenny Nijhof en Sam Slotenmaker.

## AirBnb

- Gebruik const voor alle referenties ipv var.
- Als een referentie kan veranderen gebruik let ipv var.
- Gebruik leterlijke syntax voor het man van Objecten.
  const item = {};
- Gebruik leterlijke syntax voor het maken van arrays
  const item = [];
- Om items toe toevoegen aan een array gebruikt array.push.
  someStack.push('dsjfkdhf');
- gebruik enkele quotes voor stings ''

## Google

- Variabele worden gedeclareerd door middel van const of let. Var word niet gebruikt.
- Elke variabele declaratie declareert maar een variabele, let a = 1, b = 2; word niet gebruikt.
- Gebruikt Literal voor Objects ({} or {a: 0, b: 1, c: 2}).
- Arrays gebruiken komma's als er een line break is.
- Gebruikt single quotes '' in plaats van "".

### Eslint

- Geen tabs, indentatatie zijn 4 spaties
- Dubbele quotes om strings
- gebruikt undefined nooit direct, check type of.
- operaters worden gescheiden met 1 spatie
- geen spaties tussen haakjes
- gebruik toevoegingen aan je comments als: TODO, HACK, XXX, FIXME, REVIEW
- gebruik var voor variabelen
- anoniem gebruik van functies kunnen objecten assignen of gebruikt worden in een andere functie
- Gebruik camelCase, begin met lowercase bij variable en met een hoofdletter bij een functie
- Constants worden in hoofdletters getypt
- Strict mode moet gebruikt worden in alle modules
- Gebruik haakjes om een comparison

## Bronnen:

https://github.com/airbnb/javascript

https://google.github.io/styleguide/jsguide.html

https://standardjs.com/
