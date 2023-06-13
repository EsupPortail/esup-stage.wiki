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
1. Découper la chaîne des certificats publics contenu dans le fichier ca.crt**
```shell
[user@computer ~/tmp]$ csplit -s -z -f cacrt- ca.crt '/-----BEGIN CERTIFICATE-----/' '{*}'
[user@computer ~/tmp]$ ls -1
cacrt-00
cacrt-01
ca.crt
```
2. Créer/Importer la series des certificats issus du ca.crt dans un nouveau truststore**
```shell
[user@computer ~/tmp]$ ls -1 cacrt-* | while read item; do \
	echo "Import un certificat de la chaine de certification '${item}' :"; \
	keytool -keystore truststore.jks -storepass my_password \
		-alias ${item} -import -noprompt -file ${item}; \
  done
Import un certificat de la chaine de certification 'cacrt-00' :
Certificate was added to keystore
Import un certificat de la chaine de certification 'cacrt-01' :
Certificate was added to keystore
[user@computer ~/tmp]$
```
3. Vérifier le contenu du truststore**<br>
```shell
[user@computer ~/tmp]$ keytool -list -v -keystore truststore.jks -storepass my_password \
	| grep -C 5 'Entry type: trustedCertEntry' \
	| grep -E '^(Alias name|Entry type|Issuer|Valid from):'
Alias name: cacrt-00
Entry type: trustedCertEntry
Issuer: ...
Valid from: ...
Alias name: cacrt-01
Entry type: trustedCertEntry
Issuer: ...
Valid from: ...
[user@computer ~/tmp]$
```
4. Ajouter un autre service avec son certificat public**<br>
Si vous avez d'autres services HTTPS n'utilisant pas le CA de votre établissement, vous pouvez importer le certificat de service externe dans votre truststore.

* récupérer le certificat de ce service externe
* importer ce fichier certificat manuellement dans le truststore

Exemple avec l'API de test de Docaposte
1. Récupérer le certificat
```
[user@computer ~/tmp]$ openssl s_client -showcerts -connect demo-parapheur.dfast.fr:443 </dev/null 2>/dev/null|openssl x509 -outform PEM > demo-parapheur.pem
```
2. Ajout au magasin trustore
```shell
[user@computer ~/tmp]$ keytool -keystore truststore.jks -storepass my_password \
	-alias 'demo-parapheur' -import -noprompt -file demo-parapheur.pem
Certificate was added to keystore
[user@computer ~/tmp]$
```
5. Exporter votre truststore<br>
Exporter ce fichier 'truststore.jks' vers votre serveur esup-stage et retenez le mot de passe de celui-ci.

* Reporter cette config du truststore dans la variable 'CATALINA_OPTS' de votre tomcat (voir section suivante 'Lanceur Tomcat')
* Reporter cette config du truststore dans la config d'esup-stage, voir les propriétés 'docaposte.truststore.\*' dans le fichier /etc/estage/estage.properties

# Lanceur Tomcat