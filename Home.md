# Présentation
Nex est un réseau de données structurées composé de serveurs qui communiquent entre eux. Les clients permettent d'accéder à ce réseau.  
Le but est d'organiser les données sous forme d'information structurée appelé **ressource**

## Structure globale
 - ressources : elles stockent les informations
 - modules : ils permettent d'ajouter des fonctionnalités et de traiter les ressources
 - interfaces : elles permettent de visualiser les ressources

## Caractéristiques du réseau

- contrôle de la fiabilité, qualité et durée de vie de l'information
- ressources, types de données et interfaces personnalisables
- connectivité des ressources (pas d'arborescence, seulement des connexions entre ressources)
- mise en place de structures de données et réseaux d'informations simple et rapide
- partage simple et rapide
- gestion des utilisateurs et groupes d'utilisateurs
- synchronisation multiple des données
- recherche avancée (types, propriétés, tags, ressources parents)
- surveillance des ressources paramétrable (notification)
- redondance contrôlée des données
- possibilité de repartir les données sur plusieurs serveurs physiques grâce à la virtualisation

# Ressource

Les ressources permettent de stocker une information sous une structure définie, le but est de représenter une idée (qui peut utiliser plusieurs informations) avec une seule entité.

Structure globale : 
- des types (identification de l'information)
- des connexions (liens logiques)
- des modules (applications de fonctions)
- des interfaces (affichage des informations)

Propriétés globales : 
 - auteur : le créateur de la ressource
 - source : la source de l'information (une personne, une organisation..)
 - fiabilité : permet de contrôler la véracité des informations 
 - qualité : permet de contrôler la qualité des informations présentées
 - langage : le langage requis pour comprendre la ressource

# Connexion

Les ressources peuvent être connectées entre elles par différents types de connexion. Par exemple, sur un forum, on pourrait connecter une ressource de type "message" à une autre avec la connexion "résolution" ou deux questions similaire avec "similitude". On peut ensuite à partir de n'importe quel message retrouver les connexions résolutions en utilisant la connexion "similitude".  
Leur but est donc de créer une logique entre les ressources et réorganiser le réseau si besoin en fonction de ces connexions.

# Partage

Il y a plusieurs façons de partager une ressource.  
 - connexion : un utilisateur peut créer une connexion entre la ressource qu'il veut partager et celle d'un autre utilisateur 
 - transfert :  un utilisateur peut transférer une ressource avec ou sans les données binaires associées
 - synchronisation : un utilisateur peut synchroniser une ressource avec une autre 
 - accessibilité : l'utilisateur donne accès à une ressource sur son serveur
