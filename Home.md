Welcome to the PixelWar wiki!

# Principe du site 
## Les différentes parties du site
### Login

La page de connexion demande :
- un utilisateur 
- un mot de passe
- un bouton cliquable permettant de garder en mémoire l'utilisateur

Comment cela fonctionne ?

Une base SQL est crée / réutilisée, elle contient: 
- un identifiant unique
- l'email 
- le mot de passe ( chiffré en SHA-256)
- le nom d'utilisateur

A chaque connexion le mot de passe est chiffré et comparé aux hash dans la base de donnée.

### Enregistrement

L'utilisateur doit se créer un compte contenant : 
- un nom d'utilisateur
- un email
- un mot de passe
 
Une fois cela rempli le compte est envoyé à la base SQL qui l'ajoute et le prendra en compte pour la prochaine connexion.

### Canvas et page d'accueil 

La page d'accueil est une simple page qui redirige vers le Canvas.

Le Canvas lui permet d'afficher le Canvas rempli de pixel grâce au script javascript.

Ce script lit un fichier CSV rempli avec les codes RGBA de chaque pixel.

![Canvas](https://cdn.discordapp.com/attachments/900482888791900161/971039427973484586/unknown.png)
![Canvas.csv](https://cdn.discordapp.com/attachments/900482888791900161/971039844170104912/unknown.png)

***
[!] Reste à ajouter la fonctionnalité permettant de modifier les pixels ( arrive bientôt)
***

## Les pistes d'améliorations 
### Serveur, requêtes et propreté du code

- [ ] Terminer partie serveur ( 2ème serveur qui gère le csv)
- [ ] Faire le script python qui gère intégration du csv (lien entre page et serveurs)
- [ ] Optimiser serveur (envoyer que la modification et non pas la grille entière à chaque fois)
- [ ] Patch bug zoom ( les coordonnées tendent vers 500 quand on zoom)
- [ ] Patch tous les bugs mineurs
- [ ] Setup les serveurs et héberger une version bêta du site online
- [ ] Ajouter des sécurités pour éviter bots  
- [ ] Récupérer la grille non pas grâce aux requêtes python mais grâce à une api   
- [ ] Clean site entier

Le schéma présentant les requêtes + fonctionnalités de modification du code :

![schema](https://raw.githubusercontent.com/BananeChocolat/PixelWar/main/presentation/%20SchemaServer.drawio.png)
