In de volgende oefeningen zijn we op zoek naar informatie over grote daken. Ook deze kaartlaag is opgenomen in de Zonnewijzer.   
 
De request URL is als volgt opgebouwd: `[URL Zonnewijzer service]/[layer ID]/[operation]`.     

De URL van de Zonnewijzer is ongewijzigd:    
https://geoservices.zuid-holland.nl/arcgis/rest/services/Ruimte/Zonnewijzer/FeatureServer    

We willen alleen maar gegevens opvragen, niets wijzigen. Vandaar dat we voor `operation` opnieuw de waarde `query` kiezen.

Maar wat is het layer ID?    

:arrow_forward: Zoek in de service beschrijving naar de laag _Grote daken [meer dan 180 panelen]_ en noteer het laag ID. 

:arrow_forward: Bedenk wat de volledige request URL is voor het bevragen van de layer met grote daken.

Je hebt nu de request URL achterhaald. Nu de juiste query parameters nog!    

>Je kunt ook de ArcGIS REST API documentatie raadplegen voor meer informatie over de [beschikbare query parameters](https://developers.arcgis.com/rest/services-reference/query-feature-service-layer-.htm#GUID-62EE7495-8688-4BD0-B433-89F7E4476673).

## Attribuutgegevens in JSON 

Laten we beginnen met een eenvoudig request: Vraag alle attribuutgegevens op in JSON formaat.

Request parameters:    

```
    where:             1=1 	
    outFields:         *
    returnGeometry:    false
    f:                 pjson	
```

Request:    
https://geoservices.zuid-holland.nl/arcgis/rest/services/Ruimte/Zonnewijzer/FeatureServer/0/query?where=1=1&outFields=*&f=pjson

Tot zo ver niets nieuws onder de zon. Of toch wel?   
 
:arrow_forward: Ga naar het einde van het JSON bestand dat de service retourneert. 

Daar zie je staan:

```
    "exceededTransferLimit": true
```

Merk bovendien op dat voor het laatste dak in het JSON bestand geldt: `OBJECTID = 1000`.

Wat is er aan de hand?     
Er is een limiet aan het aantal rijen dat de Zonnewijzer service per request teruggeeft. In dit geval is dat 1.000.    
Het antwoord van de server bevat dus niet alle rijen in de dataset! Hoeveel rijen zijn er dan wel in totaal?   

## Aantal rijen in de dataset

Door `returnCountOnly=true` op te nemen in ons request, vragen we het totaal aantal rijen op. We krijgen dan maar één getal terug, en niet de eerste 1.000 rijen in de layer.

Request parameters:    

```
    where:             1=1 	
    returnCountOnly:   true
    f:                 pjson	
```

Request:    
https://geoservices.zuid-holland.nl/arcgis/rest/services/Ruimte/Zonnewijzer/FeatureServer/0/query?where=1=1&returnCountOnly=true&f=pjson

Het zijn er bijna 20.000! 

Hoe kunnen we dan alle rijen opvragen als de service er nooit meer dan 1.000 per request retourneert?     

Dat doen we door _paginering_ toe te passen: we maken meerdere requests, waarmee we steeds een ander deel van de dataset opvragen, totdat we alle rijen hebben.
