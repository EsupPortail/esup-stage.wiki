# Installation ESUP STAGE

### Prérequis

#### 1. Git

Sur RHEL 8 / CentOS 8

```Shell
yum install git
```

Sur Ubuntu 20.04 / Debian

```Shell
apt-get install git
```

#### 2. Java

<p class="callout warning">Version de java minimale : Java OpenJdk 11 (seul cette version a été testé pour ESUP Stage)</p>

##### Installation java OpenJdk 11

**Sous RHEL 8 / CentOS 8**

```wp-block-code
sudo yum -y install  java-11-openjdk java-11-openjdk-devel
```

Vérification de l'installation

```wp-block-code
$ java -version
openjdk version "11.0.12" 2021-07-20 LTS
OpenJDK Runtime Environment 18.9 (build 11.0.12+7-LTS)
OpenJDK 64-Bit Server VM 18.9 (build 11.0.12+7-LTS, mixed mode, sharing)

$ which java
/usr/bin/java
```

 Définir les variables d'environnement Java

```wp-block-code
sudo tee /etc/profile.d/java11.sh <<EOF
export JAVA_HOME=\$(dirname \$(dirname \$(readlink \$(readlink \$(which javac)))))
export PATH=\$PATH:\$JAVA_HOME/bin
export CLASSPATH=.:\$JAVA_HOME/jre/lib:\$JAVA_HOME/lib:\$JAVA_HOME/lib/tools.jar
EOF
```

Appliquer cette commande pour charger vos variables et commencer à utiliser Java

```wp-block-code
source /etc/profile.d/java11.sh
```

**Sous Debian / Ubuntu**

```shell
sudo apt update
sudo apt install openjdk-11-jdk
```

Vous pouvez vérifier l'installation :

```shell
java -version
```

<p class="callout success">Cela devrait donner ceci :</p>

`openjdk version "11.0.7" 2020-04-14`  
`OpenJDK Runtime Environment (build 11.0.7+10-post-Ubuntu-3ubuntu1)`  
`OpenJDK 64-Bit Server VM (build 11.0.7+10-post-Ubuntu-3ubuntu1, mixed mode, sharing)`

<p class="callout info">Remarque : pour changer la version par défaut (en cas de version multiple)</p>

```
sudo update-alternatives --config java
```

#### 3. Apache Maven

##### Installation

Téléchargez Apache Maven depuis son site officiel ou utilisez la commande suivante pour télécharger Apache Maven 3.6.3.

```shell
cd /opt wget https://www-eu.apache.org/dist/maven/maven-3/3.6.3/binaries/apache-maven-3.6.3-bin.tar.gz
```

Extraire maintenant l'archive téléchargée à l'aide de la commande suivante :

```shell
sudo tar xzf apache-maven-3.6.3-bin.tar.gz sudo ln -s apache-maven-3.6.3 maven
```

##### Configuration des variables d'environnement

Définissez maintenant les variables d'environnement en créant un nouveau fichier /etc/profile.d/maven.sh

```shell
sudo vi /etc/profile.d/maven.sh
```

et ajoutez le contenu suivant :

```shell
export M2_HOME=/opt/maven export PATH=${M2_HOME}/bin:${PATH}
```

Chargez maintenant les variables d'environnement dans le shell actuel à l'aide de la commande suivante :

```shell
sudo chmod +x /etc/profile.d/maven.sh
source /etc/profile.d/maven.sh
```

##### Vérifier la version de Maven

<p class="callout success">Apache Maven a été configuré avec succès sur votre système. Utilisez la commande suivante pour vérifier la version de Maven installé sur votre système.</p>

```shell
mvn -version
```

`Apache Maven 3.6.3 (cecedd343002696d0abb50b32b541b8a6ba2883f) Maven home: /opt/maven Java version: 11.0.6, vendor: Oracle Corporation, runtime: /usr/lib/jvm/java-11-openjdk-11.0.6.10-0.el8_1.x86_64 Default locale: en_US, platform encoding: UTF-8 OS name: "linux", version: "4.18.0-147.3.1.el8_1.x86_64", arch: "amd64", family: "unix"`

Enfin, supprimez le fichier d'archive téléchargé du système pour libérer de l'espace disque.

```shell
rm -f apache-maven-3.6.2-bin.tar.gz
```

#### 4. Installation du projet Esup-SIscol

ESUP Stage dépend de ce module pour interroger le SI de scolarité (Apogée) et l'annuaire LDAP

Le projet est hébergé ici : [https://github.com/EsupPortail/esup-siscol](https://github.com/EsupPortail/esup-siscol)

Après installation, vous avez 2 URLs qui seront utilisés dans le fichier de configuration d'ESUP-STAGE ([voir plus bas](#bkmrk-modifcation-du-fichi)) :

`# url du service LDAP`  
`referentiel.ws.ldap_url=https://referentiel.monuniv.fr/ldap`  
`# url du service Apogée`  
`referentiel.ws.apogee_url=https://referentiel.monuniv.fr/apogee`

#### 5. Installation Mariadb

L'installation et la sécurisation de votre base de donnée ne sont pas décrites dans cette documentation.

La création de la base et d'un utilisateur sont décrit dans la partie [La base de donnée](#bkmrk-import-de-la-base-de)

### Clonage du projet

```shell
cd /opt
git clone https://github.com/EsupPortail/esup-stage.git
```

### La base de donnée

#### Création de la base et de l'utilisateur

```SQL
CREATE DATABASE estage;
CREATE USER 'esupstage_user'@'%' IDENTIFIED BY 'password';
GRANT ALL PRIVILEGES ON estage.* TO 'esupstage_user'@'%' WITH GRANT OPTION;
FLUSH PRIVILEGES;
```

#### Import de la base pStage et passage du patch

<p class="callout warning">Si vous n'avez pas de base pStage a reprendre, cette partie est inutile</p>

> Pour importer votre base pStage d'une installation en production, vous devez réaliser un dump, ici le fichier :   
> mysql-pstage-2022-01-25-16h00.sql.gz

Les commandes suivantes permettent d'importer votre dump (pStage) dans votre base estage (ESUP STAGE) :

```Shell
zcat /opt/estage/mysql-pstage-2022-01-25-16h00.sql.gz | mysql -u esupstage_user -p estage
cat /opt/estage/src/main/resources/db/changelog/init-changelog.sql | mysql -u esupstage_user -p estage
```

### Modification du fichier de configuration

```Shell
cd /etc
mkdir estage
cd estage
cp /opt/estage/etc/estage/estage-example.properties estage.properties
```

Modifier le fichier de configuration

```shell
# parametres des URLs pour l'authentication CAS
cas.url.login=https://cas.monuniv.fr/cas/login?service={service}
cas.url.service=https://cas.monuniv.fr/cas/p3/serviceValidate?service={service}&ticket={ticket}&format=json
cas.url.logout=https://cas.monuniv.fr/cas/logout

# parametres base de donnees
appli.datasource.url=jdbc:mariadb://monserversql.monuniv.fr:3306/estage
appli.datasource.username=estage
appli.datasource.password=xxx
appli.datasource.driver=org.mariadb.jdbc.Driver

# url de l'application (notamment utilisée pour envoyer des liens par mail)
appli.url=http://esupstage.monuniv.fr:8080/frontend/#/

# logins des admin technique, séparés par des ; (utilisateurs à créer au 1er lancement pour paramétrer l'application)
appli.admin_technique=xxx;yyy

# identifiant pour l'accès au web services référentiel
referentiel.ws.login=root
referentiel.ws.password=xxx
# url du service LDAP
referentiel.ws.ldap_url=https://referentiel.monuniv.fr/ldap
# url du service Apogée
referentiel.ws.apogee_url=https://referentiel.monuniv.fr/apogee

# mailer
appli.mailer.protocol=smtp
appli.mailer.host=smtp.monuniv.fr
appli.mailer.port=25
appli.mailer.auth=true
appli.mailer.username=username@monuniv.fr
appli.mailer.password=xxx
appli.mailer.from=from@monuniv.fr
# paramètres pour le développement, par défaut disable_delivery=false, delivery_address=null
appli.mailer.disable_delivery=true
appli.mailer.delivery_address=user@monuniv.fr

# chemin vers le dossier contenant les uploads
# pour les logos des centres de gestion il faut que le dossier ${appli.data_dir}/centregestion/logos soit existant sur le serveur
appli.data_dir=/data_esup_stage

```

### Compilation du projet

```Shell
cd /opt/estage
mvn -Pdev -Dmaven.test.skip=true clean package
```

### Déploiement / Lancement de l'application

> Après la compilation, le chemin complet du fichier de déploiement est le suivant : /opt/estage/target/ROOT.war

#### Déploiement TOMCAT

<p class="callout warning">Cette documentation ne va pas décrire l'installation d'un Tomcat. ESUP STAGE a été déployé et testé sur une version TOMCAT 9</p>

Vous pouvez télécharger tomcat ici : [https://tomcat.apache.org/download-90.cgi](https://tomcat.apache.org/download-90.cgi)

Nous considérons par exemple le chemin du répertoire tomcat ainsi : /opt/tomcat-esup-stage

<p class="callout danger">Supprimer (ou déplacer une sauvegarde) votre répertoire /opt/tomcat-esup-stage/webapp/ROOT avant le déploiement </p>

Copier directement votre fichier /opt/estage/target/ROOT.war dans votre répertoire **webapp de tomcat**

```Shell
cp /opt/esupstage/target/ROOT.war /opt/tomcat-esup-stage/webapp/
```

On arrête le tomcat avant et on le redémarre ensuite

```
/opt/tomcat-esup-stage/bin/shutdown.sh
```

<p class="callout info">Pensez à paramétrer les espaces mémoire JVM :  
export JAVA\_OPTS="-Xms1024m -Xmx1024m -XX:MaxPermSize=256m"</p>

Démarrage :

```
/opt/tomcat-esup-stage/bin/startup.sh
```

<p class="callout success">Bravo, l'installation est terminée !  
Vous pouvez y accéder sur http://localhost:8080</p>

<p class="callout info">Lancement direct du war (ne pas utiliser : en cours de debug)  
java -jar /opt/estage/target/ROOT.war</p>

<p class="callout info">Dans le cas de l'utilisation d'un proxy (apache proxypass par exemple) il est conseillé d'utiliser le protocole AJP.</p>

Exemple de configuration Apache :

```
<VirtualHost *:80>
    ServerAdmin admin@monuniv.fr
    ServerName esup-stage.monuniv.fr
    DefaultType text/html
    ProxyRequests off
    ProxyPreserveHost On
    ProxyPass / http://localhost:8080/
    ProxyPassReverse / http://localhost:8080/
</VirtualHost>
```