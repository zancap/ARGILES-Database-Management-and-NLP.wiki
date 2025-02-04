# Gestion des fichiers PDF

## Fichiers impliqués

| Fichier | Rôle |
|---------|------|
| **upload_pdf.php** | Gère l’upload et l’enregistrement des fichiers PDF |
| **pdf_visualization.php** | Permet d’afficher les fichiers PDF envoyés |
| **UploadedPDFs (tableau SQL)** | Contient les métadonnées des fichiers PDF |

## Fonctionnement du script

### 1. Connexion à la base de données

Le script établit une connexion avec la base **argiles** avec les identifiants personnels de l'UGA.  
Si la connexion échoue, le script est interrompu.

### 2. Vérification du dossier d'upload

Le répertoire `/data/www/html/argiles/pdfs/` est défini comme emplacement des fichiers PDF.  
Si ce dossier n'existe pas, une erreur est affichée et l’upload est bloqué.

### 3. Vérification et gestion du fichier envoyé

- Vérifie que le formulaire contient bien un fichier.
- Récupère le **nom** et **l'extension** du fichier.

### 4. Validation du format du fichier

- Seuls les **fichiers PDF** sont acceptés.
- Les fichiers d’un autre format sont rejetés avec un message d'erreur.

### 5. Déplacement du fichier

Le fichier PDF est déplacé dans le dossier `/data/www/html/argiles/pdfs/`.  
S'il ne peut pas être déplacé, un message d'erreur est affiché.

### 6. Ajout des métadonnées en base de données

- La **classe** du fichier est extraite de son nom.
- Une entrée est ajoutée dans la table **UploadedPDFs** contenant :
  - Le nom du fichier
  - La classe associée
  - La date d'upload

### 7. Redirection vers la page de visualisation

Si tout s'est bien passé, l'utilisateur est redirigé vers la **page de visualisation des PDFs**.

## Structure de la table UploadedPDFs

| Colonne | Type | Description |
|---------|------|-------------|
| **id** | INT (AUTO_INCREMENT) | Identifiant unique |
| **fileName** | VARCHAR(255) | Nom du fichier PDF |
| **className** | VARCHAR(255) | Classe associée au fichier |
| **uploadDate** | TIMESTAMP | Date et heure d'ajout |

## Améliorations possibles

- Vérifier si un fichier du même nom existe déjà avant l’upload.
- Ajouter un aperçu des PDF directement sur la page de visualisation.
- Créer une interface pour supprimer les fichiers non désirés.

## Contact

**Responsable du projet** : Thomas Lebarbé

**Université Grenoble Alpes** -> https://www.univ-grenoble-alpes.fr/thomas-lebarbe-538931.kjsp