# Estimation du prix d'une voiture d'occasion

Projet 2 — INF1007 (A2026), Polytechnique Montréal
Équipe : [James Youcef Beloucif 2528054] et [Nino Dada 2531024]

## Description

L'application estime le **prix de revente d'une voiture d'occasion** à partir de 11 caractéristiques (année, kilométrage, consommation, cylindrée, puissance, nombre de places, carburant, type de vendeur, boîte de vitesses, propriétaires précédents, marque).

Un modèle de **forêt aléatoire** est entraîné une seule fois sur 6 589 annonces nettoyées, puis sauvegardé. Une interface **Streamlit** le recharge, vérifie les saisies de l'utilisateur, affiche le prix estimé avec la marge d'erreur du modèle, un graphique et l'historique des estimations.


## Jeu de données

- **Source :** [Vehicle dataset from CarDekho](https://www.kaggle.com/datasets/nehalbirla/vehicle-dataset-from-cardekho) (Kaggle), fichier `Car details v3.csv`
- **Licence :** (http://opendatacommons.org/licenses/dbcl/1.0/)
- **Taille :** 8 128 lignes et 13 colonnes au départ ; 6 589 lignes après nettoyage
- **Cible :** `selling_price`, le prix de vente en roupies indiennes
- **Emplacement :** `donnees/voitures.csv` (moins de 25 Mo)
- Aucune donnée permettant d'identifier une personne.

## Installation et lancement

Depuis la racine du projet :

```bash
# 1. Installer les dépendances
python -m pip install -r requirements.txt

# 2. Faire le graphique d'exploration -> figures/exploration.png
python src/explorer.py

# 3. Entraîner le modèle -> modeles/modele.joblib et modeles/metadonnees.json
python src/entrainer.py

# 4. Lancer l'application
python -m streamlit run src/main.py

# 5. Lancer les tests
python -m pytest -v
```

Le modèle entraîné est déjà fourni dans `modeles/` : l'application fonctionne sans l'étape 3.

## Structure du code

```
2026A-PR02/
├── README.md, DECISIONS.md, JOURNAL_IA.md
├── requirements.txt, pytest.ini
├── .github/workflows/tests.yml   # lance pytest à chaque push
├── donnees/voitures.csv          # jeu de données (historique.csv est créé par l'application)
├── figures/                      # exploration.png, predit_vs_reel.png
├── modeles/                      # modele.joblib + metadonnees.json
├── src/
│   ├── exceptions.py    # DonneeInvalideError
│   ├── donnees.py       # lecture, nettoyage, fonctions de validation des saisies
│   ├── modele.py        # séparation, entraînement, évaluation, sauvegarde ; classe ModelePrix
│   ├── variables.py     # Variable (abstraite), VariableNumerique, VariableCategorielle
│   ├── historique.py    # classe Historique (CSV des estimations)
│   ├── graphiques.py    # graphique de l'interface
│   ├── application.py   # classe Application (contient le modèle, les variables, l'historique)
│   ├── interface.py     # interface Streamlit (fonctions seulement)
│   ├── main.py          # point d'entrée
│   ├── explorer.py      # script : exploration et graphique
│   └── entrainer.py     # script : entraînement et sauvegarde
└── tests/
    └── test_validation.py
```

L'interface ne contient pas la logique : elle appelle `Application`, qui contient un `ModelePrix`, la liste des 11 variables et un `Historique`. Les classes `VariableNumerique` et `VariableCategorielle` héritent de la classe abstraite `Variable` et redéfinissent chacune `valider`.

## Nettoyage des données

| Correction | Raison |
| --- | --- |
| Garder seulement Diesel et Essence (95 voitures CNG/LPG retirées) | Leur consommation est en km/kg, pas comparable aux km/L |
| Retirer `owner = "Test Drive Car"` (5 lignes) | Ce ne sont pas de vraies voitures d'occasion |
| Extraire le nombre de `mileage`, `engine` et `max_power` | Ces colonnes contenaient du texte (« 1248 CC ») |
| Créer `marque` (premier mot de `name`) ; marques de moins de 10 voitures regroupées en « Autre » | Le nom complet a des milliers de versions inutilisables ; la marque donne une vingtaine de catégories |
| Supprimer `name` et `torque` | `torque` mélange formats et unités (Nm, kgm, plages de régime) |
| Supprimer les doublons, **après** avoir retiré `name` | Une même annonce dans l'entraînement et le test gonflerait le score ; 19 copies n'étaient visibles qu'une fois `name` retirée |
| Supprimer les lignes avec valeurs manquantes (environ 3 %) | Peu de lignes concernées |
| Retirer puissance = 0, consommation = 0 et plus de 500 000 km | Valeurs impossibles ou erreurs de saisie |
| Garder les voitures de luxe | Ce sont de vraies voitures, pas des erreurs |

Le graphique `figures/exploration.png` montre que la plupart des voitures valent moins d'un million de roupies, avec une longue queue de voitures de luxe, et que les voitures récentes se vendent plus cher.

## Modèle et résultats

- **Problème :** régression (on prédit un nombre).
- **Métrique :** MAE (erreur absolue moyenne, en roupies), compréhensible par un non-informaticien ; R² en complément.
- **Séparation :** 80 % entraînement (5 271 lignes), 20 % test (1 318 lignes), graine fixée (`GRAINE = 22`).
- **Référence :** `DummyRegressor`, qui prédit toujours le prix moyen.
- **Modèle retenu :** `Pipeline` = `OneHotEncoder` sur les colonnes catégorielles + `RandomForestRegressor` (100 arbres, `min_samples_leaf=3`).

| Modèle (ensemble de test) | MAE (roupies) | R² |
| --- | --- | --- |
| Référence (prix moyen) | 291 231 | ≈ 0 |
| Régression linéaire | 164 624 | 0,70 |
| Arbre de décision seul | 107 573 | 0,74 |
| **Forêt aléatoire (retenue)** | **78 815** | **0,90** |

La forêt divise l'erreur de la référence par presque 4. Le graphique `figures/predit_vs_reel.png` compare prix prédits et prix réels.

**Limites :**
- les erreurs sont plus grandes pour les voitures de luxe, peu nombreuses dans les données ;
- une erreur moyenne de 78 815 roupies est faible pour une voiture à 3 millions, mais grande pour une voiture à 150 000 ;
- le modèle reflète le marché indien de l'époque des annonces, pas le marché canadien actuel ;
- il ne connaît pas l'état réel de la voiture (accidents, entretien) ;
- les modèles ont été comparés sur l'ensemble de test ; une validation croisée aurait été plus rigoureuse.

## Tests et couverture

- 8 tests pytest (`tests/test_validation.py`) sur la validation des saisies : cas usuels, cas limites (bornes des intervalles) et cas d'erreur (`pytest.raises`), avec `pytest.approx` pour les flottants.
- Intégration continue : `.github/workflows/tests.yml` lance pytest à chaque push.
- Couverture mesurée avec :

```bash
coverage run -m pytest
coverage report
```

Résultat : 70% (seuls les fichiers importés par les tests sont comptés).

## Outil du chapitre 7

Le **décorateur** `@chronometrer` (dans `modele.py`) enveloppe la fonction `entrainer` pour afficher la durée de chaque entraînement, sans modifier le code de la fonction.

## Documentation consultée

- pandas — [10 minutes to pandas](https://pandas.pydata.org/docs/user_guide/10min.html), [DataFrame.drop_duplicates](https://pandas.pydata.org/docs/reference/api/pandas.DataFrame.drop_duplicates.html), [to_numeric](https://pandas.pydata.org/docs/reference/api/pandas.to_numeric.html)
- scikit-learn — [Getting Started](https://scikit-learn.org/stable/getting_started.html), [train_test_split](https://scikit-learn.org/stable/modules/generated/sklearn.model_selection.train_test_split.html), [ColumnTransformer](https://scikit-learn.org/stable/modules/generated/sklearn.compose.ColumnTransformer.html), [RandomForestRegressor](https://scikit-learn.org/stable/modules/generated/sklearn.ensemble.RandomForestRegressor.html), [Model persistence](https://scikit-learn.org/stable/model_persistence.html)
- Streamlit — [st.text_input](https://docs.streamlit.io/develop/api-reference/widgets/st.text_input), [st.pyplot](https://docs.streamlit.io/develop/api-reference/charts/st.pyplot)

## Utilisation de l'IA

Voir `JOURNAL_IA.md`. Les choix du projet et leur justification sont dans `DECISIONS.md`.
