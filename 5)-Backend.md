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

=> Définir la structure des données

### 2) Repository 
C'est une interface pour interagir avec la base de données, permettant les opérations CRUD (Create, Read, Update, Delete).

=> Interagir avec la base de données

### 3) DTOs (Data Transfer Objects)
Ce sont des objets utilisés pour transférer des données entre les différentes couches de l'application, souvent utilisés pour les échanges entre le client et le serveur.

=> Transférer les données entre les couches

### 4) Service
Il contient la logique métier de l'application, orchestrant les opérations entre les repositories et les controllers.

=> Implémenter la logique métier

### 5) Validation 
Il assure que les données respectent certaines règles avant d'être traitées ou stockées.

=> Ajoutez des validations aux DTOs et/ou entities pour garantir l'intégrité des données

### 6) Controller
Il gère les requêtes HTTP entrantes, traite les entrées de l'utilisateur, appelle les services nécessaires et renvoie les réponses appropriées.

=> Gérer les requêtes et orchestrer les appels aux services.

