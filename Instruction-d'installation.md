# Annotation EURAD 

Ce script permet d'automatiser l'annotation de bases médicales avec [3dSlicer](https://www.slicer.org/) en ajoutant un outil pour lire et exporter les images, segmentations et informations d'un.e patient.e.

## Installation du script

Pour l'utiliser il faut le charger dans Slicer pour qu'il l'utilise automatiquement

Dans les options : 

Edit > Application Settings > General > Application startup screen

![](images/images_install/slicer-edit-circle.png)
![](images/images_install/slicer-settings-circle.png)

Le contenu du fichier à cette destination doit être remplacé par celui du fichier slicerrc fourni.
Pour faire cela il faut d'abord copier le contenu du fichier slicerrc.py (clic droit > ouvrir avec notepad > CTRL+A> CRTL+C).
Ensuite deux options :
- cliquer sur l'icone de dossier à coté du chemin du dossier (petit cerlce rouge dans l'image), cela ouvrira le fichier puis ensuite faire CTRL+A> CTRL+V pour coller le contenu dans le fichier.
- si ça ne marche pas (cliquer sur l'icône de dossier n'ouvre pas de fichier) alors il faut aller chercher le fichier à l'endroit indiqué, l'ouvrir (clic droit > ouvrir avec notepad) puis faire CTRL+A> CTRL+V pour coller le contenu dans le fichier. ![](images/images_install/hidden-item-circle.png)

Voila l'outil est installé, maintenant à chaque démarrage de slicer le script sera lancé, pour ne plus avoir l'outil chargé il suffit de supprimer le contenu du fichier .slicerrc.py.

## Utilisation de l'outil

A chaque démarage de slicer, une fenetre supplémentaire sera chargée :

![](images/images_install/Capture_fenetre_vide_circle.PNG)

Voici la description des différentes parties :

1. Passe au patient suivant dans la liste. Attention, supprimera toute les mofidication du patient en cours.
1. Exporte les volumes du patient en nrrd (n'exporte pas les segmentation).
1. Le dossier de travail a charger. Cliquer sur le bouton charger écrasera toutes les modification sur le patient en cours.
1. Le dossier dans lequel les segmentation seront exportées.
1. Le nom de la personne qiu fait les segmentations
1. Donne différentes informations sur le patient, la taille et le coté des lésions présentes, liste les différentes séquences...
1. Historique des actions efféctuées
1. Informations sur tout les patients.



Après avoir entré le chemin vers le dossier de travail dans la barre "Dossier" et cliqué "Charger" la fenêtre ressemblera à ça :

![](images/images_install/Capture_fenetre_chargee_circle.PNG)

Les boutons 1 à 5 ne changent pas.
La liste de gauche contient tout les patients dans le dossier chargé avec un code couleur :
- rouge : aucun travail
- orange : travail en cours
- vert : patient complètement segmenté
- gris : patient chargé

En plus de ça entre 1 et 4 boutons supplémentaires correspondant au différentes lésions du patient sont présent :
- sain : exporte la segmentation actuelle d'un ovaire sain.
- 1 : exporte la segmentation de la première lésion 
- 2 : exporte la segmentation de la deuxième lésion 
- 3 : exporte la segmentation de la troisième lésion 

Les lésions 1, 2 et 3 sont indiquées dans la partie "Information du Patient".
Cette fenetre indique aussi quelles séquences ségmenter.
Si plusieures séquences sont sur la même ligne, en segmenter une seule suffit.

Quand toutes les lésions ont étées segmentées pour toutes les séquences, cliquer sur le bouton "Segmentation du patient terminée" fermera toutes les fenètres, chargera le prochain patient et marquera le patient actuel comme complété (sera affiché en vert).