# Projet ARGILES 

## Présentation du projet  
Le projet **ARGILES** (*Analyse des Ressentis auprès de Jeunes Lecteurs Scolaires*) est une plateforme conçue pour collecter, stocker et analyser les avis des élèves de collège et lycée sur deux œuvres littéraires :  

- *Sirius* de **Stéphane Servant**  
- La version manga de *Roméo et Juliette* illustrée par **Megumi Isakawa**, publiée par **Nobi Nobi**  

Les élèves rédigent leurs avis à travers un questionnaire structuré. Les réponses sont ensuite stockées sous forme de fichiers **XML** et accompagnées de **scans des copies manuscrites** en **PDF**. Ces données sont ensuite **analysées et visualisées** à travers différents outils d'exploration sur la plateforme.  

## Objectifs du projet  
- Permettre l'**ajout et la gestion** des commentaires des élèves sous format **XML** et **PDF**.  
- Offrir des outils d'**exploration et d'analyse** des commentaires via des **lectures rapprochées et distantes**.  
- Assurer une **visualisation interactive** des données (textes XML et scans PDF).  
- Faciliter l'accès et la **consultation des données par ouvrage et par groupe scolaire**.  

## Fonctionnalités principales  

### Ajout et gestion des données  

- **Téléversement des fichiers XML** contenant les réponses des élèves.  
- Stockage structuré des données dans une **base MySQL** (séparée pour chaque œuvre). 

### Visualisation des données  

- **Exploration des textes** via une table dynamique avec des filtres.  
- **Affichage des scans des copies originales** dans un visualiseur PDF.  
- **Affichage des métadonnées** liées aux réponses des élèves (ID, groupe, aperçu de l'idée, etc.).
- **Exploration détaillée et analyses statistiques** pour en savoir plus sur les données collectées.

### Consultation et Analyse  

- **Lecture rapprochée** : analyse détaillée des réponses des élèves.  
- **Lecture distante** : analyse statistique et représentation des tendances.  

## Structure du projet  

- `index.html` → Page principale du projet.  
- `upload.html` → Page d'upload des fichiers XML.  
- `upload_xml.php` → Script PHP pour traiter les fichiers XML et stocker les infos dans la BDD.  
- `login.php` → Script PHP pour accéder à la page de téléchargement de façon protégé.  
- `database_visualization.php` → Page pour explorer les données XML enregistrées.
- `get_aduite_results.php` → Page pour visualiser les détails pour chaque étudiant, divisé par type de question.  
- `stats_results.php` → Page pour visualiser les statistiques globales. 
- `pdfs/` → Dossier contenant les fichiers PDF des copies manuscrites. 
- `imgs/` → Dossier contenant des images pour le site.  
- `xmls/` → Dossier contenant les fichiers XML téléversés.
- `utils/` → Dossier contenant les fichiers Python pour les analyses NLP.  
- `infobdd/` → Dossier contenant des fichiers de gestion pour l'administrateur de la base de données.
- `style/` → Dossier contenant des fichiers pour la mise en page.   

## Licence  

Ce projet est sous licence **Creative Commons BY-NC-SA 4.0**.  
Détails de la licence : https://creativecommons.org/licenses/by-nc-sa/4.0/

## Contact  

**Responsable du projet** : Thomas Lebarbé
 
Université Grenoble Alpes → https://www.univ-grenoble-alpes.fr/thomas-lebarbe-538931.kjsp
