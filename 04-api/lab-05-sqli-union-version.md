# Writeup - Lab 05 : SQL Injection UNION attack, querying database type and version

## 1. Objectif
Extraire le type et la version de la base de données, puis forcer l'affichage d'une chaîne de caractères spécifique.

## 2. L'attaque
- **Requête interceptée :** `GET /filter?category=Gifts`
- **Payload final envoyé :** `GET /filter?category=Gifts' UNION SELECT '8.0.42-0Ubuntu0.20.04.1', NULL# HTTP/2`
<img width="2885" height="1662" alt="Screenshot 2026-12-08 130709" src="https://github.com/user-attachments/assets/f34935b2-4727-4843-b001-b393e9b2c6bb" />
<img width="3085" height="1697" alt="Screenshot 2026-12-08 130928" src="https://github.com/user-attachments/assets/bd1c2ee4-f65a-48f5-b593-62b361dd1d09" />


## 3. Analyse et Compréhension
Ce lab comporte 2 colonnes. Au lieu d'utiliser la fonction native `@@version`, le lab nous a demandé d'injecter une chaîne de caractères spécifique. 
Cela simule l'extraction de données arbitraires. L'attaquant utilise l'UNION pour remplacer l'affichage normal par les données qu'il cible (par exemple `UNION SELECT username, password FROM users#`).
L'utilisation du `#` comme commentaire a été nécessaire ici (le `--` peut être capricieux selon la base de données).

## 4. Impact Fintech
Extraction complète de la base de données clients (identifiants, soldes, historiques). C'est le niveau de faille qui mène directement à une fuite de données massive.

## 5. Remédiation
Requêtes paramétrées. Principe du moindre privilège pour le compte de base de données de l'application (ne pas utiliser le compte 'root').
