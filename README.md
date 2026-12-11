# Grande Champagne : vivre dans le nuage

Carte web engagée (projet de webmapping, Master 2 Ville et Environnements Urbains, Université Côte d'Azur).

Acteur fictif : collectif de riverains de la Grande Champagne (Cognac). La carte montre l'évolution du vignoble (2010, 2015, 2020, dernière édition du RPG), un « nuage » de dérive des pesticides jusqu'à 200 m autour des vignes, les cours d'eau et les lieux sensibles (écoles, santé, sport).

## Démarche WEB → LOCAL → WEB
- **WEB** : données récupérées en flux WFS sur la Géoplateforme IGN (RPG 2010, 2015, 2020, dernière édition ; BD TOPO bâtiments, communes, zones d'activité, tronçons hydrographiques) et aire Cognac Grande Champagne (INAO, data.gouv.fr).
- **LOCAL** : traitements dans QGIS 3.34 (Lambert-93) : extraction des vignes, zones tampons 10/20/100/200 m, distances bâti–vigne, statistiques par commune et par année.
- **WEB** : carte Leaflet publiée avec GitHub Pages.

## Sources
RPG (IGN/ASP), BD TOPO (IGN), INAO, fond Plan IGN v2 (Géoplateforme, licence Etalab), fond de secours © contributeurs OpenStreetMap (ODbL). Seuils : Anses (2019), Santé publique France, étude PestiRiv (Anses / SpF, 2025).

## Limites
Zones tampons et non modèle de dispersion (vent, relief, matériel non pris en compte). Le RPG ne recense que les parcelles déclarées à la PAC ; 2010 est décrit en îlots.
