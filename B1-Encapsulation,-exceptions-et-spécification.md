# Encapsulation
L'encapsulation n'a pas été un grand problème pour ce projet. La plus grande majorité des attributs se trouvant dans la GUI, et étant uniquement modifié dans cette classe, sont donc uniquement accessible dans la classe GUI. Les getters/setters ne sont pas utiles car aucune classe extérieur fait appel à ces attributs.

# Exceptions
Les exceptions sont uniquement utilisées dans la classe Database. Des try/catch entourent chaque requête envoyée vers la db, et renvoient une SQLException si une erreur survient. 

# Spécifications
Une partie des classes est documentée entièrement en spécifiant également les valeurs que la fonction peut reçevoir.

