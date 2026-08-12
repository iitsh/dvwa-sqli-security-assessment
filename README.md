# DVWA SQL Injection — Security Assessment

Audit de sécurité applicative réalisé sur **Damn Vulnerable Web Application (DVWA)**, dans un environnement local et volontairement vulnérable.

Ce projet documente l’identification, la validation et l’analyse d’une vulnérabilité de type **SQL Injection**, à l’aide de Burp Suite Community Edition.

> **Cadre légal** — Les tests ont été réalisés exclusivement sur une instance DVWA locale contrôlée par l’auteur. Ce dépôt est destiné à l’apprentissage et à la démonstration d’une méthodologie de pentest web responsable.

## Objectifs

- Analyser une requête HTTP contenant une entrée utilisateur.
- Identifier une erreur SQL provoquée par un caractère spécial.
- Confirmer l’impact d’une SQL Injection dans un laboratoire local.
- Comparer le comportement de DVWA aux niveaux de sécurité Low, Medium et High.
- Produire un rapport de vulnérabilité clair avec des recommandations de remédiation.

## Environnement de test

| Élément | Détail |
|---|---|
| Application cible | DVWA (Damn Vulnerable Web Application) |
| Périmètre | `http://127.0.0.1:4280/vulnerabilities/sqli/` |
| Exécution | Docker, accessible uniquement depuis la machine locale |
| Proxy d’analyse | Burp Suite Community Edition |
| Paramètre testé | `id` |
| Base de données observée | MariaDB |

## Méthodologie

1. Déploiement local de DVWA avec Docker.
2. Configuration du navigateur intégré de Burp Suite.
3. Envoi d’une requête normale avec `id=1` pour établir le comportement attendu.
4. Envoi d’un caractère spécial afin d’observer une erreur de syntaxe MariaDB.
5. Modification contrôlée du paramètre `id` dans Burp Repeater.
6. Validation de l’impact : plusieurs enregistrements sont retournés au lieu d’un seul.
7. Comparaison du résultat avec les niveaux DVWA `Low`, `Medium` et `High`.
8. Rédaction des recommandations de correction.

## Résultats

| Test | Observation |
|---|---|
| Requête normale | Un seul utilisateur est retourné pour `id=1`. |
| Caractère spécial | La réponse expose une erreur de syntaxe MariaDB. |
| Test SQLi encadré | Plusieurs utilisateurs sont retournés au lieu d’un seul. |
| Niveaux Medium / High | Plusieurs utilisateurs restent visibles avec le test réalisé dans ce laboratoire. |

### Preuve de concept

La capture suivante montre que le test, réalisé exclusivement sur DVWA local, retourne plusieurs utilisateurs au lieu d’un seul :

![Preuve de SQL Injection dans DVWA](notes/preuve-sqli-condition-toujours-vraie.png)

## Impact

Une SQL Injection peut permettre de modifier la logique d’une requête et d’accéder à des données qui ne devraient pas être renvoyées par l’application.

Dans ce laboratoire, le test a entraîné l’affichage de plusieurs enregistrements utilisateurs. Dans une application réelle, ce type de vulnérabilité peut affecter la confidentialité des données.

**Sévérité estimée : élevée** — divulgation non autorisée de données par manipulation d’une requête HTTP.

## Recommandations

1. Utiliser des requêtes préparées / paramétrées.
2. Valider strictement les entrées côté serveur.
3. Appliquer le principe de moindre privilège au compte de base de données.
4. Éviter d’exposer des erreurs SQL détaillées dans les réponses HTTP.
5. Journaliser et surveiller les requêtes anormales.

## Structure du dépôt

```text
.
├── PLAN.md                         # Parcours détaillé du projet
├── README.md                       # Présentation du projet
├── notes/
│   ├── journal-tests.md            # Journal des tests effectués
│   └── preuve-sqli-condition-toujours-vraie.png
└── rapport/
    └── rapport-sqli.md             # Rapport d’audit final
```

## Livrables

- [Plan détaillé](PLAN.md)
- [Journal de tests](notes/journal-tests.md)
- [Rapport final](rapport/rapport-sqli.md)

## Compétences démontrées

- Pentest web en environnement contrôlé
- Analyse de requêtes HTTP avec Burp Suite
- Identification de SQL Injection
- Validation manuelle d’une vulnérabilité
- Analyse d’impact et recommandations de remédiation
- Rédaction de rapport de sécurité
