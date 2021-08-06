`Retirer de l'historique un fichier ayant été commité`
```sh
git filter-branch --tree-filter 'rm -rf cheminDuFichier' HEAD
```