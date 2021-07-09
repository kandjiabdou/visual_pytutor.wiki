Après avoir chargé le notebook, tous les boutons sont créés. Une fois qu'une cellule est de type code et que la métadonnées `visualisation` est `true`, un bouton est directement ajouté à la cellule.

Et si l'option `activer le bouton sur le menu` est coché dans les paramètres de l'extension le bouton `Python tutor` sera présent dans la barre d'outil du notebook.

![Img menu](https://raw.githubusercontent.com/kandjiabdou/blog/master/view-btn-toolbar.png)



Cliquez sur un bouton d'une cellule vous renvoie vers [python tutor](http://pythontutor.com/) pour visualiser les étapes d'exécution du code. Vous pouvez faire cette action en sélectionnant une cellule et  cliquer sur le bouton "Python Tutor" localisé sur le menu toobar .
![Img menu](https://raw.githubusercontent.com/kandjiabdou/blog/master/view-btn-cell.png)
![Img menu](https://raw.githubusercontent.com/kandjiabdou/blog/master/view-pyt.png)

#### Les paramètres sur l'interface de configuration des nbextensions de jupyter.

![view-params](https://raw.githubusercontent.com/kandjiabdou/blog/master/view-params.png)
On peut changer le comportement de l’extension selon les choix de l’utilisateur.
- **checbox** : Si cette case est cochée, le bouton "Python Tutor" est affiché dans le menu de la barre d'outils
- **checbox** : Permet d'ajouter le bouton d'une cellule par défaut.
- **input text** : Choisissez le serveur sur lequel le code est affiché, par défaut, nous utilisons un tuteur python en ligne. Si vous avez pytutor localement, entrez la valeur "http://localhost:8003/".

 #### [Voir les exemples](https://github.com/kandjiabdou/visual_pytutor/tree/master/Exemple)