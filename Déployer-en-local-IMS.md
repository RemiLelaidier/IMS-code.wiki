# Pré-requis Client / Serveur :
- Un serveur local (Apache, si Nginx prenez soin de faire le vHost associé)
- Une base de données MySQL
- PHP >= 7.0 (opcache non requis mais recommandé)
- Polymer-CLI pour servir le client : [Polymer docs](https://www.polymer-project.org/2.0/docs/tools/polymer-cli)

# Client :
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

