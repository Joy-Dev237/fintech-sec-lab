# Writeup - Lab 03 : SQL Injection UNION attack, determining columns

## 1. Objectif
Déterminer le nombre exact de colonnes retournées par la requête d'origine en utilisant l'opérateur UNION.

## 2. L'attaque
- **Requête interceptée :** `GET /filter?category=Gifts`
- **Payload final envoyé :** `GET /filter?category=Gifts' UNION SELECT NULL, NULL, NULL-- HTTP/2`
<img width="3152" height="1632" alt="Screenshot 2026-12-08 115107" src="https://github.com/user-attachments/assets/7cdc0498-b253-40ec-881c-006db3dca7bf" />
<img width="1660" height="495" alt="Screenshot 2026-12-08 115353" src="https://github.com/user-attachments/assets/6799563b-f9b4-40ac-a086-346f399ab810" />
<img width="3130" height="1660" alt="Screenshot 2026-12-08 115749" src="https://github.com/user-attachments/assets/c8cdbe02-0685-4b7b-9cb5-8b6c96624d61" />
<img width="2932" height="1585" alt="Screenshot 2026-12-08 121553" src="https://github.com/user-attachments/assets/79d7ecf4-670e-45c3-912b-46b3477d367a" />




## 3. Analyse et Compréhension
La requête d'origine sélectionne des colonnes pour afficher les produits. 
Pour utiliser `UNION`, le nombre de colonnes de notre requête injectée doit être identique à celui de la requête d'origine.
En testant `NULL, NULL, NULL`, nous avons découvert que la table retourne exactement 3 colonnes. 
*Note : Taper ce payload dans l'URL du navigateur échoue à cause de l'encodage des espaces et des apostrophes. L'utilisation de Burp Repeater permet d'envoyer la requête brute sans altération.*

## 4. Impact Fintech
Savoir combiner des requêtes permet à un attaquant d'extraire les données de n'importe quelle table du système (ex: table des utilisateurs, table des transactions).

## 5. Remédiation
Requêtes paramétrées. Validation stricte des paramètres d'entrée (ex: n'accepter que les catégories connues).
