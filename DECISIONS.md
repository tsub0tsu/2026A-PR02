# Fiche de décisions

Une ligne par choix important, remplie au fil du projet. Les validations A à D ont été présentées à l'auxiliaire d'enseignement.

| Choix | Options envisagées | Choix retenu et justification | Validé par l'auxiliaire (date) |
| --- | --- | --- | --- |
| Domaine (validation A) | [Voitures de luxe] | Automobile : estimer le prix d'une voiture d'occasion est une question concrète et utile pour un utilisateur | — |
| Jeu de données (validation B) | 4 fichiers CarDekho : `car data.csv` (301 lignes), `CAR DETAILS FROM CAR DEKHO.csv` (4 340 lignes, peu de colonnes), `car details v4.csv` (2 059 lignes), `Car details v3.csv` (8 128 lignes) | `Car details v3.csv` : le plus grand, colonnes numériques et catégorielles, critères de l'énoncé respectés (`car data.csv` est sous les 500 lignes) | 5/11/2026 |
| Cible et type de problème (validation C) | Prix de vente (régression), type de carburant (classification) | `selling_price`, régression : la question la plus utile pour un utilisateur | 13/11/2026 |
| Métrique (validation C) | MAE, RMSE, R² | MAE (en roupies, compréhensible) + R² ; RMSE écartée car dominée par quelques voitures de luxe | 13/11/2026 |
| Modèle (validation C) | Régression linéaire, arbre de décision, k plus proches voisins, forêt aléatoire | Forêt aléatoire : MAE 78 815 contre 164 624 (linéaire) et 107 573 (arbre) ; k-PPV écarté car il faut mettre les colonnes à la même échelle | 13/11/2026 |
| Voitures CNG et LPG | Les garder, convertir km/kg en km/L, les retirer | Retirées : unité de consommation différente, seulement 95 voitures | — |
| Colonne `name` | La garder telle quelle, extraire la marque | Extraire la marque, marques de moins de 10 voitures regroupées en « Autre » : le nom complet a des milliers de valeurs vues une ou deux fois | — |
| Moment de la suppression des doublons | Avant ou après le retrait de `name` et `torque` | Après : un test a révélé 19 doublons cachés par un nom légèrement différent ; R² corrigé de 0,93 à 0,90 | — |
| Graine aléatoire | Pas de graine, graine fixe | Graine fixe (`GRAINE = 22`) pour des résultats reproductibles, choisie une fois sans chercher le meilleur score | — |
| Réglages de la forêt | Réglages par défaut, `n_estimators=100` + `min_samples_leaf=3` | Réglages réduits + compression : fichier de 87 Mo à 3,8 Mo (trop lourd pour GitHub), score quasi identique | — |
| Encodage des catégories | Encoder dans l'interface, `pd.get_dummies`, `Pipeline` avec `OneHotEncoder` | `Pipeline` : l'encodage est sauvegardé avec le modèle, l'interface envoie les valeurs brutes sans risque d'erreur | — |
| Technologie d'interface (validation D) | Tkinter, PyQt, Gradio, Streamlit | Streamlit : vue au chapitre 13, affiche directement les figures Matplotlib, peu de code | 13/11/2026 |
| Saisie des nombres | Curseurs, champs numériques bloqués, champs texte | Champs texte : nos classes valident la saisie et affichent un message clair ; une saisie invalide peut être montrée en démo | — |
| Graphique de l'interface | Importance des variables, prédit contre réel, position dans la distribution | Histogramme des prix avec une ligne à l'estimation : l'utilisateur voit tout de suite si sa voiture est dans la moyenne | — |
| Format de l'historique | CSV, JSON | CSV (module `csv`, mode ajout) : une ligne par estimation, facile à afficher en tableau | — |
| Organisation des classes | Validation écrite dans l'interface, classes `Variable` + `Application` | Classe abstraite `Variable` et deux enfants (héritage, polymorphisme), `Application` qui contient modèle, variables et historique (composition) ; la logique devient testable avec pytest | — |
| Point d'entrée | Renommer `interface.py` en `main.py`, `main.py` séparé | `main.py` séparé, interface en fonctions : un module ne garde que des `def` (chapitre 7), et Streamlit relance le script à chaque clic | — |
