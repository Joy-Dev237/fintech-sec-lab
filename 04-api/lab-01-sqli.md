# Writeup - Lab 01 : SQL Injection in WHERE clause

## 1. Métadonnées
- **Plateforme :** PortSwigger Web Security Academy
- **Date :** 03 Décembre 2026
- **Pilier ciblé :** P5 (Sécurité des API et du backend)
- **Niveau de la question :** Fondamental (F)

## 2. Objectif du Lab
Le site web affiche un catalogue de produits par catégorie. La requête HTTP utilise un paramètre d'URL `category`. 
L'objectif est d'exploiter une faille SQL Injection (SQLi) dans ce paramètre pour récupérer des produits qui sont normalement masqués (non publiés).

## 3. L'attaque (Le "Casser")
**Méthodologie :** Interception de la requête avec Burp Suite, modification du paramètre, puis observation de la réponse.

- **Requête originale interceptée :**
  `GET /filter?category=Gifts HTTP/2`
- **Payload injecté :**
  `' OR 1=1--`
- **Requête modifiée envoyée :**
  `GET /filter?category=Gifts' OR 1=1-- HTTP/2`

**Observation :** Après avoir cliqué sur "Forward" dans Burp, le serveur a renvoyé une page listant TOUS les produits du site (y compris ceux qui n'étaient pas dans la catégorie "Gifts"). Le lab a affiché le message de succès.

## 4. Analyse et Compréhension (Le "Comprendre")
La base de données exécute probablement une requête de ce type en coulisses :
`SELECT * FROM products WHERE category = 'Gifts' AND released = 1`

En injectant notre payload, la requête devient :
`SELECT * FROM products WHERE category = 'Gifts' OR 1=1-- ' AND released = 1`

**Pourquoi ça marche ?**
1. Le `'` (guillemet simple) ferme prématurément la chaîne de caractères attendue par la base de données.
2. Le `OR 1=1` ajoute une condition qui est **toujours vraie** (1 est toujours égal à 1). Toutes les lignes de la table seront donc sélectionnées.
3. Le `--` (deux tirets suivis d'un espace) est un commentaire en SQL. Il "ignore" le reste de la requête d'origine (`' AND released = 1`), contournant ainsi la restriction d'affichage.

## 5. Impact dans une Fintech (CEMAC)
Dans une application de Mobile Money, si un paramètre comme `account_id` ou `transaction_type` est injectable de la même manière, un attaquant pourrait :
- Lister les soldes de tous les comptes clients.
- Contourner les restrictions d'affichage (masquer les transactions suspectes).
- Pire, si la faille est dans une requête de mise à jour, il pourrait modifier le solde de son propre compte (`UPDATE accounts SET balance = 999999 WHERE user_id = 1`).
<img width="3837" height="2157" alt="Screenshot 2026-12-02 112946" src="https://github.com/user-attachments/assets/47e63fd1-bfa2-4260-8952-15e63edf80a8" />
<img width="3837" height="1852" alt="Screenshot 2026-12-02 140024" src="https://github.com/user-attachments/assets/c785eeef-16e9-4be5-8de1-e23d43866228" />
<img width="3835" height="2015" alt="Screenshot 2026-12-02 140039" src="https://github.com/user-attachments/assets/01507acd-3ff3-4f8c-b288-bb22c0180cd3" />
<img width="3837" height="2020" alt="Screenshot 2026-12-02 140255" src="https://github.com/user-attachments/assets/f080e1b3-981b-4ccf-8ac5-440c296bec3a" />

## 6. Remédiation (Comment corriger)
Pour se protéger, les développeurs ne doivent **jamais** concaténer les entrées utilisateur directement dans une requête SQL.
La solution est d'utiliser des **requêtes paramétrées** (Prepared Statements) ou un ORM. 
*Exemple en pseudo-code sécurisé :*
`cursor.execute("SELECT * FROM products WHERE category = ? AND released = 1", (category_input,))`
Ici, la base de données traite `category_input` comme une simple chaîne de texte et non comme du code exécutable.
