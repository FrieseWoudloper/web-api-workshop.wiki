In deze oefening gaan we aan de slag met gegevens over de energieproductie door kleinverbruikers per gemeente. 

We gaan de gegevens opvragen via de ArcGIS REST API. We moeten eerst uitzoeken wat de URL is voor onze requests.

Hiervoor hebben we drie stukjes informatie nodig:
1. de URL van de Zonnewijzer service,
2. het identificatienummer (_ID_) van de layer,
3. de _operation_ die we willen uitvoeren.

De URL van de Zonnewijzer service kunnen we opzoeken in de services directory:      
https://geoservices.zuid-holland.nl/arcgis/rest/services/Ruimte/Zonnewijzer/FeatureServer.

Het ID van de layer met de energieproductie door kleinverbruikers is 3.

:arrow_forward: Verifieer het ID door de URL van de Zonnewijzer service te openen.

We willen alleen maar gegevens opvragen, en geen wijzigingen doorvoeren. We willen een query doen. In ESRI taal: de _operation_ die we willen uitvoeren is een `query`.

De URL voor onze requests wordt dan uiteindelijk:     
https://geoservices.zuid-holland.nl/arcgis/rest/services/Ruimte/Zonnewijzer/FeatureServer/3/query
> Merk op de dat de URL van de Zonnewijzer service is uitgebreid met het ID van de laag en de operation die we op deze laag willen uitvoeren!

Voor een geldig request, moeten we aan de URL ook nog request parameters toevoegen. 

Hierna volgt een aantal voorbeelden van requests. Je kunt de requests in de browser, maar ook in Postman uitvoeren.