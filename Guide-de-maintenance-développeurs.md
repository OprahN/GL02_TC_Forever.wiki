# Guide de Maintenance pour Développeurs

## Introduction

Ce guide a été conçu pour fournir aux développeurs et aux mainteneurs une compréhension approfondie et des directives pratiques pour la maintenance de notre projet de développement. Ce document sert de référence centralisée pour la gestion efficace du code, la résolution des problèmes, et l'amélioration continue du projet.

### Objectif du Guide

L'objectif principal de ce guide est de garantir que tous les membres de l'équipe de développement disposent des connaissances et des outils nécessaires pour :

- Comprendre en détail l'architecture et les composants du projet.
- Suivre les meilleures pratiques et les conventions de codage établies.
- Effectuer la maintenance et les mises à jour du code de manière efficace et cohérente.
- Diagnostiquer et résoudre les problèmes de manière systématique.
- Contribuer à l'amélioration et à l'évolution du projet.

### Public Cible

Ce guide est destiné à :

- Nouveaux développeurs rejoignant le projet.
- Développeurs et ingénieurs logiciels actuels travaillant sur le projet.
- Équipes de maintenance responsables de la gestion et de la mise à jour du code.
- Tout autre personnel technique impliqué dans le cycle de vie du développement logiciel.

### Structure du Guide

Le guide est structuré en plusieurs sections, chacune abordant un aspect spécifique de la maintenance du projet :

1. Architecture du Projet
2. Environnement de Développement
3. Normes de Codage
4. Gestion du Code Source
5. Testing et Qualité du Code
6. Documentation



## Architecture du Projet

L'architecture de notre projet est conçue pour offrir une expérience utilisateur interactive et efficace, tout en facilitant la maintenance et l'évolution du code par les développeurs. Le projet est principalement construit en JavaScript, utilisant Node.js pour le backend et diverses bibliothèques et modules pour les fonctionnalités spécifiques.

### Composants Principaux

1. **Interface en Ligne de Commande (CLI) :**
   - Le cœur de l'interaction utilisateur se fait via une interface en ligne de commande, gérée par le module `inquirer`.
   - Les fichiers principaux, tels que `main.js` et `menus.js`, orchestrent le flux de l'application et les interactions utilisateur.

2. **Gestion des Données et Format GIFT :**
   - Les fichiers dans `src/GIFT/` tels que `parser.js`, `gift.js` et `db_builder.js` gèrent le formatage, la parsing et la construction de la base de données des questions de quiz au format GIFT.

3. **Fonctionnalités de l'Examen :**
   - Le fichier `src/exam.js` fournit des classes et des fonctions pour créer et manipuler des objets d'examen, y compris des fonctionnalités telles que la comparaison d'examens et l'affichage de profils d'examens.

4. **Fonctionnalités vCard :**
   - Les fichiers dans `src/Vcard/` gèrent la création et la recherche de vCards pour les contacts, utilisant des fonctions pour générer et stocker des informations de contact.

5. **Tests Unitaires :**
   - Des tests unitaires, situés dans le dossier `spec/`, assurent la fiabilité des fonctionnalités clés, comme la création de menus, la comparaison d'examens, et la gestion des vCards.

### Structure des Dossiers

- `src/` : Contient le code source principal de l'application.
- `src/GIFT/` : Dossiers spécifiques pour le traitement des questions au format GIFT.
- `src/Vcard/` : Contient les fonctions pour la gestion des vCards.
- `spec/` : Contient les tests unitaires pour différentes fonctions du projet.
- `src/Storage/` : Utilisé pour stocker les bases de données JSON et les fichiers vCard.

### Technologies et Modules Utilisés

- **Node.js** : Environnement d'exécution pour JavaScript côté serveur.
- **Inquirer.js** : Bibliothèque pour créer des interfaces utilisateur en ligne de commande.
- **FileSystem (fs)** : Module Node.js pour les opérations de fichiers.
- **Vega-Lite/Vega** : Pour la visualisation de données dans `exam.js`.
- **Jasmine** : Framework de test pour les tests unitaires.




## Environnement de Développement

Pour travailler efficacement sur ce projet, il est essentiel que chaque développeur configure son environnement de développement de manière appropriée. Cette section décrit les étapes nécessaires pour préparer et maintenir un environnement de développement adéquat pour notre projet.

### Prérequis

Avant de commencer, assurez-vous d'avoir installé les éléments suivants sur votre machine de développement :

1. **Node.js** : Une version récente de Node.js doit être installée, car notre projet est basé sur cet environnement d'exécution JavaScript.
2. **NPM** (Node Package Manager) : Utilisé pour gérer les dépendances du projet.

### Installation et Configuration

1. **Cloner le Répertoire du Projet** :
   - Utilisez Git pour cloner le répertoire du projet sur votre machine locale.
   - `git clone https://github.com/OprahN/GL02_TC_Forever.git`

2. **Installer les Dépendances** :
   - Naviguez dans le répertoire du projet cloné.
   - Exécutez `npm install` pour installer toutes les dépendances requises, comme défini dans le fichier `package.json`.

### Structure du Projet

- **Dossier `src/`** : Contient le code source principal, y compris les scripts pour l'interface CLI, la gestion des données GIFT, et les fonctionnalités vCard.
- **Dossier `spec/`** : Contient les tests unitaires, écrits en utilisant Jasmine.
- **Fichiers de Configuration** : `package.json` pour les dépendances et les scripts, `.gitignore` pour les fichiers à exclure de Git.

### Exécution et Développement

- Pour lancer l'application, utilisez la commande `node main.js` dans le terminal.
- Pour exécuter les tests unitaires, utilisez `npm test`.

### Bonnes Pratiques

- **Gestion des Versions** : Utilisez Git pour le versionnement. Assurez-vous de travailler sur des branches distinctes pour les nouvelles fonctionnalités ou corrections.
- **Tests Continus** : Exécutez régulièrement les tests unitaires pour vous assurer que vos modifications n'introduisent pas de régressions.
- **Documentation** : Mettez à jour la documentation du projet, notamment les commentaires dans le code et les fichiers README, pour refléter les changements ou ajouts.

### Dépannage

En cas de problèmes avec les dépendances, essayez de supprimer le dossier `node_modules` et le fichier `package-lock.json`, puis exécutez à nouveau `npm install`.



## Normes de Codage

Maintenir un code propre, lisible et cohérent est essentiel pour la santé à long terme de notre projet. Cette section décrit les normes de codage et les meilleures pratiques à suivre pour garantir une qualité et une maintenabilité élevées du code.

### Style de Codage

1. **Indentation et Espacement** :
   - Utilisez une indentation de 2 espaces pour le JavaScript.
   - Évitez les lignes de plus de 80 caractères pour améliorer la lisibilité.
   - Utilisez des espaces autour des opérateurs et après les virgules.

2. **Nommage des Variables et Fonctions** :
   - Utilisez des noms descriptifs et explicites pour les variables et les fonctions.
   - Préférez les conventions camelCase pour les noms de variables et de fonctions en JavaScript.
   - Les noms de classes doivent commencer par une lettre majuscule (PascalCase).

3. **Commentaires et Documentation** :
   - Commentez votre code de manière exhaustive, en expliquant le 'pourquoi' derrière la logique complexe ou non évidente.
   - Utilisez des commentaires de type JSDoc pour documenter les fonctions et les classes.

### Conventions Spécifiques au Projet

1. **Gestion des Données GIFT** :
   - Suivez une approche modulaire pour le traitement des données GIFT, en séparant clairement la logique de parsing, de validation et de stockage.

2. **Fonctions Asynchrones et Promesses** :
   - Utilisez `async/await` pour gérer les opérations asynchrones, comme illustré dans les interactions avec les fichiers et les interfaces utilisateur en ligne de commande.

3. **Tests Unitaires** :
   - Écrivez des tests unitaires clairs et exhaustifs pour toutes les nouvelles fonctionnalités et fonctions, en utilisant le framework Jasmine.
   - Assurez-vous que les tests couvrent à la fois les cas d'usage normaux et les cas d'erreur.

### Revue de Code et Collaboration

- Utilisez des Pull Requests pour toute modification du code et assurez-vous qu'elles sont examinées par au moins un autre développeur avant la fusion.
- Discutez et révisez le code en équipe pour garantir la conformité avec les normes établies et encourager les meilleures pratiques.

### Outils et Automatisation

- Intégrez des outils de linting comme ESLint pour automatiser la vérification du style de codage.
- Configurez votre environnement de développement pour respecter automatiquement ces normes.


## Gestion du Code Source

La gestion efficace du code source est cruciale pour le succès et la maintenabilité de notre projet. Cette section fournit des lignes directrices sur les pratiques de gestion du code source, en se basant sur les pratiques observées dans les fichiers de code fournis.

### Utilisation de Git et GitHub

1. **Versionnement avec Git** :
   - Nous utilisons Git comme système de contrôle de version pour suivre et gérer les changements dans le code source.
   - Chaque fonctionnalité significative, correction de bug, ou amélioration doit être développée dans une branche séparée.

2. **Workflow de Branches** :
   - Utilisez des noms de branches descriptifs, basés sur la fonctionnalité ou le bug à traiter (par exemple, `feature/add-vcard-support`, `bugfix/question-parser-error`).
   - Après la finalisation du développement, créez une Pull Request (PR) vers la branche principale main pour la révision.

3. **Révisions de Code (Pull Requests)** :
   - Les PR doivent être revues par au moins un autre développeur avant d'être fusionnées.
   - Assurez-vous que les tests unitaires passent et que les normes de codage sont respectées avant de fusionner les PR.

### Gestion des Dépendances

- **Dépendances du Projet** :
  - Utilisez `npm` pour gérer les dépendances du projet.
  - Vérifiez régulièrement les mises à jour des dépendances et testez-les soigneusement avant de les intégrer.




## Testing et Qualité du Code

Le testing et la garantie de la qualité du code sont essentiels pour assurer la fiabilité et la robustesse de notre application. Cette section décrit nos approches et pratiques pour le testing et la maintenance de la qualité du code.

### Tests Unitaires

1. **Utilisation de Jasmine** :
   - Nous utilisons Jasmine comme framework de test pour écrire et exécuter des tests unitaires.
   - Les tests unitaires sont placés dans le dossier `spec/` et sont structurés pour couvrir chaque fonctionnalité importante du projet.
   - Exemple de fichiers de test : `vcard.spec.js`, `createMenu.spec.js`, et `compareExams.spec.js`.

2. **Couverture des Tests** :
   - Visez une couverture de test complète pour les fonctions critiques, en particulier celles qui gèrent la logique métier, la manipulation des données et les interactions utilisateur.
   - Testez à la fois les cas normaux et les cas d'erreur pour garantir une robustesse maximale.

3. **Rédaction de Tests Clairs** :
   - Chaque test doit clairement indiquer son objectif et les conditions qu'il vérifie.
   - Utilisez des descriptions significatives pour les cas de test pour faciliter leur compréhension.


### Qualité du Code

1. **Linting et Conventions de Style** :
   - Utilisez des outils de linting tels que ESLint pour maintenir un code propre et conforme aux standards.
   - Configurez le linter selon les normes de codage établies dans la section précédente.

2. **Revue de Code** :
   - Pratiquez des revues de code rigoureuses pour détecter les erreurs, les problèmes de performance, ou les écarts par rapport aux normes de codage.
   - Utilisez les Pull Requests comme moyen de réaliser ces revues de manière systématique.

### Détection et Gestion des Bugs

- **Suivi des Bugs** :
  - Utilisez des outils de suivi des bugs, comme Jira ou GitHub Issues, pour enregistrer, assigner et suivre la résolution des bugs.
- **Tests Réguliers** :
  - Encouragez les développeurs à tester régulièrement leur code, pas seulement via des tests unitaires, mais aussi par des tests manuels pour détecter les problèmes imprévus.

En suivant ces pratiques, nous nous assurons que notre code est non seulement fonctionnel mais aussi fiable et robuste, minimisant les risques de bugs et améliorant l'expérience utilisateur globale de notre application.


## Documentation

Une documentation complète et à jour est cruciale pour la compréhension, l'utilisation et la maintenance de notre projet. Cette section souligne les pratiques de documentation adoptées dans notre projet.

### Documentation du Code

1. **Commentaires dans le Code** :
   - Toutes les fonctions et classes importantes, comme celles dans `exam.js` et `menus.js`, doivent être accompagnées de commentaires explicatifs.
   - Utilisez des commentaires pour décrire la logique, les paramètres, les valeurs de retour et tout autre détail pertinent.

2. **Style de Documentation** :
   - Adoptez un style de commentaire cohérent à travers tout le projet.
   - Utilisez JSDoc pour documenter les fonctions et les classes.
3. **Exemples de Code** :
   - Incluez des exemples de code dans les commentaires, en particulier pour des fonctions complexes ou pour illustrer l'utilisation d'une fonction.

### Documentation des Tests

- **Documentation des Cas de Test** :
  - Chaque test unitaire, comme ceux trouvés dans `vcard.spec.js` ou `createMenu.spec.js`, doit inclure des commentaires expliquant ce qui est testé et pourquoi.
  - Documentez les scénarios de test et les conditions attendues pour chaque cas.

### README et Guides Utilisateurs

- **Fichier README** :
  - Maintenez un fichier README à jour à la racine du projet, offrant une vue d'ensemble du projet, des instructions d'installation, d'utilisation et de contribution.
- **Guides Utilisateurs et Développeurs** :
  - Créez des guides détaillés pour les utilisateurs et les développeurs, expliquant comment utiliser l'application, ses fonctionnalités et comment contribuer au projet.

### Gestion de la Documentation

- **Versionnement** :
  - Gardez la documentation versionnée en parallèle avec le code source.
- **Accessibilité** :
  - Assurez-vous que la documentation est facilement accessible pour tous les membres de l'équipe et les parties prenantes.
- **Mises à Jour Régulières** :
  - Mettez à jour la documentation régulièrement, en particulier après des modifications majeures dans le code ou l'ajout de nouvelles fonctionnalités.




