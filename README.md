# TP Hibernate JPA avec base H2

## Description

Ce projet est une application Java simple réalisée dans le cadre d’un TP pour démontrer l’utilisation de **JPA avec Hibernate** et une base de données **H2 en mémoire**.

L’application permet de :

- Créer automatiquement une table avec Hibernate
- Insérer des produits dans la base
- Lire la liste des produits
- Rechercher un produit par son ID

---

## Technologies utilisées

- Java 8
- Maven
- Hibernate ORM
- JPA
- H2 Database
- Eclipse IDE

---

## Structure du projet

Cette capture montre l’organisation du projet dans Eclipse.

![Structure du projet](screenshots/project-structure.jpeg)

---

## Exécution du projet

L’application est exécutée à partir de la classe principale :


Dans Eclipse :

Run As → Java Application

---

## Résultats d’exécution

### Création de la table

Hibernate crée automatiquement la table Produit.
R
![Create table](screenshots/create-table.jpeg)

---

### Insertion des produits

Trois produits sont insérés dans la base.

![Insert](screenshots/insert.jpeg)

---

### Lecture des produits

Hibernate récupère la liste des produits et affiche le résultat.

![Select](screenshots/select.jpeg)
---

## Démo simple du fonctionnement

Lors de l’exécution :

1. Hibernate crée la table Produit
2. Trois produits sont ajoutés
3. La liste des produits est affichée
4. Le produit avec ID = 2 est récupéré

Exemple de sortie :


---



---


