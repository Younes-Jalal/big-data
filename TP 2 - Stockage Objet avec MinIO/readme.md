# 🚀 Atelier Big Data : Stockage Objet avec MinIO (Projet de Synthèse)

Ce dépôt regroupe l'ensemble des ressources nécessaires au **projet de synthèse** consacré au stockage objet avec **MinIO**. Il présente la configuration de l'environnement ainsi que les différentes étapes permettant de créer une organisation des données à l'aide de préfixes (dossiers virtuels) via l'interface graphique de MinIO, puis de manipuler ces données à travers l'API S3 avec **Postman**.

---

## 📋 Sommaire

1. [Prérequis](#-prérequis)
2. [Organisation du projet](#-organisation-du-projet)
3. [Installation et lancement](#-installation-et-lancement)
4. [Partie 1 : Utilisation de l'interface MinIO](#-partie-1--utilisation-de-linterface-minio)
5. [Partie 2 : Manipulation des objets avec l'API S3 et Postman](#-partie-2--manipulation-des-objets-avec-lapi-s3-et-postman)
6. [Livrables](#-livrables)
7. [Nettoyage de l'environnement](#-nettoyage-de-lenvironnement)

---

## ⚙️ Prérequis

Avant de démarrer l'atelier, vérifiez que les outils suivants sont installés sur votre machine :

- [Docker](https://www.docker.com/) et Docker Compose
- [Postman](https://www.postman.com/downloads/)
- Un navigateur web récent (Chrome, Firefox, Edge, etc.)

---

## 📁 Organisation du projet

L'arborescence de votre répertoire de travail doit être similaire à la suivante :

```text
atelier-minio/
├── docker-compose.yml
├── README.md
└── data/
    ├── ventes.csv
    ├── clients.json
    ├── application.log
    ├── produit.txt
    └── document.txt       <-- Fichier supplémentaire destiné au préfixe 'documents/'
```