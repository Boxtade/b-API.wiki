# API de b_API.

Elle regroupe un ensemble de service destiné au fonctionnement Boxtade et de b-thinker.

Voici les services proposés par l'api:
* Les tâches de b-thinker (bthinker)
* La gestion des utilisateurs inscrits sur le serveur (users)
* La gestion des mots de passe (users)

## Options via npm
Se positionner dans le dossier b-api et ouvrir une console.

### Test
Lance une série de test unitaire sur les fonctionnalités de l'api.<br>
`npm test`

### Rapport
Lance un rapport HTML des tests unitaire. Ce rapprt se trouve dans b-api/test/raport.html.<br>
`npm run rapport`

### Développement
Lance le serveur en mode développement. Port utilisé : 5012<br>
`npm run debug`

### Production
Lance le server en mode production. Port utilisé : 5002<br>
`npm start`
