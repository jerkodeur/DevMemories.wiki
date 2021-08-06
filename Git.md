`Retirer de l'historique un fichier ayant été commité`
```
git filter-branch --tree-filter 'rm -rf cheminDuFichier' HEAD
```