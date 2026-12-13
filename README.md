# France-Régions

Contours des 13 régions de France métropolitaine (Corse comprise) et de la ville de Bayeux (Normandie), au format GeoJSON, pour GEOlayers 3 (After Effects).

Un fichier par région dans `Régions/`, la commune de Bayeux dans `Villes/`, et tout réuni dans `france-regions-tout.geojson`.

## Propriétés

| Propriété | Contenu |
|---|---|
| `name` | Nom de la région ou de la ville |
| `categorie` | `Région` ou `Ville` |
| `code_insee` | Code INSEE de la région ou de la commune |
| `iso` | Code ISO 3166-2 (régions) |
| `region` | Région d'appartenance (villes) |
| `lat`, `lon` | Point représentatif, toujours à l'intérieur du contour |
| `source` | Relation OpenStreetMap d'origine |

## Notes

- Contours des régions simplifiés à environ 100 m près pour garder des fichiers légers. Le contour de Bayeux n'est pas simplifié.
- Les régions sont simplifiées une à une : leurs frontières communes peuvent différer de quelques dizaines de mètres, ce qui est invisible à l'échelle de la France.

## Source

© contributeurs OpenStreetMap, licence ODbL. Régénération : `build_france_regions.py`.
