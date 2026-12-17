# Git pas à pas

## Une fois
```bash
git config --global user.name "Prénom Nom"
git config --global user.email "adresse du compte GitHub"
git clone https://github.com/mrodriguesbeweb/tssr-tp08-securisation-acces.git
cd tssr-tp08-securisation-acces
```

## Pour sa tâche
```bash
git switch main && git pull
git switch -c t04-gpo-mdp
git status
git add gpo/
git commit -m "T04: ajoute la politique de mot de passe"
git push -u origin t04-gpo-mdp
```
Ouvrir ensuite la pull request sur GitHub.

## Résoudre un conflit
```bash
git fetch
git merge origin/main
```
Ouvrir le fichier signalé, garder les deux apports utiles, supprimer les marques `<<<<<<<`, `=======`, `>>>>>>>`, puis :
```bash
git add docs/matrice-flux.csv
git commit
git push
```
En cas de doute : `git merge --abort` et demander au binôme.
