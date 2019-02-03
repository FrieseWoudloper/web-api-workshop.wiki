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

LocatieServer vindt ook resultaten zonder _exacte_ match.

Query parameters:
``` 
    q:     St Jansstr 4 Groningen 
    fq:    type:adres
    rows:  1 
```

Request:     
[https://geodata.nationaalgeoregister.nl/locatieserver/v3/free?q=St Jansstr 4 Groningen&fq=type:adres&rows=1](https://geodata.nationaalgeoregister.nl/locatieserver/v3/free?q=St%20Jansstr%204%20Groningen&fq=type:adres&rows=1)

De score van het eerste zoekresultaat daalt weliswaar van 35.6 naar 21.6, maar ondanks dat de straatnaam is afgekort, vinden we nog steeds het juiste adres. 

We kunnen ook naar een adres zoeken op basis van postcode en huisnummer.

Met de `fl` parameter beperken we het aantal attributen in het zoekresultaat.

Query parameters:
``` 
    q:     9712JN 4 
    fq:    type:adres
    fl:    weergavenaam, buurtnaam, score
    rows:  1 
```

Request:     
[https://geodata.nationaalgeoregister.nl/locatieserver/v3/free?q=9712JN 4&fq=type:adres&fl=weergavenaam, buurtnaam, score&rows=1](https://geodata.nationaalgeoregister.nl/locatieserver/v3/free?q=9712JN%204&fq=type:adres&fl=weergavenaam,%20buurtnaam,%20score&rows=1)

Is er eigenlijk ook in Sint Jansstraat in Zuid-Holland? Laten we dat eens uitzoeken.

We breiden de `q` parameterwaarde uit met `provincienaam:Zuid-Holland` om aan te geven dat we alleen resultaten in deze provincie willen.

Met `fq=type:weg` geven we aan dat we op zoek zijn naar wegen.

Query parameters:
``` 
    q:     Sint Jansstraat AND provincienaam:Zuid-Holland
    fq:    type:weg
    fl:    weergavenaam, type, provincienaam, score
```

Request:    
[https://geodata.nationaalgeoregister.nl/locatieserver/v3/free?q=Sint Jansstraat and type:weg and provincienaam:Zuid-Holland&fl=weergavenaam, type, provincienaam, score](https://geodata.nationaalgeoregister.nl/locatieserver/v3/free?q=Sint%20Jansstraat%20and%20type:weg%20and%20provincienaam:Zuid-Holland&fl=weergavenaam,%20type,%20provincienaam,%20score)

Dit gaat niet goed! We krijgen weliswaar zoekresultaten terug, maar die liggen in Noord-Holland. Wat is er aan de hand?     
    
LocatieServer negeert het koppelteken in Zuid-Holland en beperkt de zoekopdracht tot provincies met 'Zuid' _of_ 'Holland' in de naam! Dit voorkomen we door de provincienaam tussen aanhalingstekens te plaatsen.

Query parameters:
``` 
    q:     Sint Jansstraat AND provincienaam:"Zuid-Holland"
    fq:    type:weg
    fl:    weergavenaam, type, provincienaam, score
```

Request:    
[https://geodata.nationaalgeoregister.nl/locatieserver/v3/free?q=Sint Jansstraat and type:weg and provincienaam:"Zuid-Holland"&fl=weergavenaam, type, provincienaam, score](https://geodata.nationaalgeoregister.nl/locatieserver/v3/free?q=Sint%20Jansstraat%20and%20type:weg%20and%20provincienaam:%22Zuid-Holland%22&fl=weergavenaam,%20type,%20provincienaam,%20score)

Er is dus géén Sint Jansstraat in Zuid-Holland.

LocatieServer negeert leestekens, diakrieten en hoofdletters. Straatnamen kunnen worden ingekort en postcodes mogen wel of geen spatie hebben, het maakt LocatieServer niet uit. Voor een aantal woonplaatsen kent LocatieServer synoniemen.

Query parameters:
``` 
    q:     woonplaats:"Den Haag"
    fq:    type:woonplaats
    fl:    weergavenaam, type
```
[https://geodata.nationaalgeoregister.nl/locatieserver/v3/free?q=woonplaats:"Den Haag"&fq=type:woonplaats](https://geodata.nationaalgeoregister.nl/locatieserver/v3/free?q=woonplaats:%22Den%20Haag%22&fq=type:woonplaats)

Wat voor wegen liggen er eigenlijk rondom het Binnenhof?

https://geodata.nationaalgeoregister.nl/locatieserver/v3/free?fq=bron:NWB and type:weg&lat=52.080&lon=4.313&fl=weergavenaam

