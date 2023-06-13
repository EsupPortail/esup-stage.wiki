# Tomcat certificats
Documentation d'aide à la configuration des certificats TLS gérés du process Java relatif à Esup-Stage.

## Définitions
Java sépare le magasin de certificats à utiliser en 2 catégories :

* keystore : magasin de certificats qui contient des clés privées d'authentification ou de sécurité
* truststore : magasin de certificats qui contient les certificats publics qui sont acceptés

Ces 2 magasins sont stockés dans des fichiers de type JKS ou PKCS12

## Edition de votre truststore
Les applications tomcat devront acceptés certains certificats pour pouvoir accepter les appels web vers d'autres services de votre SI.

L'application Esup-Stage aura surement besoin de se connecter à votre serveur d'authentification SSO en HTTPS (certificat TLS), il faut donc rajouter la confiance de l'Autorité Certification (AC) qui émet les certificats de votre établissement dans le truststore dédié au tomcat.

Nous allons pour cela créer un fichier truststore avec la chaine de certificat de l'AC émettant les certificats de votre établissement

* récupérer le fichier ca.crt de l'AC de votre établissement

Pour l'exemple de création du truststore, nous avons pris le mot de passe 'my_password' mais ceci reste à votre libre choix.