# Journal de tests — SQL Injection sur DVWA

## Contexte et périmètre

- Cible autorisée : DVWA, environnement local de formation.
- URL : `http://127.0.0.1:4280/vulnerabilities/sqli/`
- Niveau de sécurité DVWA : `Low`.
- Outil utilisé : Burp Suite Community Edition, module Repeater.
- Paramètre testé : `id`.

## Test 1 — Requête normale

- Valeur envoyée : `id=1`.
- Statut HTTP : `200 OK`.
- Résultat attendu : l’application retourne les informations d’un seul utilisateur associé à l’identifiant `1`.
- Résultat observé : un seul enregistrement utilisateur est retourné.

## Test 2 — Caractère spécial

- Valeur envoyée : `id=1'`.
- Statut HTTP : `200 OK`.
- Résultat observé : la réponse divulgue une erreur de syntaxe MariaDB.
- Conclusion : l’entrée utilisateur est intégrée à une requête SQL sans traitement sécurisé.

## Test 3 — SQL Injection confirmée

- Valeur envoyée : `id=1%27%20OR%20%271%27=%271`.
- Interprétation : `1' OR '1'='1`.
- Statut HTTP : `200 OK`.
- Résultat attendu : retourner un seul utilisateur pour l’identifiant `1`.
- Résultat observé : cinq enregistrements utilisateurs sont retournés au lieu d’un seul : admin, Gordon Brown, Hack Me, Pablo Picasso et Bob Smith.
- Preuve : `preuve-sqli-condition-toujours-vraie.png`.
- Conclusion : vulnérabilité SQL Injection confirmée dans DVWA au niveau de sécurité `Low`.

## Test 4 — Comparaison des niveaux de sécurité DVWA

### Niveau Medium

- Procédure : niveau réglé dans DVWA, nouvelle requête envoyée depuis HTTP history vers Repeater.
- Test normal : `id=1`.
- Test SQLi : `id=1%27%20OR%20%271%27=%271`.
- Résultat observé : plusieurs utilisateurs sont encore affichés.
- Conclusion : le mécanisme utilisé par DVWA au niveau `Medium` ne constitue pas une correction robuste face au test réalisé.

### Niveau High

- Procédure : niveau réglé dans DVWA, nouvelle requête envoyée depuis HTTP history vers Repeater.
- Test normal : `id=1`.
- Test SQLi : `id=1%27%20OR%20%271%27=%271`.
- Résultat observé : plusieurs utilisateurs sont encore affichés.
- Conclusion : le mécanisme utilisé par DVWA au niveau `High` ne constitue pas une correction robuste face au test réalisé.

## Impact, sévérité et recommandations

- Impact potentiel : divulgation non autorisée de données de la base de données.
- Sévérité estimée : élevée, car un utilisateur non autorisé peut obtenir plusieurs enregistrements au lieu d’un seul.
- Recommandations : requêtes préparées/paramétrées, validation stricte des entrées, compte de base de données à privilèges minimaux et messages d’erreur non détaillés.
