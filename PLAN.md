# Projet — Audit SQL Injection sur DVWA (laboratoire local)

## 1. Objectif

Réaliser un mini-audit de la vulnérabilité SQL Injection sur l’application volontairement vulnérable DVWA. À la fin, tu auras :

- un environnement de test local ;
- des preuves de tes tests avec Burp Suite ;
- une analyse de l’impact ;
- les remédiations recommandées ;
- un rapport réutilisable dans ton portfolio.

> Règle absolue : teste uniquement DVWA sur `http://localhost`. Ne réutilise jamais ces techniques sur un site, une API ou un réseau sans autorisation écrite.

## 2. Ce que tu vas apprendre

- Comprendre une requête HTTP GET et ses paramètres.
- Intercepter et modifier une requête avec Burp Suite.
- Identifier une injection SQL simple.
- Constater l’impact dans un laboratoire.
- Expliquer pourquoi les requêtes préparées corrigent le problème.
- Rédiger un constat de vulnérabilité professionnel.

## 3. Outils nécessaires

- Docker Desktop (recommandé) **ou** XAMPP.
- DVWA (Damn Vulnerable Web Application).
- Burp Suite Community Edition.
- Un navigateur dédié aux tests, idéalement Firefox.
- Un éditeur de texte : VS Code suffit.

## 4. Organisation du projet

Crée ces éléments au fur et à mesure :

```text
projet-sqli-dvwa/
├── PLAN.md                 # ce guide
├── notes/
│   ├── journal-tests.md    # observations effectuées pendant le test
│   └── preuve-sqli-condition-toujours-vraie.png
└── rapport/
    └── rapport-sqli.md     # rapport final
```

## 5. Étape A — Installer le laboratoire

### Option recommandée : Docker

1. Installe Docker Desktop et vérifie qu’il est démarré.
2. Lance DVWA dans un conteneur local :

```powershell
docker run --rm -it -p 127.0.0.1:4280:80 vulnerables/web-dvwa
```

3. Ouvre `http://127.0.0.1:4280`.
4. Connecte-toi avec les identifiants fournis par DVWA (`admin` / `password`), puis utilise la page **Setup** pour créer/réinitialiser la base si nécessaire.

Le préfixe `127.0.0.1:` limite l’accès à ta machine locale.

### Critère de validation

- DVWA s’ouvre dans ton navigateur.
- Tu peux accéder à la page « SQL Injection ».

## 6. Étape B — Configurer Burp Suite

1. Lance Burp Suite Community Edition et choisis un projet temporaire.
2. Vérifie dans **Proxy > Proxy settings** qu’un écouteur est actif sur `127.0.0.1:8080`.
3. Dans **Proxy > Intercept**, clique sur **Open browser**. Le navigateur intégré est déjà configuré avec Burp.
4. Ouvre `http://localhost:4280` et vérifie que la requête apparaît dans **Proxy > HTTP history**.
5. Désactive « Intercept » après ce test : tu utiliseras surtout l’historique et Repeater.

### Critère de validation

- Une requête vers `localhost:4280` est visible dans l’historique Burp.

## 7. Étape C — Établir le comportement normal

1. Dans DVWA, règle **DVWA Security** sur `Low` (uniquement pour apprendre dans ce laboratoire).
2. Va dans **Vulnerabilities > SQL Injection**.
3. Saisis l’identifiant `1`, envoie le formulaire et observe la réponse.
4. Dans Burp, retrouve la requête correspondante.
5. Envoie-la dans **Repeater** (clic droit > Send to Repeater).
6. Note dans `notes/journal-tests.md` :
   - l’URL et le paramètre testé ;
   - le statut HTTP ;
   - le comportement attendu pour l’identifiant `1`.

Ne mets aucun mot de passe dans tes captures ou dans le dépôt GitHub.

## 8. Étape D — Tester l’injection SQL, uniquement sur DVWA local

1. Dans Repeater, modifie seulement le paramètre `id` de la requête locale.
2. Commence par une apostrophe seule (`'`) et compare la réponse à celle du test normal.
3. Dans Repeater > Raw, encode les caractères spéciaux dans l’URL :

   - `%27` correspond à une apostrophe `'` ;
   - `%20` correspond à un espace.

   Utilise ensuite le scénario pédagogique :

```text
1%27%20OR%20%271%27=%271
```

4. Envoie la requête et observe si la réponse affiche plusieurs utilisateurs au lieu d’un seul.
5. Sauvegarde une capture de la requête/réponse en masquant les données inutiles.

### Résultat attendu

La requête modifiée contourne le filtre d’identifiant et la réponse renvoie davantage de données que prévu. C’est une preuve de SQL Injection.

## 9. Étape E — Évaluer l’impact sans aller au-delà du laboratoire

Réponds dans `journal-tests.md` :

- Quelle donnée l’application devait-elle afficher initialement ?
- Quelle donnée supplémentaire la requête a-t-elle renvoyée ?
- Quel serait le risque dans une vraie application : confidentialité, intégrité, disponibilité ?
- Quelle sévérité proposerais-tu et pourquoi ?

Ne cherche pas à extraire des mots de passe ni à tester des systèmes externes.

## 10. Étape F — Comprendre la correction

Étudie ces mesures de remédiation :

1. Utiliser des requêtes préparées / paramétrées.
2. Valider strictement le type et le format de l’entrée `id`.
3. Appliquer le principe de moindre privilège au compte de base de données.
4. Ne pas afficher les erreurs SQL détaillées aux utilisateurs.
5. Ajouter des journaux et une surveillance des requêtes anormales.

Refais le test sur les niveaux `Medium` puis `High` de DVWA. Après chaque changement de niveau :

1. Vérifie dans le navigateur que DVWA affiche le niveau sélectionné.
2. Envoie une nouvelle requête normale `id=1` depuis le navigateur.
3. Dans **Proxy > HTTP history**, envoie cette nouvelle requête dans Repeater.
4. Ne réutilise pas l’ancien onglet Repeater : il peut conserver un ancien cookie de session et donc le niveau `Low`.
5. Compare le résultat du test normal et du test SQLi.

Explique ce qui change, mais ne présente pas un filtre contournable comme une correction suffisante.

## 11. Livrable final — rapport

Dans `rapport/rapport-sqli.md`, rédige :

1. Contexte et autorisation : DVWA local, environnement de formation.
2. Périmètre : `http://localhost:4280`, fonctionnalité SQL Injection.
3. Méthodologie : navigateur, Burp Suite, tests manuels.
4. Constat : paramètre vulnérable, preuve reproductible, impact.
5. Niveau de risque : justification claire.
6. Recommandations : requêtes paramétrées, validation, moindre privilège, gestion d’erreur.
7. Limites : aucun test sur une cible externe, aucun accès à de vraies données.

## 12. Critères de réussite

- [ ] DVWA est exécuté uniquement en local.
- [ ] Burp intercepte une requête de DVWA.
- [ ] Le comportement normal et le comportement vulnérable sont documentés.
- [ ] Une preuve anonymisée est conservée.
- [ ] Le rapport contient impact, sévérité et remédiation.
- [ ] Aucune donnée sensible, identifiant ou secret n’est ajouté au dépôt.
