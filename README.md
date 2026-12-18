# Démixage hyperspectral parallèle en Julia

Mini-projet *Méthodes numériques*, MCE, IMT Atlantique : Amaury, Anthony, Lucas, Silas.

Le livrable est le notebook **`Rapport_demixage.ipynb`**. Il contient tout le code (aucun fichier externe à inclure) :
descente de gradient projetée (positivité et somme à 1), parallélisation par blocs de pixels avec `pmap`,
et étude des temps selon la taille de l'image, le nombre de workers et le critère d'arrêt.

## Lancer le notebook

1. Copier `project_data.mat` dans `data/`.
2. `julia --project=. -e 'using Pkg; Pkg.instantiate()'`
3. Ouvrir le notebook avec un noyau Julia (IJulia), régler `NB_WORKERS` sur le nombre de cœurs physiques, puis *Restart & Run All*.

## Résultats principaux

Mesures sur un Intel Core i5-1145G7 (4 cœurs physiques) :

- Accélération d'environ 1,4 sur une image de 150 × 150 pixels, atteinte dès 2 workers puis stable jusqu'à 4 (contention mémoire entre les workers).
- Image complète (300 × 300) : 10 à 12 s avec 4 workers, erreur relative de reconstruction de 0,15.
- Passer de `tol = 1e-4` à `1e-5` double presque le temps sans améliorer l'erreur.
