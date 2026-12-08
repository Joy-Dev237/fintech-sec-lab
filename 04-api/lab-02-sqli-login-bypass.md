# Writeup - Lab 02 : SQL Injection allowing login bypass

## 1. Objectif
Contourner l'authentification de l'application pour se connecter en tant qu'administrateur sans connaître le mot de passe.

## 2. L'attaque
- **Requête interceptée :** `POST /login` (paramètres `username` et `password`)
- **Payload injecté :** `administrator'--`
- **Requête modifiée envoyée :** `username=administrator'--&password=peu_importe`
<img width="3152" height="1610" alt="Screenshot 2026-12-03 142551" src="https://github.com/user-attachments/assets/86c66752-6f68-4e6f-98b8-2123ce353d23" />

## 3. Analyse et Compréhension
La requête d'origine vérifie les identifiants : `SELECT * FROM users WHERE username = '...' AND password = '...'`.
En injectant l'apostrophe, on ferme la chaîne du nom d'utilisateur. Le `--` commente le reste de la requête (la vérification du mot de passe).
La requête devient : `SELECT * FROM users WHERE username = 'administrator'--' AND password = '...'`. 
Le serveur ignore le mot de passe et connecte l'administrateur.

## 4. Impact Fintech
Un attaquant peut prendre le contrôle total du back-office d'un opérateur de mobile money, valider des transactions, ou modifier les soldes sans aucun identifiant.

## 5. Remédiation
- Requêtes paramétrées (Prepared Statements).
- Ne jamais concaténer l'entrée utilisateur dans une requête d'authentification.
