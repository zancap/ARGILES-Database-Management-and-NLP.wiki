Cette section explique comment la page d’accueil est structurée et comment la modifier.

## Structure des fichiers
* /data/www/html/argiles/index.html → Fichier principal de la page d’accueil.
* /data/www/html/argiles/upload.html → Page d’upload pour les fichiers XML et PDF.
* /data/www/html/argiles/database_visualization.php → Page d’affichage des données extraites.
* /data/www/html/argiles/pdf_visualization.php → Page d’affichage des scans PDF. 

## Comment ça fonctionne ?

**1. Menu latéral flottant (.menu)**

* Il est fixé à gauche (position: fixed;) pour un accès rapide.
* Les liens sont stylisés en blanc et changent d’apparence au survol. 
          
**2. Mise en page principale**

* .content : Décalée vers la droite pour ne pas chevaucher le menu.
* .card : Utilisée pour afficher les fonctionnalités sous forme de cartes interactives. 
* .btn-primary : Boutons stylisés avec Bootstrap pour naviguer entre les pages. 
          
**3. Navigation et Liens**

* La section "À propos" contient des liens externes (target="_blank") pour ouvrir les sites de l’auteur et de l’éditeur.
* Les boutons des cartes redirigent vers les pages internes du site. 
          
**4. Pied de page**

* Mentionne les crédits du projet et la licence Creative Commons.
* Ajoute un lien de contact vers le directeur du projet. 

## Améliorations possibles

Ajouter un effet actif sur le menu latéral pour indiquer la page en cours.

* Rendre le menu rétractable sur les petits écrans pour améliorer l’expérience mobile. 
* Utiliser AJAX pour charger dynamiquement les sections sans recharger la page. 
* Ajouter une barre de recherche pour filtrer rapidement les données. 

## Notes finales

Cette page est conçue pour présenter le projet et organiser la navigation de manière intuitive. Elle doit être maintenue et améliorée en veillant à :

* La cohérence du design avec le reste du site.
* La clarté de la navigation pour les utilisateurs.
* La flexibilité du code pour faciliter les futures modifications. 

## Contact

Responsable du projet : **Thomas Lebarbé**

Université Grenoble Alpes -> https://www.univ-grenoble-alpes.fr/thomas-lebarbe-538931.kjsp
