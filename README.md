# ElevenField

**Scouter joueurs et clubs des 5 grands championnats européens : chaque joueur est noté sur 100 selon 29 profils tactiques, comparé aux joueurs de son poste, et rapproché de ses profils les plus similaires.**

Un dashboard Streamlit de 7 onglets, chacun avec une vue Joueurs et une vue Clubs quand c'est pertinent. Ce n'est pas un classement de plus : un défenseur n'est jamais comparé à un attaquant, et un « Ailier Intérieur » n'est pas noté comme un « Buteur Pur ».

![Python](https://img.shields.io/badge/Python-3.12-3776AB?logo=python&logoColor=white)
![Streamlit](https://img.shields.io/badge/Streamlit-dashboard-FF4B4B?logo=streamlit&logoColor=white)
![Plotly](https://img.shields.io/badge/Plotly-graphes-3F4F75?logo=plotly&logoColor=white)
![scikit-learn](https://img.shields.io/badge/scikit--learn-clustering-F7931E?logo=scikitlearn&logoColor=white)

![Fiche joueur dans ElevenField](docs/fiche_joueur.png)

*Capture réelle, saison 2025-26, avec seulement 2 saisons chargées pour l'occasion. Les photos de joueurs, issues de Transfermarkt, sont masquées sur cette image publique.*

**Sommaire** : [Ce que fait l'outil](#ce-que-fait-loutil) · [Les 29 profils](#les-29-profils-tactiques) · [Calcul de l'indice](#comment-lindice-est-calculé) · [Autres calculs](#les-autres-calculs) · [Données](#données) · [Démarrage](#démarrage) · [Limites](#limites)

## Le problème

Un classement de buteurs ne dit pas si un ailier crée, provoque ou finit. Et comparer les passes d'un défenseur central à celles d'un avant-centre n'apprend rien. Deux questions guident donc l'outil :

- **Quel type de joueur est-ce ?** La réponse est un profil tactique, pas un rang.
- **Est-il bon dans ce rôle ?** La réponse est un percentile, mesuré parmi les joueurs du même poste.

## Ce que fait l'outil

| Onglet | Joueurs | Clubs |
|---|---|---|
| **Analyse** | Fiche : indice de performance, top 3 des profils, percentiles, forces et faiblesses, joueurs similaires, évolution | Fiche : six indices composites contre la ligue, meilleurs buteurs et passeurs |
| **Comparaison** | Duel : cartes en miroir, radar superposé, lecture automatique | Duel entre clubs |
| **Nuage** | Deux métriques au choix, quadrants ou K-means | Style de jeu par clustering |
| **Classement** | Palmarès par profil tactique, sélection du poste sur un terrain | Palmarès sur les indices composites |
| **Tendances** | Sur et sous-performeurs par rapport à l'xG, veille médias | |
| **Composition** | Onze et 7 remplaçants sur 7 schémas tactiques | |
| **Story** | Cartes épinglées assemblées en un fil de texte, encore en cours | |

## Les 29 profils tactiques

| Poste | Profils |
|---|---|
| **Gardien** | Classique, Stoppeur, Moderne |
| **Défenseur central** | Stoppeur, Relanceur, Athlétique, Moderne |
| **Latéral** | Arrière latéral, Offensif, Intérieur |
| **Milieu défensif** | Sentinelle, Récupérateur, Meneur en retrait |
| **Milieu central** | Box-to-box, Mezzala, Relayeur |
| **Milieu offensif** | Meneur de jeu, Meneur excentré |
| **Ailier** | Défensif, Intérieur, De profondeur, Provocateur, Buteur |
| **Attaquant** | Faux 9, Pivot, De pressing, De profondeur, Renard des surfaces, Complet |

Chaque profil est une liste de métriques pondérées dans `config.py`. En ajouter un ne demande donc aucun nouveau calcul. Par exemple, l'**Ailier Intérieur** :

| Métrique | Poids |
|---|---:|
| Passes décisives attendues (xAG) | 22 % |
| Passes clés | 20 % |
| Centres dans la surface | 15 % |
| Passes décisives | 15 % |
| Actions menant à un tir | 15 % |
| Courses progressives | 13 % |

Un poids peut être négatif : pour un gardien, encaisser beaucoup de buts fait baisser la note.

## Comment l'indice est calculé

```mermaid
flowchart LR
    A["FBref, Understat<br/>CSV par saison"] --> B["Loader unique<br/>avec cache"]
    T["Transfermarkt<br/>photos, logos, valeurs"] -. "rapprochement flou" .-> D
    B --> C["Calculs purs<br/>pandas, numpy"]
    C --> D["Dashboards<br/>Streamlit, Plotly"]
    M["Flux RSS"] --> N["Analyse des articles<br/>Claude Haiku"] --> D
```

- **Par profil.** Pour chacun des 29 archétypes, l'indice est la moyenne pondérée des percentiles du joueur sur les métriques de ce profil. Le meilleur score désigne son profil dominant.
- **Contre son poste.** Les percentiles se calculent parmi les joueurs de même poste. Il faut avoir joué au moins 1 000 minutes pour entrer dans la référence de la fiche joueur. Le seuil descend à 500 minutes pour les joueurs similaires et l'évolution entre saisons, et il est réglable dans le classement.
- **Ramené à 90 minutes.** Les statistiques cumulées sont normalisées, pas les taux comme le pourcentage de passes réussies.
- **Tolérant aux trous.** Une métrique absente est ignorée et les poids restants sont rééquilibrés. L'indice reste calculable sur une saison partielle, mais il repose alors sur moins d'informations.

Exemple de la capture : Bukayo Saka, 77/100 en Ailier Intérieur, devant Faux 9 (68) et Attaquant Pivot (63).

## Les autres calculs

| Calcul | Méthode |
|---|---|
| **Joueurs similaires** | Distance euclidienne sur les métriques du poste, standardisées, puis convertie en pourcentage de compatibilité |
| **Style de jeu des clubs** | K-means, de 2 à 8 groupes au choix |
| **Indices de club** | Moyenne des percentiles sur sept familles : créativité, danger, progression, pressing, récupération, discipline, possession |
| **Sur et sous-performance** | Écart entre buts marqués et buts attendus, à partir de 600 minutes |
| **Note par match** | Actions positives moins négatives, comparées aux autres matchs **du même joueur** : 5 est son match moyen |

### Veille médias

L'application lit huit flux RSS français et internationaux sur sept jours, puis demande à Claude Haiku d'en dégager jusqu'à 20 tendances. Chaque tendance est classée (transfert, blessure, crise défensive, etc.) et rattachée au club ou au joueur correspondant dans les données, pour ouvrir directement la bonne fiche.

La clé `ANTHROPIC_API_KEY` se place dans l'environnement ou dans `.streamlit/secrets.toml`.

## Quelques problèmes concrets résolus

- **Rapprocher deux sources aux noms différents.** « Paris S-G » contre « Paris Saint-Germain » : normalisation, table de 85 alias, puis correspondance floue avec `rapidfuzz`.
- **Ne pas figer l'interface.** Un bouton « Afficher » attend le clic avant de charger les données lourdes.
- **Continuer sans clé ni module.** L'application tourne sans Transfermarkt, et la veille médias sans clé API.
- **Séparer les calculs de l'interface.** `data/processor.py` n'appelle jamais Streamlit, et `data/loader.py` est le seul fichier qui lit des CSV.

## Données

Les CSV ne sont **pas versionnés** : l'application démarre vide tant que les dossiers de saison ne sont pas présents. Voici la couverture de mon jeu local :

| Saison | Fichiers | Taille | État |
|---|---:|---:|---|
| 2021-22 à 2023-24 | 10 chacune | 4 Mo chacune | Statistiques de saison, partielles |
| 2024-25 | 43 | 71 Mo | La plus complète, avec les statistiques par match |
| 2025-26 | 21 | 81 Mo | Partielle, **sans xG par joueur** |

Sources : [FBref](https://fbref.com) via [`soccerdata`](https://soccerdata.readthedocs.io), Understat pour combler des manques, [Transfermarkt](https://www.kaggle.com/datasets/davidcariboo/player-scores) via un jeu Kaggle. `soccerdata` reste figé en 1.8.8, car la version 1.9 retire la moitié des types de statistiques.

## Démarrage

```bash
git clone https://github.com/Aminebousmah/Eleven-Fields.git
cd Eleven-Fields
python -m venv .venv
.venv/Scripts/pip install -r requirements.txt
.venv/Scripts/streamlit run app.py
```

Ces commandes sont pour Windows. Sous Linux ou macOS, remplacer `.venv/Scripts/` par `.venv/bin/`.

Sans données, il faut d'abord alimenter les dossiers de saison :

```bash
python -m data.scraper --seasons 2526 --dry-run     # montre ce qui serait téléchargé
python -m data.scraper --seasons 2526 --proxy ...   # FBref bloque les adresses résidentielles
python -m transfermarkt.scraper                     # photos, logos et valeurs, jeton Kaggle requis
```

Le notebook `DataBaseHome.ipynb` fait la même extraction FBref, étape par étape.

## Structure

```
app.py          routeur à 7 onglets, bascule Joueurs/Clubs
config.py       saisons, ligues, 29 profils, métriques, glossaire
data/           loader unique, calculs purs, scraper
components/     graphes, design, filtres, cartes
dashboards/     une vue par onglet et par mode
transfermarkt/  chargement et rapprochement, module optionnel
media/          flux RSS et analyse LLM
atlas.md        carte fonctionnelle à jour du projet
```

## Limites

- **Couverture inégale.** Le graphique Nuage par défaut (xG contre passes décisives) affiche « Métrique indisponible » sur 2025-26, et certains indices de club restent vides sur les saisons partielles.
- **Extraction bloquée.** FBref a coupé l'accès depuis les adresses résidentielles : compléter les saisons demande un proxy.
- **Pondérations choisies à la main.** Les poids des profils reflètent un jugement de football et n'ont pas été validés statistiquement. L'indice sert à orienter une recherche.
- **Pas de tests automatisés**, et l'onglet Story n'a pas été éprouvé en conditions réelles.
- **La data ne capte pas tout.** Leadership, intelligence tactique ou consignes de l'entraîneur n'y figurent pas. Elle complète l'analyse vidéo, sans la remplacer.

## Crédits

Inspiré de [Data'Scout](https://datascout.pro/). Données : FBref, Understat, Transfermarkt.

Aucune licence n'est définie pour le moment : toute réutilisation requiert l'accord de l'auteur.
