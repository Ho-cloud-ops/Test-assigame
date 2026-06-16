# 🛒 Assigame

![Assigame Logo](docs/logo.png)

## 📖 Présentation

Assigame est une plateforme web de vente et d'achat en ligne permettant aux utilisateurs de publier, consulter et gérer des produits.

L'application offre une interface adaptée aux différents types d'utilisateurs :

- 👤 Clients
- 🏪 Vendeurs
- ⚙️ Administrateurs

Le projet a été développé avec **Spring Boot**, **Thymeleaf**, **PostgreSQL** et **Spring Security**.

---

## 🚀 Fonctionnalités

### 👤 Client
- Inscription et connexion
- Consultation du catalogue
- Recherche de produits
- Consultation des catégories
- Gestion du panier
- Passation de commandes
- Gestion du profil utilisateur

### 🏪 Vendeur
- Tableau de bord vendeur
- Ajout de produits
- Modification de produits
- Suppression de produits
- Gestion des commandes
- Gestion du profil

### ⚙️ Administrateur
- Tableau de bord d'administration
- Gestion des utilisateurs
- Gestion des vendeurs
- Gestion des produits
- Gestion des catégories
- Gestion des types d'utilisateurs
- Suivi des commandes

---

## 🛠 Technologies utilisées

### Backend
- Java 17
- Spring Boot 4
- Spring MVC
- Spring Data JPA
- Spring Security

### Frontend
- HTML5
- CSS3
- JavaScript
- Thymeleaf

### Base de données
- PostgreSQL

### Outils
- Maven
- Git
- GitHub

---

## 📂 Structure du projet

```text
src/
├── main/
│   ├── java/
│   │   ├── controller/
│   │   ├── entity/
│   │   ├── repository/
│   │   ├── service/
│   │   └── security/
│   │
│   └── resources/
│       ├── templates/
│       │   ├── admin/
│       │   ├── vendeur/
│       │   ├── boutique/
│       │   └── auth/
│       │
│       ├── static/
│       └── application.properties
│
└── test/
```

---

## ⚙️ Installation

### 1. Cloner le projet

```bash
git clone https://github.com/votre-utilisateur/test_assigame.git
```

```bash
cd assigame
```

### 2. Configurer PostgreSQL

Créer une base de données :

```sql
CREATE DATABASE bdassigame;
```

### 3. Modifier le fichier

```properties
src/main/resources/application.properties
```

```properties
spring.datasource.url=jdbc:postgresql://localhost:5432/bdassigame
spring.datasource.username=postgres
spring.datasource.password=votre_mot_de_passe
```

### 4. Lancer l'application

```bash
mvn spring-boot:run
```

ou

```bash
./mvnw spring-boot:run
```

---

## 🌐 Accès à l'application

Une fois démarrée :

```text
http://localhost:8081
```

---

## 🔐 Sécurité

Le projet utilise :

- Spring Security
- Authentification des utilisateurs
- Gestion des rôles
- Protection des accès selon les privilèges

---

## 📸 Captures d'écran

Ajouter ici :

- Page d'accueil
- Catalogue
- Tableau de bord administrateur
- Tableau de bord vendeur
- Panier

---

## 👨‍💻 Équipe de développement

Projet réalisé dans le cadre d'un projet académique à ESGIS.

### Membres

- Honoré N'Tsakpe
- [Nom membre 2]
- [Nom membre 3]
- [Nom membre 4]

---

## 📄 Licence

Projet académique destiné à l'apprentissage et à la démonstration des technologies Spring Boot.

---

## ⭐ Contribution

Les contributions sont les bienvenues.

1. Fork du projet
2. Création d'une branche

```bash
git checkout -b nouvelle-fonctionnalite
```

3. Commit

```bash
git commit -m "Ajout d'une nouvelle fonctionnalité"
```

4. Push

```bash
git push origin nouvelle-fonctionnalite
```

5. Création d'une Pull Request

---

# Assigame

**Achetez • Vendez • En toute confiance**
