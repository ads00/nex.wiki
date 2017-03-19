# Notification

Les fonctionnalités fournies par le module **nxs** permettent de créer un système de notification personnalisé.

**Exemple**  

Prenons un serveur C qui possède une ressource **News** qui ajoute régulièrement des ressources de type **news**, **cinema** et **news**, **technologie**  
Un serveur D qui possède une ressource **Film à venir** de type **movie**  

L'utilisateur crée sur son serveur une ressource **Notification**  qu'il connecte au serveur C et D via une connexion de type **track**.  
Il peut ensuite définir les fitres de notification, par exemple il sera notifié quand : 
 - une ressource de type **cinema** est ajoutée sur le serveur C
 - une ressource de type **film** est ajoutée avec un champs **genre** = **SF**, **Triller** et une date de sortie = **_date actuelle_**

L'utilisateur peut ensuite définir une commande pour les ressources notifiées.  

Il peut par exemple choisir d'exécuter une commande qui va envoyer une notification au client ou alors ajouter la ressource notifiée dans **Notification** et / ou dans une ressource **Films à voir** en convertissant la ressource notifiée vers son modèle de ressource pour les films.

