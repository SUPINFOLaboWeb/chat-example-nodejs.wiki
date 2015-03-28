## Sommaire
* Fonctionnalités de Chat
* Techniques
* Liens Utiles

## Fonctionnalités du Chat
### Gestion des utilisateurs
Afin d’accéder à l’application de Chat, l’utilisateur devra obligatoirement se connecter. Tout les messages écrits sur le Chat devront être rattachés à l’utilisateur l’ayant écrit. Vous êtes libre de demander les informations utilisateurs dont vous avez besoin.

### Pages
L’application devra contenir un ensemble de pages dont en voici la liste :
* Page de connexion
* Page d’inscription
* Page de profile
* Page de Chat
Vous pouvez bien entendu ajouter d’autre pages selon vos besoins.

### Le Chat
Le chat devra permettre à n’importe quel utilisateur d’envoyer des messages à d’autre utilisateurs. Afin de ne pas avoir tout les utilisateurs à parler à tout les utilisateur, un système de “ rooms” devra être mis en place.

Une “ room “ est un espace d’échange réservé à nombre d’utilisateurs limités. Chaque utilisateur peut créer une ou plusieurs “ room “. Pour chaque room, l’utilisateur ayant créée la chambre pourra inviter d’autre utilisateurs par leur pseudo.

## Techniques
### Stockage
Les informations doivent être contenues dans une base de données. Vous avez le choix de choisir une base de données relationnelle ou NoSQL. Pour vos débuts, il est sans doute plus simple que vous utilisiez la base de données MySQL. Vous pouvez l’installer à partir du [Site Officiel](http://www.mysql.fr/) ou via une installation [WAMP](http://www.wampserver.com/), [MAMP](http://www.mamp.info/en/), ...

Dans un but de rapidité de transition des informations et pour éviter une surcharge de réseau avec un trop de requêtes HTTP, il faudra que vous utilisiez des websockets pour échanger vos informations du chat entre le client et le serveur. Vous avez une librairie vous facilitant sa mise en place dans les liens ci-dessous. Bien entendu, les pages HTML continue à être servies via le protocole HTTP.

## Liens Utiles
* Framework : [ExpressJS](http://expressjs.com/)
* ORM / ODM :
 + [Sequelize](http://sequelize.readthedocs.org/en/latest/)
 + [Mongoose](http://mongoosejs.com/)
* Gestion des utilisateurs : [Passport](http://passportjs.org/)
* Communication via websocket : [Socket.io](http://socket.io/)

Pleins de liens utiles : https://github.com/sindresorhus/awesome-nodejs 