# 🚀 TP — CI/CD avec Jenkins, SonarQube, Docker & GitHub Webhooks

Ce TP montre comment mettre en place une chaîne **CI/CD complète** pour une application microservices en utilisant :

- Jenkins
- SonarQube
- Docker & Docker Compose
- GitHub Webhooks
- Ngrok (pour exposer Jenkins)

---

## 🎯 Objectifs pédagogiques

À la fin de ce TP, l’étudiant sera capable de :

- Installer et configurer **Jenkins**
- Déclarer et configurer les outils :
  - JDK  
  - Maven  
  - SonarScanner
- Déployer **SonarQube avec Docker Compose**
- Créer des **projets et tokens SonarQube** (un par microservice)
- Exposer Jenkins avec **Ngrok**
- Brancher GitHub via **webhooks**
- Créer et exécuter un **pipeline Jenkins multi-stages**
- Automatiser build + analyse + déploiement.

---

## 🧰 Prérequis

### 🔧 Outils nécessaires

- JDK 17 (ou version compatible) + variable **JAVA_HOME**
- Maven
- Git
- Docker + Docker Compose
- Jenkins installé localement
- SonarQube (**déployé via Docker Compose**) + PostgreSQL
- Ngrok (compte + authtoken configuré)
- Compte GitHub avec accès au dépôt

> 💡 **Important :** le pipeline fourni utilise `bat` (Windows).  
> Si vous êtes sous Linux/MacOS → remplacez `bat` par `sh` et adaptez les chemins.

---

### 📚 Connaissances recommandées

- Git : `clone`, `commit`, `push`, webhooks
- Java / Spring Boot : structure d’un projet
- Concepts CI/CD :
  - stages
  - build
  - analyse
  - déploiement automatique

---

## 🏗️ Contexte & Architecture

L’application contient **4 microservices** :

- `car-service`
- `client-service`
- `gateway-service`
- `server-eureka` (Eureka Discovery Server)

Le pipeline CI/CD assure :

### 🔁 CI — Intégration Continue
- compilation avec Maven  
- analyse qualité avec **SonarQube**  
- détection de :
  - bugs
  - vulnérabilités
  - code smells

### 🚀 CD — Déploiement Continu
- déploiement dans des conteneurs Docker
- orchestration via **Docker Compose**

### ⚙️ Automatisation
- Jenkins déclenche automatiquement une exécution
- à chaque **push / pull request**
- grâce au **webhook GitHub** exposé via **Ngrok**

---

## 🔗 Flux global (résumé)

