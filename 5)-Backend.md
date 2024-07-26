 Créer un endpoint -> controller
 Créer un service -> service
 Créer un repository -> repository
 Créer un "DTO" (Data Transfer Objects)
 Créer une entité -> entity (type de class / objet)
 API
 Validation
 Logique métier
 Communication BDD

# **IMPLEMENTATION DU BACKEND**

### 1) Entity
Elle Représente les objets de la base de données sous forme de classes Java.

### 1) Repository 
### 1) Entity
### 1) Entity
### 1) Entity
### 1) Entity
Repository :

Rôle : Interface pour interagir avec la base de données, permettant les opérations CRUD (Create, Read, Update, Delete).
Exemple : UserRepository avec des méthodes comme findById ou save.
DTOs (Data Transfer Objects) :

Rôle : Objets utilisés pour transférer des données entre les différentes couches de l'application, souvent utilisés pour les échanges entre le client et le serveur.
Exemple : UserDTO avec des champs similaires à l'entité User, mais sans la logique métier.
Service :

Rôle : Contient la logique métier de l'application, orchestrant les opérations entre les repositories et les controllers.
Exemple : UserService avec des méthodes comme createUser, getUserById.
Validation :

Rôle : Assure que les données respectent certaines règles avant d'être traitées ou stockées.
Exemple : Annotations comme @NotNull, @Size dans les DTOs ou entities.
Controller :

Rôle : Gère les requêtes HTTP entrantes, traite les entrées de l'utilisateur, appelle les services nécessaires et renvoie les réponses appropriées.
Exemple : UserController avec des endpoints comme GET /users, POST /users.
Ordre Logique de Création
Entities : Créez d'abord les entités pour définir la structure des données.
Repository : Ensuite, créez les repositories pour interagir avec la base de données.
DTOs : Créez des DTOs pour le transfert de données entre les couches.
Validation : Ajoutez des validations aux DTOs et/ou entities pour garantir l'intégrité des données.
Service : Créez des services pour implémenter la logique métier.
Controller : Enfin, créez les controllers pour gérer les requêtes et orchestrer les appels aux services.
En suivant cet ordre, vous construisez votre application de manière structurée et logique, en veillant à ce que chaque couche ait une responsabilité claire et distincte.






