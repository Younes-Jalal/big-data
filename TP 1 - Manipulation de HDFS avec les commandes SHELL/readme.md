# Rapport de l'Exercice de Synthèse 21 : Gestion de HDFS

**Module :** Big Data – Atelier Hadoop HDFS

**Objectif :** Mettre en pratique les principales commandes HDFS, notamment la création d'une arborescence, la manipulation de fichiers, l'analyse des blocs de données ainsi que la gestion du facteur de réplication.

---

## 1. Réalisation des différentes étapes

> **Prérequis :** Toutes les commandes présentées ci-dessous ont été exécutées depuis le conteneur **NameNode** à l'aide de la commande `docker compose exec namenode bash`.

### Étapes 1 et 2 : Mise en place de l'arborescence HDFS

Création du répertoire principal **/exercice** ainsi que des sous-répertoires **raw**, **archive** et **export**.

```bash
hdfs dfs -mkdir -p /exercice/raw /exercice/archive /exercice/export
```