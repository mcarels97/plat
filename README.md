# PLAT — courir à plat

Trouver des boucles de course à pied **sans dénivelé** autour d'une adresse, même s'il faut
prendre la voiture. Les résultats affichés concernent Dardilly (69570) et les communes voisines.

**→ [Ouvrir l'app](https://mcarels97.github.io/plat/)**

![Aperçu](assets/apercu.png)

## Ce que fait l'app

Vous entrez une adresse (avec autocomplétion), une distance et un budget de voiture.
L'app cherche les boucles les plus plates possibles et les classe **par temps de trajet**,
en affichant ce que la platitude coûte : chaque proposition est confrontée à son trajet.

Pour chaque boucle :

- le **D+ mesuré** et les **mètres de D+ au kilomètre** (l'indicateur qui compte) ;
- la **pente maximum sur 200 m** et la part du parcours sous 1 % ;
- le **nombre de tours** nécessaires pour atteindre la distance visée, et le **temps porte à porte** ;
- un bouton **Y aller** (navigation vers le départ) et un export **GPX**.

Un graphique « ce que le plat coûte » trace chaque proposition selon son temps de voiture et son
dénivelé, pour arbitrer entre proximité et platitude.

L'analyse tourne dans le navigateur : les résultats de Dardilly sont pré-calculés pour s'afficher
instantanément, les autres adresses sont calculées en direct (30 à 90 s).

## Résultats pour Dardilly

| Boucle | Distance | D+ | Voiture |
|---|---|---|---|
| Parc de la Tête d'Or | 4,30 km | 2 m | 22 min |
| Quais de Saône | 5,17 km | 16 m | 20 min |
| Quais de Saône | 7,74 km | 23 m | 20 min |
| Sur place (plateau) | 5,88 km | 84 m | 0 min |
| Stade de la Brocardière | 4,79 km | 73 m | 6 min |

Le constat est simple : Dardilly est à 364 m d'altitude, la Saône à 165 m. Le plat n'est pas
plus près, il est 200 m plus bas. Conduire 6 minutes ne fait gagner qu'un mètre par kilomètre.

## Comment c'est calculé

- **Altimétrie** : IGN RGE ALTI (modèle lidar 1 m), échantillonné puis interpolé. Le D+ ne
  compte que les montées dépassant 1 m au-dessus du dernier point bas, pour ne pas additionner
  le bruit du modèle.
- **Tracés** : OpenStreetMap. Graphe pondéré par type de voie (chemins et chemins de halage
  privilégiés, routes pénalisées), pentes supérieures à 20 % supprimées.
- **Voiture** : OSRM, hors trafic temps réel. Allure de course : 6 min/km.

## Limites assumées

- Version statique : les boucles sont précalculées pour Dardilly. La saisie d'adresse libre
  existe dans le prototype mais n'est pas encore publiée.
- Le revêtement, l'éclairage, la fréquentation et la sécurité des traversées ne sont pas pris
  en compte.
- Le D+ est arrondi au mètre ; la marge d'erreur du modèle est de l'ordre de 1 à 2 m.

## Sources et licences

- Altimétrie : © IGN — données RGE ALTI, Licence Ouverte / Etalab 2.0.
- Tracés et lieux : © OpenStreetMap contributors, ODbL.
- Fond de carte : Esri, HERE, Garmin — World Dark Gray Canvas.
- Routage : OSRM (projet OSRM, BSD).
