## Structure des fichiers

* `/data/www/html/argiles/` → Répertoire racine du projet. 
* `/data/www/html/argiles/pdfs/` → Stocke les fichiers PDF téléversés. 
* `/data/www/html/argiles/xml/` → (si nécessaire) Stocke les fichiers XML téléversés. 
* `/data/www/html/argiles/upload.php` → Gère les téléversements de fichiers. 
* `/data/www/html/argiles/upload_pdf.php` → Gère les téléversements de PDF. 
* `/data/www/html/argiles/upload_xml.php` → Gère les téléversements de XML. 

## Fonctionnement

**1. Structure du formulaire HTML**
* Deux `form` séparés pour les téléversements XML et PDF. 
* Chaque formulaire envoie le fichier à un script PHP spécifique (`upload_xml.php` ou `upload_pdf.php`). 
* Chaque `input type="file"` garantit que l’utilisateur sélectionne le bon type de fichier. 
          
**2. Stylisation avec Bootstrap**
* Utilisation de _Bootstrap_ pour la mise en page et le design. 
* `btn-upload` et `btn-back` personnalisent les boutons. 
* `alert` gère l’affichage des messages d’erreur. 
          
**3. Traitement PHP**
* `upload_xml.php` analyse les fichiers XML et stocke les données structurées dans la base de données. 
* `upload_pdf.php` stocke les fichiers PDF dans `/data/www/html/argiles/pdfs/` et enregistre les métadonnées dans la table `UploadedPDFs`. 
* Utilisation de `move_uploaded_file()` pour stocker les fichiers au bon endroit. 
* Les _requêtes SQL_ garantissent que les métadonnées sont bien enregistrées. 
          
**4. Gestion des erreurs**
* Affichage des erreurs uniquement en cas de problème. 
* Code utilisé : 

if (isset($_GET['status']) && $_GET['status'] === 'error')

div class="alert alert-danger text-center"

htmlspecialchars($_GET['message'] ?? 'Une erreur est survenue lors du téléversement.')

* Redirection des fichiers téléversés vers les pages de visualisation. 

## Intégration avec la base de données

* Les données XML sont structurées et stockées dans des tables distinctes. 
* Les PDF sont stockés sous forme de fichiers, avec des métadonnées dans `UploadedPDFs` : 

CREATE TABLE UploadedPDFs(

  id INT AUTO_INCREMENT PRIMARY KEY,

  fileName VARCHAR(255) NOT NULL,

  className VARCHAR(255) NOT NULL,

  uploadDate TIMESTAMP DEFAULT CURRENT_TIMESTAMP);

* Les pages de visualisation effectuent des requêtes sur cette table pour lister les fichiers téléversés. 

## Améliorations possibles

1. Mettre en place un téléversement asynchrone : Utiliser _AJAX_ pour envoyer les fichiers sans recharger la page. 

2. Ajouter une barre de progression : Afficher l’avancement du téléversement avec _JavaScript_. 

3. Valider les noms de fichiers automatiquement : Ajouter une validation côté _JavaScript_ avant l’envoi. 

4. Limiter la taille des fichiers : Modifier `php.ini` ou ajouter une _validation en PHP_. 

Les développeurs doivent veiller à l’intégrité des données, au respect de la structure des répertoires, et à l’amélioration de la gestion des erreurs si nécessaire.

## Contact

**Responsable du projet** : Thomas Lebarbé

**Université Grenoble Alpes** -> https://www.univ-grenoble-alpes.fr/thomas-lebarbe-538931.kjsp