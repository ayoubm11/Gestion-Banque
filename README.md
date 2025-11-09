# 🏦 Gestion Banque - Application de Gestion Bancaire

<div align="center">

![Bank Management](https://raw.githubusercontent.com/ayoubm11/Gestion-Banque/main/docs/assets/bank-animation.gif)

</div>

## 📋 Description

Application moderne de gestion bancaire permettant de gérer les comptes clients, les opérations bancaires et le suivi des transactions. Cette solution complète offre une interface utilisateur intuitive et des fonctionnalités robustes pour la gestion bancaire quotidienne.

## ⚡ Fonctionnalités Principales

- 👥 Gestion des clients
- 💳 Gestion des comptes bancaires
- 💸 Opérations bancaires (versement, retrait, virement)
- 📊 Historique des transactions
- 📱 Interface responsive et moderne
- 🔒 Authentification sécurisée

## 🛠️ Technologies Utilisées

### Backend
- ☕ Java 17
- 🌱 Spring Boot
- 🎯 Spring Data JPA
- 🔒 Spring Security
- 📊 MySQL Database

### Frontend
- 🅰️ Angular 15
- 🎨 SCSS
- 📱 Material Design
- 📊 NgCharts

## 📊 Diagramme de Classes

```mermaid
classDiagram
    class Client {
        -Long id
        -String nom
        -String prenom
        -String email
        -String telephone
        +getComptes()
        +addCompte()
    }
    
    class Compte {
        -Long id
        -String numeroCompte
        -double solde
        -Date dateCreation
        -TypeCompte type
        +debiter()
        +crediter()
    }
    
    class Operation {
        -Long id
        -Date dateOperation
        -double montant
        -TypeOperation type
        -String description
    }
    
    class TypeCompte {
        <<enumeration>>
        COURANT
        EPARGNE
    }
    
    class TypeOperation {
        <<enumeration>>
        VERSEMENT
        RETRAIT
        VIREMENT
    }

    Client "1" -- "*" Compte : possède
    Compte "1" -- "*" Operation : contient
    Compte .. TypeCompte
    Operation .. TypeOperation
```

## 🏗️ Architecture

```
📦 GCBank (Backend)
 ┣ 📂 src/main/java
 ┃ ┗ 📂 com.gcbank
 ┃   ┣ 📂 controllers
 ┃   ┣ 📂 services
 ┃   ┣ 📂 repositories
 ┃   ┣ 📂 models
 ┃   ┗ 📂 security

📦 GCBank_front (Frontend)
 ┣ 📂 src/app
 ┃ ┣ 📂 core
 ┃ ┃ ┣ 📂 models
 ┃ ┃ ┗ 📂 services
 ┃ ┣ 📂 pages
 ┃ ┃ ┣ 📂 auth
 ┃ ┃ ┣ 📂 clients
 ┃ ┃ ┣ 📂 comptes
 ┃ ┃ ┣ 📂 home
 ┃ ┃ ┗ 📂 operation
 ┃ ┗ 📂 shared
```

## 🚀 Installation et Démarrage

### Backend
```bash
cd GCBank
./mvnw spring-boot:run
```

### Frontend
```bash
cd GCBank_front
npm install
ng serve
```

L'application sera accessible à l'adresse : http://localhost:4200

## 📐 Design Patterns

- 🏭 Factory Pattern
- 🎯 Singleton Pattern
- 📝 Repository Pattern
- 🔄 Observable Pattern

## 🔐 Sécurité

- 🔒 JWT Authentication
- 🛡️ CORS Configuration
- 🔐 Password Encryption
- 🚫 XSS Protection


## 🤝 Contribution

Les contributions sont les bienvenues ! N'hésitez pas à :
1. 🔀 Fork le projet
2. 🌿 Créer une branche (`git checkout -b feature/AmazingFeature`)
3. 💾 Commit vos changements (`git commit -m 'Add some AmazingFeature'`)
4. 📤 Push sur la branche (`git push origin feature/AmazingFeature`)
5. 📩 Ouvrir une Pull Request

## 📝 Licence

Ce projet est sous licence MIT. Voir le fichier `LICENSE` pour plus de détails.

---

<div align="center">
Développé avec ❤️ par Ayoub MOURADI
</div>