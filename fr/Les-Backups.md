***

<h3 align="center">
<b> 
<a href="https://github.com/Motisma479/UFAFAC/wiki/fr_Home">Home</a> | <a href="https://github.com/Motisma479/UFAFAC/wiki/Ajout-de-document">Ajout de document</a> | Les Backups | <a href="https://github.com/Motisma479/UFAFAC/wiki/Mode-de-recherche">Mode de recherche</a> | <a href="https://github.com/Motisma479/UFAFAC/wiki/Les-Tags">Les Tags</a>
</b>
</h3>

***
La database de l'application (l'ensemble des données) est automatiquement sauvegardée à chaque fois qu'un document est modifié ou créé.
Cela permet de conserver les données même en cas de fermeture prématurée de l'application.  
Toutefois, il est parfois utile de sauvegarder la base de données à un moment précis, par exemple afin de la transférer ou de garder une sauvegarde si un problème survient dans l'application au moment de la sauvegarde. C'est pourquoi l'application intègre un système de backup.

# Utilisation des backups

Les backups représentent une sauvegarde de la base de données à un moment précis. Elles contiennent toutes les données à l'exception des fichiers présent sur l'ordinateur référencés dans les documents (les références sont sauvegardées).

## Créer une backup

Afin de créer une backup, il suffit de sélectionner "Fichier" dans la barre de menu, puis "Exporter une sauvegarde". Cela va créer un fichier dans le dossier "Backups" nommé selon la norme suivante : "Database_backup_(date)-(heure).back"

## Charger une backup

Pour recharger une backup, il suffit de sélectionner "Fichier" dans la barre de menu, puis "Importer une sauvegarde". une fenêtre va s'ouvrir, permettant de sélectionner le fichier à charger.