# Prompt à coller dans Claude Code (lancé dans ce dossier)

---

Ce dossier contient un petit projet étudiant de Méthodes numériques (IMT Atlantique) : démixage d'une image hyperspectrale en Julia, en série puis en parallèle avec `Distributed`. Le livrable est `Rapport_demixage.ipynb`, à rendre aujourd'hui. Le code et les commentaires sont déjà écrits. Garde-le **simple** : pas de nouvelles fonctionnalités, pas de restructuration, pas de nouveaux fichiers de code.

1. **Données.** Si `data/project_data.mat` manque, extrais-le de `"../mini projet/data_project_nummet.zip"` et copie-le dans `data/`.
2. **Environnement.** Lance `julia --project=. -e 'using Pkg; Pkg.instantiate()'`. Si `jupyter kernelspec list` ne montre aucun noyau Julia, installe IJulia dans l'environnement global : `julia -e 'using Pkg; Pkg.add("IJulia")'`.
3. **Workers.** Règle `NB_WORKERS` (cellule de mise en place) sur le nombre de cœurs physiques donné par `lscpu`.
4. **Exécution.** Lance `jupyter nbconvert --to notebook --execute --inplace --ExecutePreprocessor.timeout=-1 --ExecutePreprocessor.kernel_name=<noyau julia> Rapport_demixage.ipynb`. Corrige chaque erreur avec le plus petit changement possible. Si tout prend plus d'une quinzaine de minutes, réduis les tailles de la section 7.1.
5. **Interprétations.** Les cellules qui commencent par `<!-- A_VERIFIER -->` ont été écrites avant d'avoir les résultats. Pour chacune, lis les sorties texte et regarde les figures (extrais les PNG du notebook), puis corrige le texte s'il ne correspond pas à ce qu'on voit. Style : français, sobre, court, sans chiffres inventés. Supprime ensuite le commentaire `<!-- A_VERIFIER -->`.
6. **Exécution finale.** Relance l'exécution complète pour que les sorties et le texte soient cohérents. Vérifie qu'aucune cellule n'a d'erreur et qu'il ne reste aucun `A_VERIFIER`.
7. **README.** Remplace « (à compléter avec les valeurs mesurées) » par 2 ou 3 lignes de résultats mesurés (accélération avec N workers, temps sur l'image complète) et le nom du processeur.
8. **Fin.** Ne pousse rien sur Git et ne dépose rien sur Moodle. Donne-moi un résumé court : ce que tu as corrigé et les chiffres clés.
