# Writeup - Lab 03 : SQL Injection UNION attack, determining columns

## 1. Objectif
Déterminer le nombre exact de colonnes retournées par la requête d'origine en utilisant l'opérateur UNION.

## 2. L'attaque
- **Requête interceptée :** `GET /filter?category=Gifts`
- **Payload final envoyé :** `GET /filter?category=Gifts' UNION SELECT NULL, NULL, NULL-- HTTP/2`

## 3. Analyse et Compréhension
La requête d'origine sélectionne des colonnes pour afficher les produits. 
Pour utiliser `UNION`, le nombre de colonnes de notre requête injectée doit être identique à celui de la requête d'origine.
En testant `NULL, NULL, NULL`, nous avons découvert que la table retourne exactement 3 colonnes. 
*Note : Taper ce payload dans l'URL du navigateur échoue à cause de l'encodage des espaces et des apostrophes. L'utilisation de Burp Repeater permet d'envoyer la requête brute sans altération.*

## 4. Impact Fintech
Savoir combiner des requêtes permet à un attaquant d'extraire les données de n'importe quelle table du système (ex: table des utilisateurs, table des transactions).

## 5. Remédiation
Requêtes paramétrées. Validation stricte des paramètres d'entrée (ex: n'accepter que les catégories connues).
