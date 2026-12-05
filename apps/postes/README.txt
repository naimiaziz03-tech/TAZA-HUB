BD POSTES TAZA — VERSION MISE À JOUR

Contenu :
- index.html : application et données de la source Excel BD Postes TAZA V1.xlsx (290 lignes source)
- manifest.json : installation PWA
- sw.js : cache mis à jour pour forcer le chargement de cette version
- icon.svg : icône
- README.txt : ce fichier

Modifications :
- Actualisation des données Excel au prochain lancement après mise à jour.
- Conservation des identifiants des équipements reconnus avec une correspondance fiable afin de garder leurs photos liées.
- Les anciens enregistrements non appariés sont conservés pour éviter toute perte accidentelle.
- Le champ « Type équipement » reste dans les données internes mais n'est plus affiché dans le formulaire.
- Affichage des photos en plein écran avec balayage horizontal : droite vers gauche = photo suivante ; gauche vers droite = photo précédente.
- Les photos restent stockées dans la base locale de l'application.

INSTALLATION / MISE À JOUR SUR GITHUB PAGES
1. Décompressez le ZIP.
2. Téléversez les 5 fichiers à la racine du dépôt qui publie l'application, en remplaçant les anciens fichiers.
3. Attendez la publication GitHub Pages.
4. Sur le téléphone, fermez complètement l'application puis rouvrez-la. Si l'ancienne version reste affichée, ouvrez le site dans le navigateur, actualisez-le, puis relancez l'application.

IMPORTANT
Ne supprimez pas les données du site ni le stockage de l'application sur le téléphone : les photos existantes sont enregistrées localement. La mise à jour conserve les IDs reconnus, mais les correspondances ambiguës ne sont pas utilisées pour rattacher les photos au mauvais équipement.


Mise a jour des donnees: source Excel « BD Postes TAZA V1(1).xlsx » (actualisation du 05/12/2026). Les photos locales sont associees aux identifiants des equipements; ne pas effacer les donnees du site/appareil lors de la mise a jour.
