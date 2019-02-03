## Free

Laten we beginnen met een simpel request: zoeken op _Sint Jansstraat 4 Groningen_. 

De waarde van de parameter `q` bevat de tekst waarop we willen zoeken. In dit geval het adres van het provinciehuis in Groningen.

Query parameters:
``` 
    q:     Sint Jansstraat 4 Groningen
```

Request:     
[https://geodata.nationaalgeoregister.nl/locatieserver/v3/free?q=Sint Jansstraat 4 Groningen](https://geodata.nationaalgeoregister.nl/locatieserver/v3/free?q=Sint%20Jansstraat%204%20Groningen)

:arrow_forward: Stuur bovenstaand request naar LocatieServer en bekijk het antwoord dat je terugkrijgt. Wat valt je op?

LocatieServer heeft tien zoekresultaten teruggestuurd. Ieder resultaat heeft een score. Het resultaat met de hoogste score staat bovenaan. Het is een weg, en niet het adres waar we naar op zoek waren! Dat verschijnt pas als derde in de lijst. Hoe kan dit?

LocatieServer doorzoekt meerdere bronnen:
* BAG: Basisregistratie Adressen en Gebouwen,
* NWB: Nationaal Wegen Bestand,
* BAG/NWB: BAG openbare ruimtes die gekoppeld zijn met NWB wegen,
* DKK: Digitale Kadastrale Kaart,
* Bestuurlijke Grenzen,
* CBS: Centraal Bureau voor de Statistiek,
* HWH: Het Waterschapshuis.

De eerste twee zoekresultaten van het vorige request waren wegen uit BAG/NWB.

Met `fq` kunnen we een filter query opgeven. Het default filter is `type:(gemeente OR woonplaats OR weg OR postcode OR adres)`. We kunnen ook zelf een filter opgeven en afdwingen dat LocatieServer alleen adressen retourneert.

Met `rows=1` geven we aan dat we alleen het resultaat met de hoogste score willen ontvangen.

Query parameters:
``` 
    q:     Sint Jansstraat 4 Groningen 
    fq:    type:adres
    rows:  1 
```

Request:     
[https://geodata.nationaalgeoregister.nl/locatieserver/v3/free?q=Sint Jansstraat 4 Groningen&fq=type:adres&rows=1](https://geodata.nationaalgeoregister.nl/locatieserver/v3/free?q=Sint%20Jansstraat%204%20Groningen&fq=type:adres&rows=1)

:arrow_forward:  Maak een request om het antwoord te vinden op de vraag: Hoeveel woonplaatsen zijn er in Nederland met de naam Hoogeveen?

LocatieServer vindt ook resultaten zonder _exacte_ match.

Query parameters:
``` 
    q:     St Jansstr 4 Groningen 
    fq:    type:adres
    rows:  1 
```

Request:     
[https://geodata.nationaalgeoregister.nl/locatieserver/v3/free?q=St Janstr 4 Groningen&fq=type:adres&rows=1](https://geodata.nationaalgeoregister.nl/locatieserver/v3/free?q=St%20Janstr%204%20Groningen&fq=type:adres&rows=1)

De score van het eerste zoekresultaat daalt weliswaar van 35.6 naar 21.6, maar ondanks dat de straatnaam is afgekort, vinden we nog steeds het juiste adres. 

We kunnen ook zoeken op postcode en huisnummer.

Query parameters:
``` 
    q:     9712JN 4 
    fq:    type:adres
    rows:  1 
```

Request:     
[https://geodata.nationaalgeoregister.nl/locatieserver/v3/free?q=9712JN 4&fq=type:adres&rows=1](https://geodata.nationaalgeoregister.nl/locatieserver/v3/free?q=9712JN%204&fq=type:adres&rows=1)

Met de `fl` parameter kunnen we de attributen in het zoekresultaat beperken.

Query parameters:
``` 
    q:     9712JN 4 
    fq:    type:adres
    fl:    weergavenaam, buurtnaam, score
    rows:  1 
```

Request:     
[https://geodata.nationaalgeoregister.nl/locatieserver/v3/free?q=9712JN 4&fq=type:adres&fl=weergavenaam, buurtnaam, score&rows=1](https://geodata.nationaalgeoregister.nl/locatieserver/v3/free?q=9712JN%204&fq=type:adres&fl=weergavenaam,%20buurtnaam,%20score&rows=1)


