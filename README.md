# 🚀 Pipeline CI/CD : Jenkins, GitHub, Docker & ngrok

![CI/CD](https://img.shields.io/badge/CI%2FCD-Jenkins-orange?style=for-the-badge&logo=jenkins)
![GitHub](https://img.shields.io/badge/GitHub-Webhooks-black?style=for-the-badge&logo=github)
![Docker](https://img.shields.io/badge/Docker-Containers-blue?style=for-the-badge&logo=docker)
![Spring Boot](https://img.shields.io/badge/Spring--Boot-3.2.1-brightgreen?style=for-the-badge&logo=springboot)

Ce projet illustre la mise en place d'une chaîne de déploiement continu (**CI/CD**) complète pour une application microservice Spring Boot. L'objectif est d'automatiser le cycle de vie du logiciel : du commit sur GitHub jusqu'au déploiement dans un conteneur Docker, en passant par Jenkins.

---

## 🏗️ Architecture du Projet

Le flux de travail (workflow) est le suivant :
1.  **GitHub** : Hébergement du code source.
2.  **ngrok** : Tunneling pour exposer l'instance Jenkins locale au web.
3.  **GitHub Webhooks** : Notification de Jenkins lors de chaque `push`.
4.  **Jenkins** : 
    - Récupération du code.
    - Compilation et tests avec **Maven**.
    - Construction de l'image **Docker**.
    - Push/Exécution de l'image.
5.  **Docker** : Déploiement de l'application `sales-service`.

---

## 🛠️ Technologies Utilisées

- **Backend** : Java 17, Spring Boot 3.2.1
- **Base de données** : PostgreSQL
- **Automatisation** : Jenkins
- **Conteneurisation** : Docker
- **Connectivité** : ngrok (pour les webhooks GitHub localisés)

---

## 🚀 Mise en Route

### 1. Prérequis
- Java 17 installé.
- Maven installé.
- Docker & Docker Desktop.
- Jenkins installé (localement ou via Docker).
- Un compte ngrok.

### 2. Configuration de ngrok (Webhook)
Pour permettre à GitHub d'envoyer des requêtes à votre Jenkins local :
```bash
ngrok http 8080
```
Copiez l'URL fournie par ngrok et configurez-la dans les paramètres de votre dépôt GitHub (Settings > Webhooks).

### 3. Construction Locale
```bash
cd sales-service
./mvnw clean package
```

### 4. Déploiement avec Docker
```bash
docker build -t sales-service ./sales-service
docker run -p 8080:8080 sales-service
```

---

## 📂 Structure du Répertoire

- `sales-service/` : Le microservice principal de gestion des ventes.
  - `src/` : Code source Spring Boot.
  - `Dockerfile` : Instructions pour la création de l'image.
  - `pom.xml` : Configuration Maven du projet.

---

## 🧪 Endpoints API

- **Health Check** : `GET /health` - Vérifie l'état de l'application.
- **Sales API** : Base URL `/api/sales` (à implémenter).

---

## 📋 Configuration Jenkins (Pipeline)

Dans Jenkins, créez un nouveau "Pipeline" et liez-le à ce dépôt. Utilisez le déclencheur "GitHub hook trigger for GITScm polling" pour l'automatisation.

> **Note** : Assurez-vous que Jenkins a les plugins Docker et Maven installés et configurés.

---

## 👨‍💻 Auteur

- **[Votre Nom]** - *Développeur FullStack / DevOps*

---
*Ce projet fait partie du TP-30 sur les pipelines CI/CD.*
