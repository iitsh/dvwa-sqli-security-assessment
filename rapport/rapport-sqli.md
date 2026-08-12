# Rapport d’audit — SQL Injection sur DVWA

## Résumé

Une vulnérabilité SQL Injection a été confirmée dans la fonctionnalité `SQL Injection` de Damn Vulnerable Web Application (DVWA). Une entrée contrôlée par l’utilisateur permet de modifier la logique de la requête SQL et d’obtenir plusieurs enregistrements au lieu d’un seul.

## Autorisation et périmètre

- Environnement : DVWA volontairement vulnérable, exécutée localement.
- Cible : `http://127.0.0.1:4280/vulnerabilities/sqli/`
- Fonctionnalité testée : recherche par identifiant utilisateur.
- Limites : aucun test réalisé contre une cible externe, aucune extraction de mots de passe ou de données réelles.

## Méthodologie

Les requêtes HTTP ont été analysées et modifiées manuellement avec Burp Suite Community Edition, module Repeater. Le paramètre `id` a été testé en commençant par une valeur valide, puis avec un caractère spécial et enfin avec une condition SQL toujours vraie, uniquement dans le laboratoire local.

## Résultats

| Test | Valeur de `id` | Observation |
|---|---|---|
| Requête normale | `1` | Un seul utilisateur est retourné. |
| Caractère spécial | `1'` | La réponse divulgue une erreur de syntaxe MariaDB. |
| Injection SQL | `1%27%20OR%20%271%27=%271` | Cinq utilisateurs sont retournés au lieu d’un seul. |

La valeur injectée est interprétée comme `1' OR '1'='1`. La condition `'1'='1'` est toujours vraie, ce qui modifie le comportement prévu de la requête.

Une capture de preuve est disponible dans : `../notes/preuve-sqli-condition-toujours-vraie.png`.

## Comparaison des niveaux DVWA

Les tests ont également été rejoués avec les niveaux `Medium` et `High`, après l’envoi de nouvelles requêtes depuis l’historique Burp afin d’utiliser la session correspondant au niveau de sécurité sélectionné.

Dans les deux cas, plusieurs utilisateurs ont encore été affichés avec le test réalisé. Dans ce laboratoire, cela illustre que les mécanismes de filtrage seuls ne remplacent pas une correction sécurisée côté serveur.

## Impact et sévérité

Le risque principal est la divulgation non autorisée de données stockées dans la base de données. Dans une application réelle, une vulnérabilité de ce type pourrait permettre la consultation de données non prévues par la fonctionnalité initiale.

Sévérité estimée : **élevée**, car la vulnérabilité affecte la confidentialité des données et ne nécessite qu’une requête HTTP manipulée dans le périmètre de démonstration.

## Recommandations

1. Utiliser des requêtes préparées / paramétrées pour séparer le code SQL des données saisies par l’utilisateur.
2. Valider côté serveur que `id` respecte strictement le format attendu.
3. Utiliser un compte de base de données avec le minimum de privilèges.
4. Ne jamais exposer les erreurs SQL détaillées dans les réponses utilisateurs.
5. Mettre en place des journaux et une détection des requêtes anormales.

## Conclusion

La SQL Injection a été démontrée dans un environnement local et autorisé. Le projet a permis de documenter une méthodologie de test manuelle, une preuve reproductible, l’impact sur la confidentialité et les mesures de remédiation appropriées.
