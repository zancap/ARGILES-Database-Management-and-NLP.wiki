# Gestion des fichiers XML

## Fichiers concernés

| Fichier | Rôle |
|---------|------|
| `/data/www/html/argiles/upload_xml.php` | Gère l’upload et l’insertion des fichiers XML dans la base de données |
| `/data/www/html/argiles/database_visualization.php` | Permet d'afficher les données analysées |

## Base de données `argiles`

| Tableau | Contenu |
|-------|---------|
| **Sirius** | Contient les annotations du livre *Sirius* |
| **RomeoJuliette** | Contient les annotations du manga *Roméo et Juliette* |

## Comment fonctionne le script ?

**1. Connexion à la base de données**

Le script établit une connexion avec la base de données `argiles` avec les identifiants de l'UGA.  
Si la connexion échoue, l'exécution est stoppée.

**2. Création des tables `Sirius` et `RomeoJuliette` si elles n’existent pas**

- Vérifie que les tables existent.
- Sinon, elles sont **créées automatiquement** avec les colonnes suivantes :
  - `idEtude`, `sujet`, `idQuestion`, `texteQuestion`, `type`
  - `idGroupe`, `nomGroupe`, `idAudite`, `idIdee`, `ideePreview`

**3. Vérification et traitement du fichier XML**

- Vérifie si un fichier a bien été téléversé.
- Récupère son **nom** et **chemin temporaire**.

**4. Analyse du contenu XML et extraction des données**

- Charge le fichier XML.
- Extrait :
  - idEtude
  - sujet (roman Sirius ou manga Roméo et Juliette).
  - idQuestion, texteQuestion, type
  - idGroupe, nomGroupe
  - idAudite, idIdee, ideePreview (les 20 premiers caractères).

**5. Détermination de la table cible**

- Si `sujet = "roman Sirius"`, les données sont envoyées vers le tableau _Sirius_.
- Si `sujet = "manga Roméo et Juliette"`, les données sont envoyées vers le tableau _RomeoJuliette_.

**6. Insertion des données en base**

- Prépare une requête SQL dynamique pour insérer les données dans la **table cible**.
- `ideePreview` stocke **les 20 premiers caractères** de l’idée.

**7. Redirection vers la visualisation**

Si l'upload réussit, l'utilisateur est automatiquement redirigé vers la **page de visualisation des données**.

## Améliorations possibles

1. Ajouter une validation plus avancée du XML : Vérifier la conformité du fichier XML avant l’upload.

2. Améliorer l’affichage des erreurs : Actuellement, l’erreur s’affiche en texte brut. Ajouter une alerte visuelle Bootstrap à la place.

3. Créer une interface d’upload plus intuitive : Ajouter une barre de progression pour l’upload. Permettre l'upload de plusieurs fichiers XML en même temps.

4. Optimiser la base de données : Ajouter des index sur `idGroupe` et `idQuestion` pour accélérer les requêtes. Permettre une mise à jour simplifié des données si un fichier XML est modifié.

## Contact

Responsable du projet : Thomas Lebarbé  
Université Grenoble Alpes -> https://www.univ-grenoble-alpes.fr/thomas-lebarbe-538931.kjsp
