
# Guide de Démarrage pour les Utilisateurs 

## Introduction :
GIFT est un utilitaire interactif pour créer, gérer et analyser des tests et questions au format GIFT. 

## Installation :

* Ouvrez un terminal.
*Exécutez'npm install' pour installer Node.js .
*Tapez 'node -v' pour vérifier que Node.js est bien installé. Cela devrait afficher la version de Node.js.

## Utilisation :
1. Ouvrez votre terminal ou invite de commande.
2. Naviguez vers le dossier où GIFT est installé.
3. Lancez GIFT en exécutant la commande `node ./main.js`

1. **Choix du Module :**
   - Utilisez les instructions à l'écran pour choisir le module que vous souhaitez utiliser (par exemple, création de tests, gestion des vCards).

### Chercher une question 
       1. Entrer le nom de la question 
       2. Sectionner un question 

### Créer un test 

  #### Créer un test en choisissant un à un les questions 
        1. Sélectionner 'Choose a Question' 
        2. Entrer le nom de la question présente dan la banque de donnée
        3. Sélectionner la question souhaité 
        4. Répéter l'action jusqu'au nombre de questions satisfaisant 
       (5. il reste possible d'ajouter des questions aléatoires pour compléter le test)
        6. Sauvegarder le test 
        7. Entrer le nom du nouveau test 

 #### Créer un test avec des questions aléatoires 

        1. Sélectionner 'Choose a Question' 
        2. Un test avec 20 questions aléatoires est automatiquement créer
        3. Sauvegarder le test
        4. Entrer le nom du nouveau test  

### Simuler un test 

### Voir les profils d'examens 


  1. Sélectionner le test souhaité 
  2. Répondez au questions du test 
  2. le profil de l'examen textuelle sera donné détaillant les réponses correctes et le score de l'examen

### Comparer les examens 

(Non fonctionnelle) 
    1. Dans un premier temps choisissez le premier test dont vous souhaitez faire la comparaison 
    2. Choisissez par la suite le second test à comparer
    3. Une comparaison entre les deux examens devrait être faite


### Créer un Vcard 

    Après avoir sélectionné ce module 
    Entrer les données suivantes : 
          1. prénom
          2. nom
          3. nom de l'établissement
          4. le poste
          5. le numéro de téléphone
          6. le numéro de rue 
          7. le nom de la rue 
          8. le code postale 
          9. la ville

     Une fois toutes les informations entrées le fichier Vcard sera générer et son chemin d'accès sera communiqué

### Rechercher un Vcard 

     (Non fonctionnelle)Après avoir sélectionné ce module, entrée le nom et prénom de la personne recherché et obtenez le chemin d'accès vers le fichier 
      Vcard 

### Sortir du programme

    Après avoir sélectionné ce module, le programme s'arrête  




