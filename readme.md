# SPA agenda

## Agenda qui utilise la répétition espacé + flash cards


## Technos :

![HTML5](https://img.shields.io/badge/html5-%23E34F26.svg?style=for-the-badge&logo=html5&logoColor=white)
![CSS3](https://img.shields.io/badge/css3-%231572B6.svg?style=for-the-badge&logo=css3&logoColor=white)
![JavaScript](https://img.shields.io/badge/javascript-%23323330.svg?style=for-the-badge&logo=javascript&logoColor=%23F7DF1E)
![NodeJS](https://img.shields.io/badge/node.js-6DA55F?style=for-the-badge&logo=node.js&logoColor=white)
![Express.js](https://img.shields.io/badge/express.js-%23404d59.svg?style=for-the-badge&logo=express&logoColor=%2361DAFB)
![MySQL](https://img.shields.io/badge/mysql-4479A1.svg?style=for-the-badge&logo=mysql&logoColor=white)

## Description:
La base de donnée est mySql, les tables sont disponibles dans le dossier back/sql_tables<br>
Le server est en nodeJs, utilisant express.<br>
Le front utilise le js pour créer une single page application (SPA).<br>
Il est réalisé en POO SOLID avec une architecture models/views/controllers (MVC)
La connexion est sécurisée avec token/bcrypt et cokkies http-only.<br>
Il y a une partie tableau de bord, une partie agenda et une partie flash cards<br>

## Variables d'environnement:
> Créer un fichier .env dans le directory à la racine.<br>
> PORT = 2000<br>
> IDENTIFIANTS= MDB_USER:MDB_PASSWORD<br>
> SECRET_KEY = "ADD_A_SECRET_KEY" <br>

> PORT="2000"<br>
> _HOST="localhost"<br>
> _USER="root"<br>
> _PASSWORD=""<br>
> _DATABASE="ecorcerie"<br>
> _SECRET_KEY="shiufé#zerezezrZREZh5fgh746d8fgh4d6f854h6f5dghfghfhdfgUGJHUKGhk5lhjk7"<br>
> MAGIC_WORD="s4g8548g4fd6hg478fj85g4hj3584f4sdf65s4fsdf@fsdfsd4f57sdf4sgb3j5b7fj435g4jk85b@@@4583k45h834jk5382j4j573i4ghjkv23fg54kb53gffh532k4vg532k4f235g4k532g4k5g2f3jh1"<br>
> NODE_ENV="production"<br>

### Installer node.js

### Ajouter variables d'environnement

### Créer la BDD mySql

### Ajouter les tables (dossier back/sql_tables)

### Installer les dépendances:

`npm install`

### Lancer le serveur:

`node server`

### Lancer l'application:

`npm run dev`
