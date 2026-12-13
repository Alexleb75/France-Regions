# France-Régions

Contours des 13 régions de France métropolitaine (Corse comprise), au format GeoJSON, pour GEOlayers 3 (After Effects).

Un fichier par région dans `Régions/`, et toutes les régions réunies dans `france-regions-tout.geojson`.

## Propriétés

| Propriété | Contenu |
|---|---|
| `name` | Nom de la région |
| `categorie` | `Région` |
| `code_insee` | Code INSEE de la région |
| `iso` | Code ISO 3166-2 |
| `lat`, `lon` | Point représentatif, toujours à l'intérieur du contour |
| `source` | Relation OpenStreetMap d'origine |

## Notes

- Contours simplifiés à environ 100 m près pour garder des fichiers légers.
- Les régions sont simplifiées une à une : leurs frontières communes peuvent différer de quelques dizaines de mètres, ce qui est invisible à l'échelle de la France.

## Source

© contributeurs OpenStreetMap, licence ODbL. Régénération : `build_france_regions.py`.
