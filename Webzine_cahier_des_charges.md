# Boul1peu : Cahier des charges  
## Réalisation d'un projet d'application web dynamique

---

## 1. Définition des parties

**Le prestataire** :  
Francis Senga-Vita, étudiant en 2ème année Web Developer à l'EAFC Fléron.  
sixfranc7@gmail.com

**Le client** :  
Benjamin Césard Buhendwa Baduka, étudiant en communication à l’HEPL de Jemeppe.  
benjabaduka@hotmail.com

---

## 2. Contexte du projet

### 2.1 Contexte initial

Ce projet est réalisé par le prestataire dans le cadre du cours de projet web dynamique dispensé à la section Web Developer de l’EAFC Fléron.

Le client, Benjamin Césard Buhendwa Baduka, étudiant en communication à l’HEPL de Jemeppe, souhaite disposer d’un site web lui permettant de gérer et publier des articles sur l'actualité du rap. Ce site comportera deux parties : un **front-office** accessible au public pour consulter les articles, et un **back-office** sécurisé permettant au client de gérer les contenus via un formulaire d’administration.

Le prestataire est responsable de la conception et du développement du site, en veillant à respecter les bonnes pratiques du développement web et les besoins spécifiques du client.

### 2.2 Contenu fourni par le client

Aucun contenu n’est fourni par le client en amont. Ce dernier ajoutera, modifiera et supprimera lui-même les articles directement via le formulaire d’administration disponible dans le back-office du site.

### 2.3 Contenu fourni par le prestataire

Le prestataire fournit l'architecture du site, en mettant en place une structure claire et efficace pour le front-office et le back-office. Il développe une plateforme dynamique avec **Laravel**, permettant la gestion des articles et des vidéos.  
Un système d’**authentification** est également mis en place pour permettre au client d'accéder et d’administrer le contenu. L'interface d'administration (back-office) permet au client de gérer les articles, catégories et vidéos.  
En outre, le prestataire se charge de l’**hébergement** et de la **mise en ligne** du site, en assurant son installation sur un serveur et sa configuration pour un accès en ligne.  
Enfin, une **documentation** est fournie sous forme de guide d’utilisation du back-office pour le client.

---

## 3. Présentation de l’application

**Boulunpeu** est une application web entièrement gratuite, dédiée à la diffusion des dernières actualités du rap francophone et international.  
Elle permet à tous les passionnés, amateurs comme professionnels, de rester informés des nouveautés du milieu : sorties d’albums, tendances, interviews exclusives, événements marquants ou encore analyses culturelles.

Grâce à une **interface intuitive** et régulièrement mise à jour, les utilisateurs peuvent consulter des articles illustrés, accéder à des contenus enrichis, et suivre l’évolution de la scène rap à travers un média spécialisé, accessible depuis n’importe quel appareil connecté.

---

## 4. Technologies utilisées

Le projet repose exclusivement sur :

- **PHP 8.2** avec le framework **Laravel 11**
- **Blade** pour le templating
- **MySQL** comme base de données relationnelle
- **Eloquent ORM** pour la gestion des données
- **Tailwind CSS** pour le design
- **Voyager** (package Laravel) pour l’administration
- **Git** pour le suivi de version
- **VS Code** comme environnement de développement

Les vidéos seront intégrées via la base de données.  
L’environnement de production (serveur) reste à définir.

---

## 5. Description du livrable et fonctionnalités à mettre en œuvre

Le livrable final est une **application web dynamique** nommée **Boulunpeu**, composée de deux parties principales :

- **Front-office** (accessible au public)
- **Back-office** (sécurisé et réservé au client)

Cette plateforme permettra la **publication**, la **modification** et la **gestion** de contenus liés à l’actualité du rap.

### Fonctionnalités attendues

#### Front-office (visiteurs) :
- Affichage des articles récents
- Classement des articles par date ou par catégorie
- Consultation d’articles détaillés avec images et vidéos
- Interface responsive adaptée aux ordinateurs, tablettes et smartphones

#### Back-office (client) :
- Connexion sécurisée via un système d’authentification (**Voyager**)
- Tableau de bord intuitif pour la gestion des contenus
- Création, modification et suppression d’articles
- Gestion des catégories d’articles
- Intégration facile de contenus multimédias (images, vidéos)
- Accès restreint réservé uniquement au client

### Livrables fournis :
- Le site web complet (front et back-office)
- L’hébergement du site en ligne avec configuration serveur
- La base de données configurée et fonctionnelle
- Le code source complet avec suivi via Git
- Une documentation d’utilisation pour le back-office (guide PDF ou en ligne)

---

## 6. Déploiement

### 6.1 Hébergement et mise en ligne

Le déploiement de l'application web **Boul1peu** est entièrement pris en charge par le prestataire.  
Celui-ci se chargera de :

- La configuration du serveur
- L’installation de l’application
- La gestion des bases de données
- La mise en ligne du site

Le client **n’aura pas accès aux paramètres de déploiement ni à la configuration du serveur**, afin de garantir la **stabilité**, la **sécurité** et la **cohérence** du projet en production.  
Toute modification liée au déploiement devra être demandée au prestataire.

L’application **Boul1peu** sera déployée sur un **sous-domaine dédié**, accessible publiquement de manière permanente. Ce sous-domaine restera actif au-delà de la phase de développement, permettant un **accès libre et continu** à l’ensemble des contenus publiés.
