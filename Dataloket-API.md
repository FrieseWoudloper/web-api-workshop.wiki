Het [Dataloket](https://dataloket.zuid-holland.nl/) van Zuid-Holland is een portaal waar medewerkers datasets en informatieproducten kunnen zoeken en vinden.

Het Dataloket heeft een API waarmee we gegevens kunnen opvragen én beheren. 

<u>Voor dit deel van de workshop heb je het volgende nodig:</u>
* de Postman app of Postman Chrome extensie,
* een gebruikersnaam en wachtwoord voor het netwerk van de provincie Zuid-Holland,
* verbinding met het bekabelde of publieke WiFi netwerk van Zuid-Holland.

<u>Zorg er voor dat je de Postman collectie met alle requests geïmporteerd hebt.</u>

## Token
Voor een request is een autorisatietoken nodig. Een autorisatietoken is persoonsgebonden en maar korte tijd geldig. 

Hoe krijg je een autorisatietoken? De procedure is voorlopig nog als volgt:

1. Ga in de Chrome naar https://dataloket.zuid-holland.nl.     
Dit lukt alleen als je bent ingelogd op het netwerk van de provincie!
Log indien nodig aan met je gebruikersnaam en wachtwoord voor het netwerk van de provincie Zuid-Holland.

1. Druk op `F12`. _Chrome DevTools_ wordt nu geopend. 

1. Ga naar de _Network_ tab.

1. Selecteer het file type _XHR_.

1. Ververs de pagina door op `F5` te klikken.

1. Selecteer _aggregation_ of een ander request in de lijst.

1. Selecteer de _Headers_ tab.

1. Scroll naar beneden tot je bij de _Request Headers_ komt.

1. Kopieer de waarde van de _Authorization_ parameter (inclusief het eerste stukje met `Bearer `).

![](https://github.com/FrieseWoudloper/web-api-workshop/blob/master/img/dataloket-07.png)

:arrow_forward: Achterhaal je token via bovenstaande procedure. 

## Omgevingsvariabele `token` in Postman

Een token is slechts een uur geldig. Daarna heb je een nieuwe nodig.

Omdat het token steeds wijzigt, slaan we het in Postman op in een omgevingsvariabele. Dat doe je als volgt:

1. Open Postman. Start de Postman app of browse in Chrome naar `chrome://apps/`.

1. Zorg er voor dat je _Web API workshop_ hebt geselecteerd als _environment_.
> Komt _Web API workshop_ niet voor in de lijst, maak dan zelf deze _Environment Name_ aan. Klik op het tandwieltje. Kies voor _Manage Environments_ en klik op _Add_. Geef _Web API workshop_ in als _Environment Name_ en klik opnieuw op _Add_.

1. Klik op de knop _Environment quick look_. Dat is de knop met als pictogram een oog.

1. Klik op _Edit_ en maak de parameter `token` aan met de waarde die je in een vorige stap gekopieerd hebt uit _Chrome DevTools_. Let op: de token begint altijd met `Bearer `.

![](https://github.com/FrieseWoudloper/web-api-workshop/blob/master/img/dataloket-06.png)

## HTTP GET, POST of DELETE methode

In deze workshop doen we HTTP requests. Tot nu toe hebben we alleen maar gegevens opgevraagd. We gebruikten steeds de HTTP GET methode. 

Maar in dit deel van de workshop gaan we ook gegevens toevoegen, bewerken en verwijderen. Hiervoor moeten we de HTTP POST of DELETE methode gebruiken.

## Productie- of testomgeving?

De URL van de Dataloket API is https://dataloket.zuid-holland.nl/api. De URL van de testomgeving is https://xe5f95b82989a4b549abc16a-staging.azurewebsites.net/api.
    
We gaan in deze oefening items aanmaken, bewerken en verwijderen. Het is geen goed idee om te experimenteren in de productieomgeving. Daarom gebruiken we in de workshop de testomgeving.    

De _base_ URL is voor al onze requests hetzelfde, daarom slaan we deze waarde ook op in een omgevingsvariabele in Postman. De omgevingsvariabele heet `URL_Dataloket_API`. 

## Parameters

Requests aan de Dataloket API hebben niet alleen query parameters, maar ook path, header en body parameters.     

De path en body parameters variëren per request, maar alle requests hebben dezelfde header parameter: `Authorization={{token}}`. Postman vult voor `{{token}}` automatisch de waarde van de omgevingsvariabele `token` in.

## Zoeken op een trefwoord

Ons eerste request is een zoekopdracht naar het trefwoord _energie_.

HTTP methode:
```
    GET
```

Endpoint:    
```
    {{URL Dataloket API}}/search
```
In ons geval bevat de omgevingsvariabele `{{URL Dataloket API}}` de URL van de testomgeving.

Query parameters:
```
   query:              energie
   offset:             1
```
Met bovenstaand request halen we de eerste 10 zoekresultaten op. Met `offset=2` vragen we de volgende batch op.

Header parameters:
```
   Authorization:      {{token}}
```

:arrow_forward: Voer bovenstaand request uit in Postman. Hoeveel resultaten vind je als je zoekt op _energie_?

## Thesaurus opvragen

Laten we nu de thesaurus opvragen. De thesaurus bevat alle geldige waarden waarmee we een item in het Dataloket kunnen _taggen_.

HTTP methode:
```
    GET
```

Endpoint:    
```
    {{URL Dataloket API}}/thesaurus
```

Header parameters:
```
   Authorization:      {{token}}
```

:arrow_forward: Vraag de thesaurus op met een request in Postman.

:arrow_forward: Zie jij toepassingen voor de thesaurus buiten het Dataloket?

## Thema's opvragen

Ieder item in het Dataloket is gekoppeld aan één of meerdere thema's. De thema's waaruit we kunnen kiezen, zijn ook op te vragen via de API.

HTTP methode:
```
    GET
```

Endpoint:    
```
    {{URL Dataloket API}}/tags
```

Header parameters:
```
   Authorization:      {{token}}
```

:arrow_forward: Vraag de thema's op met een request in Postman.

## Item aanmaken 

HTTP methode:
```
    POST
```

Endpoint:    
```
    {{URL Dataloket API}}/documents/upload
```

Header parameters:
```
   Authorization:      {{token}}
```

Body parameters:
```
    access:            mogelijke waarden: Openbaar | Bedrijfsvertrouwelijk
    title:             vul hier een titel in
    description:       geef hier een omschrijving van het item
    contentTypeName:   mogelijke waarden: Document | Dataset | Dashboard | Kaart | Webpagina
    sourceTags:        tags uit de thesaurus gescheiden door een komma
    themes:            thema's gescheiden door een komma
    contactPerson:     geef hier de naam van een contactpersoon
    document:          leeg of het bestand dat geüpload moet worden; alléén CSV, XLS, XLSX of PDF bestanden!
```
Als we een item aanmaken in het Dataloket, kunnen we er voor kiezen om wél of géén bestand te uploaden. In het laatste geval blijft `document` leeg.

:arrow_forward: Maak met een request een item aan in de testomgeving van het Dataloket. Voeg alléén metadata toe, geen bestand.

:arrow_forward: Maak een testbestand aan, bijvoorbeeld test.csv. Pas het vorige request aan, zodat óók het testbestand geupload wordt. Wijzig eventueel ook andere parameterwaarden, bijvoorbeeld de titel en tags.

Als de reponse body leeg is en we HTTP status code 200 terugkrijgen, weten we dat het request succesvol was.

:arrow_forward: Verifieer in de [testomgeving van het Dataloket](https://xe5f95b82989a4b549abc16a-staging.azurewebsites.net/data) of het gelukt is om de items aan te maken. Kun je het testbestand ook downloaden?

## Items van gebruiker opvragen

Het is ook mogelijk om via de API een overzicht op te vragen van items van de gebruiker waarvan het token is.

HTTP methode:
```
    GET
```

Endpoint:    
```
    {{URL Dataloket API}}/documents/user
```

Query parameters:
```
   offset:             1
```

Header parameters:
```
   Authorization:      {{token}}
```

:arrow_forward: Vraag met een request de items op die jij hebt aangemaakt in de testomgeving van het Dataloket.

:arrow_forward: Noteer het `contentUID` van de items. 

## Item verwijderen

We gaan nu de items die we eerder in deze oefening hebben aangemaakt weer verwijderen. Merk op dat de HTTP methode wijzigt. Daarnaast gebruiken we voor het eerst een path parameter. De waarde is gelijk aan het `contentUID` van het item dat we willen verwijderen. De URL van het endpoint en de waarde van de path parameter worden bij het request 'aan elkaar geplakt'.

HTTP methode:
```
    DELETE
```

Endpoint:    
```
    {{URL Dataloket API}}/documents/upload
```

Path parameter:
```
   {{contentUID}}
```

Header parameters:
```
   Authorization:      {{token}}
```

:arrow_forward: Maak twee requests en verwijder de items die je in het vorige deel van de oefening hebt aangemaakt.

:arrow_forward: Controleer of het gelukt is met een request of door het Dataloket in de testomgeving te raadplegen.

## Toepassingen van de Dataloket API

Wie maakt er nou gebruik van de Dataloket API?  
  
De eerste toepassing ligt voor de hand: dat is het Dataloket zelf. Zoals we al hebben kunnen zien in _Chrome DevTools_ vuurt het Dataloket aan de lopende band requests af op de Dataloket API.

Maar je kunt ook denken aan andere toepassingen, bijvoorbeeld bulk uploads van (metadata van) datasets naar het Dataloket. Daarvoor zijn al voorbeeldscripts beschikbaar in JavaScript en [FME Desktop](https://github.com/ProvZH/ddd-energie/blob/master/Hoogspanningsnet/hoogspanningsnet.com2dataloket.fmw).

Het endpoint voor het opvragen van de thesaurus is ook geschikt voor hergebruik. Om de vindbaarheid van gegevens en informatie te verbeteren, is het belangrijk om overal _dezelfde_ thesaurus te gebruiken. De Dataloket API maakt dit een stuk makkelijker.