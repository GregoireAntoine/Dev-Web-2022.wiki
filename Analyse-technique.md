# Architecture 

[Schéma représentant l'architecture de l'application Web]

[Explication textuelle du schéma]

# Backend

Django

### 1. Justification du choix 

Nous avons choisi d'utiliser Django pour diverse raisons. Premièrement, cette technologie se base sur python qui est un langage de programmation très puissant et qui vise à se rependre de plus en plus dans le monde informatique grâce à ses capacités incroyables dans tous les domaines quels qu'ils soient. Ensuite, Django est composé d’un ensemble de composants et de modules qui facilitent un développement plus rapide et est utilisé par quelques-unes des plus grandes entreprises du monde comme Instagram, Mozilla, Spotify, Quora, YouTube, Reddit, Pinterest, Dropbox, bitly, Google, Disqus, etc. Aussi par rapport à l'API et sa fabrication, Django nous propose un framework django REST qui est un framework puissant qui sérialise les données de l’ORM Django qui gère toutes les migrations de bases de données et les requests SQL. 

Django est l’un des frameworks les plus populaires depuis quelques années maintenant et il dispose d’une armée de développeurs professionnels et de soutien du monde entier. Par conséquent, si vous vous perdez en travaillant sur quelque chose dans Django, il existe une énorme communauté où vous pouvez obtenir de l’aide et des conseils d’experts. 

Maintenant si l'on compare Django à son concurrent direct Node.js nous pouvons aussi démontré que l'utilisation de django st plus propice dans notre cas. 
En effet Django fournit une page de gestion des données du backend sous forme de tableau. Le tout étant excessivement bien structuré. Cela permet un gain de temps considérable dans le développement de l'application web étant donné qu'il n'est alors pas nécessaire de construire toute la partie géré à la gestion des données et de la base de données en elle même. 

Django est en python contrairement à Node.js le python est plus facile à apprendre lorsque l'ont désir faire des choses plus poussée contrairement au javascript qui peut devenir assez compliqué. Voici enfin un petit tableau comparatif de node et django.

 ![](https://github.com/GregoireAntoine/Dev-Web-2022/blob/main/image%20wiki/image5wiki.PNG)


### 2. Organisation du code

Le code est divisé en 6 fichiers principaux.

1. view.py

Dans le fichier view va se trouver les class utilisés par les API. Celles-ci sont remplies des fonctions get/post en fonction de ce quelle doivent faire.

2. url.py

Ce fichier va contenir le chemin de chacune des api.

3. admin.py

Ce fichier va contenir ce qui va être afficher dans l'écran de contrôle de base de donnée fournit avec le framework.

4. serializer.py

Ce fichier va contenir autant de class qu'il n'y a d'API. Ces classes définisse la structure de ce que doit renvoyé l'api lorsque on y fait appel.

5. settings.py

Ce fichier va contenir tout les paramètre de Django que ce soit les authentifications pour certaines choses mais aussi les différentes bibliothèque que l'on va utiliser pour ce projet

6. models.py

Ce fichier va définir la structure de la base de donnée : table, key,etc.

### 3. Diagramme de classes UML

[Diagramme de classes] 
[Explication textuelle du diagramme de classes]

### 4. Fonctionnement

Lorsqu'une requête est envoyé en backend, elle est dirigé sur le chemin d'une api par exemple si l'on passe une commande, la "commande" est envoyé au backend, lui regarde dans le fichier url.py l'adresse du chemin indiqué qui est `api/order`. Celui-ci va indiqué au données d'aller se référer au fichier views.py et de regarder la class `OrderAPIView(APIView)`. Cette classe va utiliser les données stocké dans la request et utiliser la fonction post qui va faire appelle à `OrderSerializer(ModelSerializer)` situé dans le fichier Serializer.py. Celui-ci va permettre de savoir quelle donnée sont attendue sous quelle champs et si elles sont contenues dans la request. Ensuite on retourne dans le fichier views.py si les données sont valides elles sont envoyées en base de données et si non, il y a erreur.


# API

[Explication des choix de conception de l'API : Principes de nommage, technologie utilisée, outils,...]

[Lien vers la liste des endpoints documentés](https://github.com/EphecLLN/Dev-Web-2022/wiki/Documentation-de-l'API)

# Base de données : Postegresql

### 1. Justification du choix 

### 2. Diagrammes

[Schémas EA / Relationnel de la DB]
[Texte expliquant les diagrammes et justifiant les choix de conception]


# Frontend 

Angular

### 1. Justification du choix du framework JS

### 2. Justification du choix pour la mise en oeuvre du CSS (Framework?)

### 3. Organisation du code

[Présentation de la structure/hiérarchie des fichiers et dossiers du code source du frontend]

### 4. Apparence

[Quelques screenshots pour montrer le résultat + discussion sur l'évolution depuis les premières maquettes]

### 5.  Fonctionnement

[Explication du fonctionnement du frontend depuis une action utilisateur (clic sur un bouton, envoi de formulaire, ...) jusqu'à l'affichage du résultat. Prendre comme illustration une action qui nécessite un échange avec le backend]