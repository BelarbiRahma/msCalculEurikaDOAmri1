# Architecture Microservices et Préparation du Pipeline DevOps
## Objectif
préparer la mise en place d'un pipeline DevOps à travers le déploiement et l'exécution d'une architecture microservices basée sur Spring Boot et Spring Cloud (vue en MPI1)
Cette activité permettra aux étudiants de (d') :
Utiliser Git et GitHub pour la gestion du code source.
Se rappeler du fonctionnement d'une architecture microservices et 
Se rappeler de la mise en œuvre un serveur de découverte de services avec Eureka.
Se rappeler de la configuration d'une passerelle d'accès avec Spring Cloud Gateway.
Construire des applications Java avec Maven.
Générer les fichiers exécutables JAR.
Vérifier la communication entre les différents microservices.
Préparer les étapes du pipeline DevOps : Build, Test, Package et Déploiement.
Préparer l'intégration future de Docker et des outils CI/CD.
Cette activité constitue la première étape vers la mise en œuvre d'une chaîne d'intégration et de déploiement continus (CI/CD).

### Prérequis

Avant de commencer, assurez-vous d'avoir installé :

- Java JDK 17 ou version supérieure
- Apache Maven 3.9 ou version supérieure
- Git
- IntelliJ IDEA ou Visual Studio Code

# CODE
Développement des microservices :
Eureka-Service
Calculatrice-Service
CalculStatistique-Service
Gateway-Service

# BUILD

mvnw.cmd clean install
mvnw.cmd spring-boot:run


    mvn clean package
 Chaque étudiant construire le fichier JAR pour chaque microservice
des fichiers JAR seront créer
#### Par exemple : 
    java -jar target/Calculatrice-Service-0.0.1-SNAPSHOT.jar
    
# TEST
   ## Lancer sans utilisation de conteneur
      Eureka-Service
        http://localhost:8761
                http://localhost:8084/api/calcul/somme?a=10&b=20
                
      Calculatrice-Service  
        Rappel : en local activer mysql et si le tableau /calculdb1 existe effacer le a chaque test
        http://localhost:8084/api/calcul/somme?a=10&b=20
        
    CalculStatistique-Service
        http://localhost:8083/api/stats/moyenne?a=10&b=20
    Gateway-Service
        http://localhost:8181/calculatrice-service/api/calcul/somme?a=10&b=20

# RELEASE
Chaque microservice doit contenir :

Le fichier JAR généré précédemment sera utilisé pour conteneuriser et déployer l'application à l'aide de Docker.
Créer un Dockerfile pour chaque microservice au même niveau que le pom.xml


   ## Lancer avec utilisation de conteneur
    Remarque :il faut activer docker   
   
   Il faut buileder les images, il faut utiliser Dockerfile

#### Exemple Dockerfile
    FROM eclipse-temurin:17-jdk
    WORKDIR /app
    COPY target/*.jar app.jar
    ENTRYPOINT ["java","-jar","app.jar"]

#### N.B
    on peut ajoute MVN dans Dockerfile

#### Construction de l'image Docker
       cd Eureka-Service
       docker build -t eureka-Service .
       
    docker build	Demande à Docker de construire une image à partir d'un Dockerfile.
    -t	(tag) permet de donner un nom à l'image créée.
    calculatrice-service	Nom attribué à l'image Docker.
    .	Contexte de construction : le répertoire courant où Docker va chercher le Dockerfile et les fichiers nécessaires.
    
#### N.B
    Par la suite ce build sera déclaré dans Docker Compose
       calculatrice-service :
          build: ./Calculatrice-service 
 À partir du dossier où se trouve docker-compose.yml, va dans le sous-dossier Calculatrice-service et utilise le Dockerfile qui s'y trouve.
#### Vérification de l'image
    docker images
