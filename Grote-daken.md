In de volgende oefeningen zijn we op zoek naar informatie over grote daken. Ook deze kaartlaag is opgenomen in de Zonnewijzer.   
 
De request URL is als volgt opgebouwd: `[URL Zonnewijzer service]/[layer ID]/[operation]`.     

De URL van de Zonnewijzer is ongewijzigd:    
https://geoservices.zuid-holland.nl/arcgis/rest/services/Ruimte/Zonnewijzer/FeatureServer    

We willen alleen maar gegevens opvragen, niets wijzigen. Vandaar dat we voor `operation` opnieuw de waarde `query` kiezen.

Maar wat is het layer ID?    

:arrow_forward: Zoek in de service beschrijving naar de laag _Grote daken [meer dan 180 panelen]_ en noteer het laag ID. 

Je hebt nu alle informatie die nodig is om de request URL samen te stellen. Nu de juiste request parameters nog!    

