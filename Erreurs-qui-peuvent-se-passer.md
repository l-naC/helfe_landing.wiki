# Liste des erreurs qui peuvent se passer (selon l'OS, l'installation et autres) et comment les régler.

## Impossible d'installer/update : 
`Wordpress plugin install: Could not create directory`
- Problème de droits/permissions.
- Rencontré sur : Ubuntu

Solution (Ubuntu): 
```
sudo chown -R www-data:www-data wp-content/plugins/
sudo chmod 775 wp-content
sudo chown -R www-data:www-data wp-content/
```

Solution (MacOS) : 
`chown -R _www:_www wp-content`

## Localhost not found :
Soit : 
1. Port déjà utilisé
2. Mauvais port sur navigateur

Solution #1 : 
Changer les ports dans le docker-compose.yml

Solution #2 : 
Changer le port et vérifier le bon port dans le docker-compose.yml