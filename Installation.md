# Installation et activation de Visual Python Tutor.

Accédez au répertoire jupyter nbextensions si vous avez déjà l'extension de serveur [Jupyter Nbextensions Configurator](#installation-de-jupyter-nbextensions-configurator). Pour trouver le répertoire entrez la ligne de commande suivante.
```bash
jupyter --path
```
Example de chemin "C:/Users/\[username]/anaconda3/share/jupyter/nbextensions"

```bash
git clone https://github.com/kandjiabdou/visual_pytutor.git
cd visual_pytutor
jupyter nbextension install visual_pytutor
jupyter nbextension enable visual_pytutor/main
```

## Installation de Jupyter Nbextensions Configurator
L'extension de serveur `jupyter_nbextensions_configurator` de jupyter fournit des interfaces utilisateur graphiques pour configurer les nbextensions. On peut activer ou désactiver une extension et l’extension se charge automatiquement pour chaque notebook si elle est activée. L'interface rend également leurs fichiers readme et fournit des contrôles pour configurer les options des extensions installées.

Pour ceux qui utilisent conda, vous pouvez désormais obtenir jupyter_nbextensions_configurator depuis l'excellent canal conda-forge en une seule commande:

```bash
conda install -c conda-forge jupyter_nbextensions_configurator
```

Pour ceux qui n'utilisent pas conda, l'installation se déroule en deux étapes:
Installation du package pip. Cela devrait être aussi simple que

```bash
pip install jupyter_nbextensions_configurator
```

Configuration du serveur notebook pour charger l'extension du serveur. Une sous-commande jupyter est fournie pour cela. Vous pouvez activer l'extension de serveur et les extensions de configuration listées ci-dessous pour l'utilisateur actuel avec

```bash
jupyter nbextensions_configurator enable --user
```

Une fois installé, vous devrez redémarrer le serveur de notebook. Une fois redémarré, vous devriez pouvoir trouver les interfaces utilisateur du configurateur comme décrit ci-dessous.
[En savoir plus sur Jupyter Nbextensions Configurator](https://jupyter-contrib-nbextensions.readthedocs.io/en/latest/install.html)