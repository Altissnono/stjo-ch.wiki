Ce code PHP établit une connexion à une base de données MySQL et récupère toutes les données de la table "fiche-animal" de cette base de données. Ensuite, il convertit ces données en un format JSON et l'affiche.

Le code commence par définir l'en-tête "Access-Control-Allow-Origin" pour autoriser les requêtes provenant de domaines différents. Cela permet à d'autres sites web d'accéder à ce fichier PHP et d'obtenir les données JSON.

Ensuite, le code définit les informations de connexion à la base de données. Le nom d'utilisateur, le mot de passe et le nom de la base de données sont stockés dans des variables.

Le code utilise ensuite la classe "mysqli" pour établir une connexion à la base de données en utilisant les informations de connexion définies précédemment. Si la connexion échoue, le code affiche un message d'erreur.

Le code exécute ensuite une requête SQL pour récupérer toutes les données de la table "fiche-animal". Les données sont stockées dans la variable "result".

Le code parcourt ensuite les résultats de la requête et stocke chaque ligne dans un tableau associatif appelé "data".

Enfin, le code définit l'en-tête "Content-Type" pour spécifier que la réponse sera en format JSON, convertit le tableau "data" en JSON en utilisant la fonction "json_encode", et affiche le résultat.

Finalement, le code ferme la connexion à la base de données avec la méthode "close" de l'objet "mysqli".