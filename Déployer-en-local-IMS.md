# Client :
- On installe [NPM](https://www.npmjs.com/get-npm)
- On installe le cli :

```
npm install -g polymer-cli
```

- On installe Bower pour les dépendances :
```
npm install -g bower
```

- On va les chercher pour remplir notre folder bower_components :
```
bower install
```

- Et on sert le client avec le CLI :
```
polymer serve
```

Les modifications sur le code sont visibles après actualisation (un simple F5 suffit) une fois le polymer serve lancé

# Serveur : 
- Installer [Composer](https://getcomposer.org/) (gestionnaire de dépendance PHP)
- Paramétrer les informations de connexion dans votre parameters.yml (du dossier *config*)
- Dans le folder *serv* du repo 
```
composer install
```

- On créé la base de données (qui génère en même temps les modèles etc etc, la magie réside dans le app.php)
```
php bin/console db
```
En cas de soucis, vérifiez les permissions des fichiers et l'utilisateur / groupe de votre serveur web (particulièrement sur Linux/Mac)

- Pour créer un utilisateur :
```
php bin/console user:create
```

- Pour créer un troll : (username: troll, password: cavernes)
```
php bin/console troll:create
```