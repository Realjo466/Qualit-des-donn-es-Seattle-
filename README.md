# Qualit-des-donn-es-Seattle-


# J2 - Qualité des données : distribution agricole à Seattle

## Contexte
Une coopérative agricole (cas simulé) souhaite choisir les zones de
Seattle où implanter ses points de distribution. Ce dépôt contient les
contrôles de qualité des données, réalisés dans le cadre de la méthode
CRISP-DM (Master 2 IA et Big Data).

## Contenu
- `03_verifications.ipynb` : contrôles de qualité et de compatibilité

## Sources contrôlées
- Airbnb Seattle (logements, calendrier, avis)
- American Community Survey 2011-2015
- Food Access Research Atlas 2015
- Commerces SNAP
- Marchés agricoles (2016)
- TIGER/Line 2016

## Principaux résultats
- Année de référence : 2015
- 133 secteurs de recensement, dont 132 terrestres
- 3 818 logements Airbnb, tous rattachés à un secteur
- 535 commerces SNAP distincts à Seattle
- 17 marchés agricoles à Seattle

## Exécution
Bibliothèques : `pandas`, `geopandas` (et `openpyxl` pour les fichiers Excel).
Placer les fichiers de données dans le même dossier que le notebook.
Les données ne sont pas incluses dans ce dépôt.

## Responsables
Josias et Gountande

## Utilisation de l'IA
Claude (Anthropic) a aidé à proposer les contrôles et les scripts et à
rédiger la documentation. L'équipe a exécuté les scripts et reste
responsable du contenu.
