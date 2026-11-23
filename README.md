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

# CI (Continuous Integration)
Compilation du code.
Exécution des tests unitaires.
Génération du fichier JAR.

## BUILD

    mvn clean package
    
 Chaque étudiant construire le fichier JAR pour chaque microservice
des fichiers JAR seront créer
#### Par exemple : 

    java -jar target/Calculatrice-Service-0.0.1-SNAPSHOT.jar

    En cas ou MVN n'est pas installe
    mvnw.cmd clean install
    mvnw.cmd spring-boot:run
    
## TEST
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

## N.B : CI (Continuous Integration) au niveau du workflow action
dans YAML
- name: Build
run: mvn clean package

# CD (Continuous Delivery)
Utilisation du Dockerfile pour construire l'image Docker.
Publication de l'image dans Docker Hub.
Utilisation de Docker Compose pour orchestrer les microservices et réaliser les tests d'intégration.

## RELEASE
Pour le préparation au déploiement, chaque microservice doit contenir :

Le fichier JAR généré précédemment sera utilisé pour conteneuriser et déployer l'application à l'aide de Docker.

Créer un Dockerfile pour chaque microservice au même niveau que le pom.xml


   ## Lancer avec utilisation de conteneur
    Remarque :il faut activer docker   
   
   Il faut buileder les images, il faut utiliser Dockerfile qui sert à :

définir l'environnement d'exécution ;
empaqueter le JAR dans une image Docker ;
construire une image exécutable.

#### Exemple Dockerfile
    FROM eclipse-temurin:17-jdk
    WORKDIR /app
    COPY target/*.jar app.jar
    ENTRYPOINT ["java","-jar","app.jar"]

#### N.B
    on peut ajouter MVN dans Dockerfile, sinon on le specifie dans la partie CI

#### Construction de l'image Docker
       cd Eureka-Service
       docker build -t eureka-Service .
       
    docker build	Demande à Docker de construire une image à partir d'un Dockerfile.
    -t	(tag) permet de donner un nom à l'image créée.
    calculatrice-service	Nom attribué à l'image Docker.
    .	Contexte de construction : le répertoire courant où Docker va chercher le Dockerfile et les fichiers nécessaires.
    
#### N.B
    Par la suite ce build sera déclaré dans Docker Compose
       eureka-Service :
          build: ./Eureka-Service
 À partir du dossier où se trouve docker-compose.yml, va dans le sous-dossier Eureka-Service et utilise le Dockerfile qui s'y trouve.
#### Vérification de l'image
    docker images

 ####  Eureka-Service
     docker run -d -p 8761:8761 eureka-service
     crée un conteneur à partir de cette image.
     http://localhost:8761

#### N.B
 Meme principe pour les autres microservices, il faut buileder leurs images,

### docker-compose.yml
Le fichier docker-compose.yml est unique et placé à la racine.
## Exemple docker-compose.yml
    services:

      mysql:
        image: mysql:8.0
        container_name: mysql
        ports:
          - "3306:3306"
        environment:
          MYSQL_ROOT_PASSWORD: root
          MYSQL_DATABASE: calculdb1
        networks:
          - micro-net

      eureka-server:
        build: ./Eureka-Service
        image: eureka-service
        container_name: eureka-server
        ports:
          - "8761:8761"
        networks:
          - micro-net

      calculatrice-service:
        build: ./Caculatrice-Service
        image: calculatrice-service
        container_name: calculatrice-service
        ports:
          - "8084:8084"
        depends_on:
          - mysql
          - eureka-server
        environment:
          EUREKA_CLIENT_SERVICEURL_DEFAULTZONE: http://eureka-server:8761/eureka/
          SPRING_DATASOURCE_URL: jdbc:mysql://mysql:3306/calculdb1?createDatabaseIfNotExist=true
          SPRING_DATASOURCE_USERNAME: root
          SPRING_DATASOURCE_PASSWORD: root
        networks:
          - micro-net

      calculstatistique-service:
        build: ./CalculStatistique-Service
        image: calculstatistique-service
        container_name: calculstatistique-service
        ports:
          - "8083:8083"
        depends_on:
          - eureka-server
        environment:
          EUREKA_CLIENT_SERVICEURL_DEFAULTZONE: http://eureka-server:8761/eureka/
        networks:
          - micro-net
      gateway-service:
        build: ./Gateway-Service
        image: gateway-service
        container_name: gateway-service
        ports:
          - "8181:8181"
        depends_on:
          - eureka-server
        environment:
          EUREKA_CLIENT_SERVICEURL_DEFAULTZONE: http://eureka-server:8761/eureka/
        networks:
          - micro-net

    networks:
      micro-net:
        driver: bridge
--------------------------------------------    
docker compose up -d
    
les conteneurs seront réellement lancés.

# PIPLINE CI/CD

# GitHub Actions permet d'automatiser les étapes précédentes : Build, Test, Release
compile les 4 projets ;
construit les images Docker ;
lance les conteneurs ;
affiche les logs d'Eureka ;
arrête les conteneurs.

Depuis la racine du projet :


mkdir .github\workflows
Puis créez le fichier :
 .github\workflows\ci.yml

 git remote -v
Sinon
git remote set-url origin https://github.com/Zayanifss/msCalculEurikaDOA.git

Récupérer le token profil / SettingsDeveloper Settings / token classic / generete / New personal access token (classic /repo
git branch

git pull origin main --allow-unrelated-histories

git status


git add .
git commit -m "Ajout GitHub Actions CI"
git push

Ouvrez le dépôt msCalculEurikaDOA-CI
Cliquez sur Actions

## Remarque
À partir du pipeline DevOps

Dans GitHub Actions, GitLab CI ou Jenkins, le pipeline peut générer automatiquement :

la version du JAR
l'image Docker créée
les commandes de déploiement
les rapports de tests

et publier ces informations sous forme d'artefacts ou de pages web.

mvn test
→ docker build
→ docker push
→ docker compose up




ci.yaml


    name: Docker Compose CI

    on:
      push:
        branches: [ "main" ]
      pull_request:
        branches: [ "main" ]

    jobs:
      docker-compose-test:
        runs-on: ubuntu-latest

        steps:
          - name: Checkout source code
            uses: actions/checkout@v4

          - name: Build Docker images
            run: docker compose build

          - name: Start containers
            run: docker compose up -d

          - name: Wait containers
            run: sleep 60

          - name: Display running containers
            run: docker ps

          - name: Show logs
            if: always()
            run: docker compose logs

          - name: Stop containers
            if: always()
            run: docker compose down





     
# CD (Continuous Deployment)
     
