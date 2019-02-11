In het volgende deel van de workshop zijn we op zoek naar informatie over grote daken. Ook hiervoor kunnen we de Zonnewijzer service raadplegen. De service bevat namelijk ook een layer _Grote daken [meer dan 180 panelen]_.
 
De request URL is als volgt opgebouwd: `[URL Zonnewijzer service]/[layer ID]/[operation]`.     

De URL van de Zonnewijzer is ongewijzigd:    
https://geoservices.zuid-holland.nl/arcgis/rest/services/Ruimte/Zonnewijzer/FeatureServer    

We willen alleen maar gegevens opvragen, niets wijzigen. Vandaar dat we voor `operation` opnieuw de waarde `query` kiezen.

Maar wat is het layer ID?    

:arrow_forward: Zoek in de service beschrijving naar de laag _Grote daken [meer dan 180 panelen]_ en noteer het laag ID. 

:arrow_forward: Bedenk wat de volledige request URL is voor het bevragen van de layer met grote daken.

We hebben nu de request URL achterhaald. Nu de juiste query parameters nog!    

>Je kunt ook de ArcGIS REST API documentatie raadplegen voor meer informatie over de [beschikbare query parameters](https://developers.arcgis.com/rest/services-reference/query-feature-service-layer-.htm#GUID-62EE7495-8688-4BD0-B433-89F7E4476673).

## Attribuutgegevens in JSON 

Laten we beginnen met een eenvoudig request: Vraag alle attribuutgegevens op in JSON formaat.

Query parameters:    

```
    where:             1=1 	
    outFields:         *
    returnGeometry:    false
    f:                 pjson	
```

Request:    
https://geoservices.zuid-holland.nl/arcgis/rest/services/Ruimte/Zonnewijzer/FeatureServer/0/query?where=1=1&outFields=*&returnGeometry=false&f=pjson

Tot zo ver niets nieuws onder de zon. Of toch wel?   
 
:arrow_forward: Ga naar het einde van het JSON bestand dat de service retourneert. 

Daar zie je staan:

```
    "exceededTransferLimit": true
```

Merk bovendien op dat voor het laatste dak in het JSON bestand geldt: `OBJECTID = 1000`.

Wat is er aan de hand?     
Er is een limiet aan het aantal features dat de Zonnewijzer service per request teruggeeft. In dit geval is dat 1.000. Het antwoord van de server bevat dus niet alle features in de layer!     
Wat is dan het totaal aantal features in de layer?   

## Totaal aantal grote daken

Met `returnCountOnly=true` vragen we het aantal features op dat voldoet aan de query die we hebben gespecificeerd in ons request. We krijgen dan maar één getal terug, en niet de features zelf.

Query parameters:    

```
    where:             1=1 	
    returnCountOnly:   true
    f:                 pjson	
```

Request:    
https://geoservices.zuid-holland.nl/arcgis/rest/services/Ruimte/Zonnewijzer/FeatureServer/0/query?where=1=1&returnCountOnly=true&f=pjson

Het zijn er bijna 20.000! 

Hoe kunnen we dan alle features opvragen als de service er nooit meer dan 1.000 per request retourneert?     

Dat doen we door _paginering_ toe te passen: we maken meerdere requests, waarmee we steeds een ander deel van de features in de layer opvragen, totdat we ze allemaal hebben.

## Paginering

Voor paginering maken we gebruik van de parameters `orderByFields`, `resultOffset` en `recordCount`.   

Met `orderByFields` sorteren we de features op `OBJECTID`. Dit is de standaardinstelling. We kunnen de parameter dus ook weglaten.    

Daarna geven we met `resultOffset` aan wat het volgnummer is van de eerste feature die opgehaald moet worden.    

Met `recordCount` specificeren we hoeveel features het request maximaal retourneert. Bij paginering is dit meestal gelijk aan het maximum aantal features dat de service retourneert.

Laten we nu een request samenstellen dat de volgende batch ophaalt uit de layer met grote daken. Het gaat om de daken met `OBJECTID=1001` tot en met `OBJECTID=2000`.

Query parameters:    

```
    where:             1=1 	
    outFields:         *
    returnGeometry:    false
    orderByFields:     OBJECTID
    resultOffset:      1000
    recordCount:       1000
    f:                 pjson	
```

Request:    
https://geoservices.zuid-holland.nl/arcgis/rest/services/Ruimte/Zonnewijzer/FeatureServer/0/query?where=1=1&outFields=*&returnGeometry=false&orderByFields=OBJECTID&resultOffset=1000&recordCount=1000&f=pjson

:arrow_forward: Voer bovenstaand request uit en vraag de tweede batch van duizend daken in de layer op.

:arrow_forward: Verifieer dat voor het eerste dak in het geretourneerde JSON bestand geldt: `OBJECTID = 1001`.

:arrow_forward: Achterhaal de waarde van `exceededTransferLimit` in het antwoord van de server. Wat kun je hieruit afleiden?

`exceededTransferLimit=true` betekent dat we nog niet bij de laatste feature zijn. Als we `resultOffset` steeds met 1000 ophogen, vragen we pas bij `resultoffset=19000` de laatste feature op. Het key-value pair `exceededTransferLimit=true` komt dan niet meer voor in het JSON bestand dat de service retourneert.

>Ontwikkelaars kunnen hier slim gebruik van maken. Door te checken op de aanwezigheid van `exceededTransferLimit=true` in het antwoord van de service, kunnen ze snel en eenvoudig vaststellen of er meer requests nodig zijn om alle features op te halen die voldoen aan de query.

:arrow_forward: Pas de waarden van de query parameters in het laatste request aan, zodat de laatste 908 features uit de layer worden opgehaald.     

:arrow_forward: Komt de key `exceededTransferLimit` nog voor in het antwoord van de service?

## Grootste en kleinste dak

Wat zijn het grootste en kleinste dak in de layer?

Query parameters:    

```
    where:             1=1 	
    outStatistics:     [{"statisticType":"max", 
                         "onStatisticField":"oppervlakte", 
                         "outStatisticFieldName":"grootste_opp"},
                        {"statisticType":"min", 
                         "onStatisticField":"oppervlakte", 
                         "outStatisticFieldName":"kleinste_opp"}]
    f:                 pjson	
```

Request:    
[https://geoservices.zuid-holland.nl/arcgis/rest/services/Ruimte/Zonnewijzer/FeatureServer/0/query?where=1=1&outStatistics=[{"statisticType":"max", "onStatisticField":"oppervlakte", "outStatisticFieldName":"grootste_opp"},{"statisticType":"min", "onStatisticField":"oppervlakte", "outStatisticFieldName":"kleinste_opp"}]&f=pjson](https://geoservices.zuid-holland.nl/arcgis/rest/services/Ruimte/Zonnewijzer/FeatureServer/0/query?where=1=1&outStatistics=[{"statisticType":"max","onStatisticField":"oppervlakte","outStatisticFieldName":"grootste_opp"},{"statisticType":"min","onStatisticField":"oppervlakte","outStatisticFieldName":"kleinste_opp"}]&f=pjson)

:arrow_forward: Bepaal de oppervlakte van het grootste en kleinste dak per gemeente door bovenstaand request uit te voeren.

## Aantal grote daken per gemeente

Hoeveel grote daken zijn er eigenlijk per gemeente?

Met de parameter `outStatistics` kun je aangeven dat je een telling (`count`) op een bepaald attribuut wilt. `OBJECTID` is een verplicht attribuut. Het is altijd gevuld en daarom geschikt om onze telling op te baseren.    

Door in `groupByFieldsForStatistics` het attribuut `gemeentenaam` op te nemen, geeft de service een telling per gemeente terug.     

Query parameters:    
```
    where:                      1=1
    outStatistics:              [{"statisticType":"count",       
                                 "onStatisticField":"OBJECTID",      
                                 "outStatisticFieldName":"aantal_grote_daken"}]
    groupByFieldsForStatistics: gemeentenaam				 
    f:                          pjson
```	

Request:    
https://geoservices.zuid-holland.nl/arcgis/rest/services/Ruimte/Zonnewijzer/FeatureServer/0/query?where=1=1&outStatistics=[{"statisticType":"count","onStatisticField":"OBJECTID","outStatisticFieldName":"aantal_grote_daken"}]&groupByFieldsForStatistics=gemeentenaam&f=pjson

:arrow_forward: Bepaal het aantal grote daken per gemeente door bovenstaand request uit te voeren.

:arrow_forward: Pas het request aan, zodat het (potentieel) aantal `panelen` op grote daken per `functie` opgevraagd wordt.

## Grote daken binnen één kilometer van het Binnenhof

Hoeveel grote daken zijn er binnen een straal van één kilometer van het Binnenhof?

Ook dit is een voorbeeld van een ruimtelijke analyse die we met een request kunnen laten uitvoeren.

We specificeren de locatie van het Binnenhof met behulp van de parameters `geometryType`, `geometry` en `inSR`, zoals we dat in de vorige oefening ook deden.

De straal van de cirkel waarbinnen we willen zoeken, geven we op in de parameterwaarde voor `distance`. 

`units` bevat de eenheid waarin de straal is gedefinieerd. In ons voorbeeld zijn dat meters.

Query parameters:    
```
    where:                      1=1
    geometryType:               esriGeometryPoint
    geometry:                   4.313, 52.080
    inSR:                       4326
    distance:                   1000
    units:                      esriSRUnit_Meter
    f:                          geojson
```

Request:     
https://geoservices.zuid-holland.nl/arcgis/rest/services/Ruimte/Zonnewijzer/FeatureServer/0/query?where=1=1&geometryType=esriGeometryPoint&geometry=4.313,52.080&inSR=4326&distance=1000&units=esriSRUnit_Meter&f=geojson

:arrow_forward: Voer bovenstaand request uit en controleer het resultaat op de website http://geojson.io.

## Grote daken in het gebied tussen de intercity stations in Den Haag

Den Haag heeft drie grote intercity stations:
* Laan van NOI (4.343, 52.079),
* Centraal Station (4.325, 52.080) en 
* Holland Spoor (4.323, 52.070). 

Tussen haakjes staan de GPS-coördinaten (respectievelijk de lengte- en breedtegraad).    

Welke grote daken bevinden zich in het gebied tussen de drie intercity stations?

Ook deze ruimtelijke analyse is eenvoudig uit te voeren met een request.

We specificeren eerst het gebied tussen de drie intercity stations in de parameterwaarden voor `geometryType`, `geometry` en `inSR`.

Helaas kunnen we de geometrie van het vlak niet in GeoJSON opgeven, alleen in [het specifieke JSON formaat van ESRI voor geometrie](https://developers.arcgis.com/documentation/common-data-types/geometry-objects.htm).

Vervolgens kiezen we `spatialRel=esriSpatialRelIntersects`, omdat we alle daken willen die voor deels of geheel binnen het gebied tussen de intercity stations vallen.

Query parameters:    
```
    where:                      1=1
    geometry:                   {"rings": [[[4.343,52.079],
                                            [4.325,52.080],
                                            [4.323,52.070],
                                            [4.343,52.079]]]}
    geometryType:               esriGeometryPolygon
    inSR:                       4326
    spatialRel:                 esriSpatialRelIntersects
    f:                          geojson
```

Request:    
[https://geoservices.zuid-holland.nl/arcgis/rest/services/Ruimte/Zonnewijzer/FeatureServer/0/query?where=1%3D1&geometry=%7B%22rings%22%3A%20%5B%5B%5B4.343%2C52.079%5D%2C%5B4.325%2C52.080%5D%2C%5B4.323%2C52.070%5D%2C%5B4.343%2C52.079%5D%5D%5D%7D&geometryType=esriGeometryPolygon&inSR=4326&spatialRel=esriSpatialRelIntersects&f=geojson](https://geoservices.zuid-holland.nl/arcgis/rest/services/Ruimte/Zonnewijzer/FeatureServer/0/query?where=1%3D1&geometry=%7B%22rings%22%3A%20%5B%5B%5B4.343%2C52.079%5D%2C%5B4.325%2C52.080%5D%2C%5B4.323%2C52.070%5D%2C%5B4.343%2C52.079%5D%5D%5D%7D&geometryType=esriGeometryPolygon&inSR=4326&spatialRel=esriSpatialRelIntersects&f=geojson)

> GitHub interpreteert de blokhaken in de parameterwaarde van `geometry` onjuist en maakt er een ongeldige hyperlink van.
> Dit kun je voorkomen door [HTML encoding](https://www.w3schools.com/tags/ref_urlencode.asp) toe te passen op de 'vreemde tekens' in de parameterwaarden.
> Daarvoor kun je bijvoorbeeld deze [handige online tool](https://meyerweb.com/eric/tools/dencoder/) gebruiken. 
> Postman past automatisch HTML encoding toe op al je requests.

:arrow_forward: Voer bovenstaand request uit en controleer het resultaat op de website http://geojson.io.

:arrow_forward: Wat is het vermogen (kWp) dat er in theorie opgewekt kan worden met zonnepanelen op de grote daken tussen de intercity stations in Den Haag?

Tot zover het deel van de workshop over de ArcGIS REST API. Tot nu toe hebben we de API alleen gebruikt voor het opvragen van gegevens en het uitvoeren van eenvoudige analyses. Maar de API kan veel meer. We kunnen ook gegevens wijzigen, meer complexe analyses uitvoeren, locaties geocoderen en beheertaken uitvoeren. Raadpleeg voor meer informatie de [ArcGIS REST API documentatie](https://developers.arcgis.com/documentation/core-concepts/rest-api/).

:arrow_right: Ga door naar het volgende onderdeel van de workshop over de [[PDOK LocatieServer]].
