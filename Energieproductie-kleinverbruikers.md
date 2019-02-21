In deze oefening gaan we de layer met gegevens over de energieproductie door kleinverbruikers per gemeente bevragen. 

We gaan de gegevens opvragen via de ArcGIS REST API. We moeten eerst uitzoeken wat de URL is voor onze requests. Hiervoor hebben we drie stukjes informatie nodig:
1. de URL van de Zonnewijzer service,
2. het identificatienummer (_ID_) van de layer,
3. de _operation_ die we willen uitvoeren.

De URL van de Zonnewijzer service kunnen we opzoeken in de services directory. De URL is:      
https://geoservices.zuid-holland.nl/arcgis/rest/services/Ruimte/Zonnewijzer/FeatureServer.

Het ID van de layer met de energieproductie door kleinverbruikers is 3.

:arrow_forward: Verifieer het ID door de URL van de Zonnewijzer service te openen.

![](https://github.com/FrieseWoudloper/web-api-workshop/blob/master/img/arcgis-09.png)   

We willen alleen maar gegevens opvragen, en geen wijzigingen doorvoeren. We willen een query doen. De _operation_ die we willen uitvoeren is een `query`.

De URL voor onze requests wordt dan uiteindelijk:     
https://geoservices.zuid-holland.nl/arcgis/rest/services/Ruimte/Zonnewijzer/FeatureServer/3/query
> Merk op de dat de URL van de Zonnewijzer service is uitgebreid met het ID van de laag en de operation die we op deze laag willen uitvoeren!

Voor een geldig request, moeten we aan de URL ook nog query parameters toevoegen. 

Hierna volgt een aantal voorbeelden van requests. Je kunt de requests in de browser, maar ook in Postman uitvoeren.

## Alle gegevens in de layer

Met ons eerste request vragen we alle gegevens in de layer op. Alle _features_ met alle attributen. Een feature is een object, vergelijkbaar met een rij in een tabel.

De geometrie willen we in GeoJSON formaat. GeoJSON is een handig, omdat veel software er standaard ondersteuning voor biedt. Dat scheelt een hoop gedoe met ingewikkelde conversies.

Voor deze bevraging breiden we de request URL uit met drie parameters: `where`, `outFields`, en `f`.

Met de `where` parameter kunnen we features filteren. De parameter is verplicht. Als we alle features willen, geven we de waarde `1=1` op. 

Attributen selecteren we met de `outFields` parameter. Met een wildcard (`*`) krijgen we alle attributen.

De `f` parameter gebruiken we voor het specificeren van het formaat waarin de service de gegevens retourneert. Geldige waarden zijn bijvoorbeeld `html`, `json` en `geojson`.   

Query parameters:    

```
    where:                 1=1	
    outFields:             *
    f:                     geojson	
```
	
Het request wordt dan:    
https://geoservices.zuid-holland.nl/arcgis/rest/services/Ruimte/Zonnewijzer/FeatureServer/3/query?where=1=1&outFields=*&f=geojson

:arrow_forward: Vraag alle gegevens van de energieproductie door kleinverbruikers op.    

:arrow_forward: Kopieer de GeoJSON die de service retourneert naar http://geojson.io en bekijk het resultaat.  

## Energieproductie door kleinverbruikers per gemeente  

Stel dat we alleen maar een overzicht willen van de energieproductie door kleinverbruikers per gemeente, en helemaal niet geïnteresseerd zijn in de andere attributen, ook niet de geometrie. Wat wordt dan het request?

We gebruiken de `outFields` parameter om aan te geven in welke attributen we geïnteresseerd zijn. 

In de response op het vorige request kunnen we nagaan welke attributen de layer heeft. We kunnen ook de [beschrijving van de layer](https://geoservices.zuid-holland.nl/arcgis/rest/services/Ruimte/Zonnewijzer/FeatureServer/3) in de services directory raadplegen.

![](https://github.com/FrieseWoudloper/web-api-workshop/blob/master/img/arcgis-11.png)   

Door voor de parameter `returnGeometry` de waarde `false` te specificeren, geven we aan dat we geen geometrie willen. 

Voor de parameter `f` kiezen we in dit geval `json` of `pjson`. In beide gevallen krijg je hetzelfde JSON bestand. `pjson` staat echter voor 'pretty' JSON en is beter leesbaar.

Query parameters:
```
    where:             1=1    
    outFields:	       gm_naam,opbrengst_kv_mwh	
    returnGeometry:    false	
    f:                 pjson
```
Request:    
https://geoservices.zuid-holland.nl/arcgis/rest/services/Ruimte/Zonnewijzer/FeatureServer/3/query?where=1=1&outFields=gm_naam,opbrengst_kv_mwh&returnGeometry=false&f=pjson  

:arrow_forward: Vraag de energieproductie door kleinverbruikers per gemeente op. 
> Valt je ook iets raars op in de cijfers in het resultaat dat je terugkrijgt?

## Gemeenten met een negatieve energieproductie door kleinverbruikers

Er lijkt iets vreemds aan de hand te zijn met de energieproductiecijfers. Sommige zijn negatief!

Laten we ons vorige request uitbreiden en alleen de gemeenten opvragen met een energieproductie kleiner dan nul.

Query parameters:
```
    where:             opbrengst_kv_mwh<0    
    outFields:	       gm_naam,opbrengst_kv_mwh	
    returnGeometry:    false
    f:                 pjson
```
Request:    
[https://geoservices.zuid-holland.nl/arcgis/rest/services/Ruimte/Zonnewijzer/FeatureServer/3/query?where=opbrengst_kv_mwh<0&outFields=gm_naam,opbrengst_kv_mwh&returnGeometry=false&f=pjson](https://geoservices.zuid-holland.nl/arcgis/rest/services/Ruimte/Zonnewijzer/FeatureServer/3/query?where=opbrengst_kv_mwh<0&outFields=gm_naam,opbrengst_kv_mwh&returnGeometry=false&f=pjson)

:arrow_forward: Vraag de namen van de gemeenten op met een negatieve energieproductie.

## Top 3 hoogste energieproductie door kleinverbruikers

Wat zijn eigenlijk de gemeenten met de hoogste energieproductie? We kunnen dit in twee stappen achterhalen:
1. Sorteer de dataset aflopend op energieproductie door kleinverbruikers.
1. Selecteer alleen de eerste drie rijen.

Met de `orderByFields` parameter geven we aan op welk attribuut we willen sorteren. Dat kan oplopend (`ASC`) of aflopend (`DESC`).    

Het aantal rijen dat de service retourneert, beperken we met de parameter `resultRecordCount`.    

Query parameters:
```
    where:             1=1
    outFields:	       gm_naam,opbrengst_kv_mwh
    returnGeometry:    false
    orderByFields:     opbrengst_kv_mwh DESC
    resultRecordCount: 3
    f:	               pjson
```	
Request:    
[https://geoservices.zuid-holland.nl/arcgis/rest/services/Ruimte/Zonnewijzer/FeatureServer/3/query?where=1=1&outFields=gm_naam,opbrengst_kv_mwh&returnGeometry=false&orderByFields=opbrengst_kv_mwh DESC&resultRecordCount=3&f=json](https://geoservices.zuid-holland.nl/arcgis/rest/services/Ruimte/Zonnewijzer/FeatureServer/3/query?where=1=1&outFields=gm_naam,opbrengst_kv_mwh&returnGeometry=false&orderByFields=opbrengst_kv_mwh+DESC&resultRecordCount=3&f=pjson)

:arrow_forward: Bepaal de top 3 van gemeenten met de hoogste energieproductie door kleinverbruikers.

## Totale energieproductie door kleinverbruikers in Zuid-Holland

Wat is nu eigenlijk de totale energieproductie door kleinverbruikers in Zuid-Holland? Ook deze vraag kunnen we beantwoorden met één enkel request. Hierbij maken we gebruik van de parameter `outStatistics`.

Met de parameter `outStatistics` kun je statistieken opvragen. Per statistiek geven we aan:
* het type statistiek (bijvoorbeeld `max`, `count` of `sum`), 
* het attribuut waarvoor de statistiek berekend moet worden en 
* het attribuut waarin het resultaat van de berekening opgeslagen wordt.

Query parameters:    
```
    where:              1=1
    outStatistics:      [{"statisticType":"sum",       
                         "onStatisticField":"opbrengst_kv_mwh",      
                         "outStatisticFieldName":"tot_opbrengst_kv_mwh"}]
    f:                  pjson
```	
Request:    
https://geoservices.zuid-holland.nl/arcgis/rest/services/Ruimte/Zonnewijzer/FeatureServer/3/query?where=1=1&outStatistics=[{"statisticType":"sum","onStatisticField":"opbrengst_kv_mwh","outStatisticFieldName":"tot_opbrengst_kv_mwh"}]&f=pjson

:arrow_forward: Vraag de totale energieproductie door kleinverbruikers in Zuid-Holland op.

>Het request wordt al best lang en knap ingewikkeld! Als je de bevragingen nog niet in Postman uitvoert, kun je dat vanaf dit punt misschien beter wel doen.

## Geometrie in RD New 

Wanneer we `f=geojson` specificeren, wordt geometrie automatisch in het WGS84 (EPSG:4326) coördinatenstelsel geretourneerd. 

We kunnen een ander coördinatenstelsel opgeven met de `outSR` parameter, bijvoorbeeld het [Rijksdriehoekstel](https://nl.wikipedia.org/wiki/Rijksdriehoeksco%C3%B6rdinaten). Als parameterwaarde geven we dan de EPSG-code van het Rijksdriehoekstel op (EPSG:28992).    

Query parameters:    
```
    where:             1=1                     
    outSR:             28992
    f:                 geojson
```	
Request:    
https://geoservices.zuid-holland.nl/arcgis/rest/services/Ruimte/Zonnewijzer/FeatureServer/3/query?where=1=1&outSR=28992&f=geojson

:arrow_forward: Vraag de geometrie van alle gemeenten in de dataset op in Rijksdriehoekscoördinaten.

## Gemeente waarin het punt met breedtegraad 52.080 en lengtegraad 4.313 valt

In welke gemeente ligt het punt met breedtegraad 52.080 en lengtegraad 4.313?     
Spoiler: dit zijn de GPS-coördinaten van het Binnenhof.

Dit is in de praktijk natuurlijk niet zo'n zinvolle bevraging. Maar het laat wel zien, dat we met een request ook een eenvoudige ruimtelijke analyse kunnen laten uitvoeren.

Voor het beantwoorden van onze vraag, moeten we twee dingen meegeven in het request:
* de geometrie waarop we willen filteren (het geometrietype, de coördinaten en het coördinatenstelsel),
* het soort ruimtelijk filter dat we willen toepassen.

Het geometrietype, de coördinaten en het coördinatenstelsel specificeren we met behulp van de parameters `geometryType`, `geometry` en `inSR`. 

Met `spatialRel` geven we aan wat voor soort ruimtelijk filter we willen toepassen. Voorbeelden van geldige waarden zijn 
`esriSpatialRelIntersects`, `esriSpatialRelContains`, en `esriSpatialRelWithin`.

Query parameters:    
```
    where:             1=1 
    geometryType:      esriGeometryPoint 
    geometry:          4.313,52.080
    inSR               4326
    spatialRel         esriSpatialRelWithin
    f                  geojson	
```

Request:    
https://geoservices.zuid-holland.nl/arcgis/rest/services/Ruimte/Zonnewijzer/FeatureServer/3/query?where=1=1&geometryType=esriGeometryPoint&geometry=4.313273,52.0795985&inSR=4326&spatialRel=esriSpatialRelWithin&f=geojson

:arrow_forward: Vraag de gemeente op waar de GPS-coördinaten van het Binnenhof in vallen.

:arrow_forward: Verifieer of je de juiste gemeente terugkrijgt op de website http://geojson.io. 

In deze oefening hebben we gezien dat het vrij eenvoudig is met de ArcGIS REST API - als je maar weet hoe je het request moet samenstellen.

In de volgende oefening maken we het iets ingewikkelder.

:arrow_right: Ga door naar [[Grote daken]].