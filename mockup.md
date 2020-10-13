# Mock-ups

## Vue principale (personnage)
La vue principale est la vue personnage. Chaque personnage est représenté sur la même vue, à raison d'un personnage par vue.\
Le personnage courant est sélectionné par le biais d'une combobox.\
L'application dispose d'un menu latéral (à la google play, qui disparait quand on utilise la page affichée) permettant de naviguer entre les 3 vues principales : Personnage (celle-ci), sac, et création de trésor.\
\
[[image/mockup/mainsuit.png]]

## Vues bag (équipements)
La seconde vue principale (Vue 1) de l'application représente la vue du sac du personnage courant. Elle affiche les items contenus dans son sac, et permet des interactions avec ces items.\
Description des vues :
1. Vue principale du sac
2. Un clic long sur un item de la liste le place en surbrillance et l'ajoute à la liste des objets sélectionnés. Un clic sur le bouton "NFC" transfert les objets ainsi sélectionnés via NFC
3. Un clic court sur un item de la liste fait apparaitre son détail
4. Un clic sur le bouton "trésor" déclenche la recherche d'un trésor par WIFI. Si un maitre de jeu a partagé un coffre sur le réseau wifi, il apparaît et peut être collecté.

[[image/mockup/bagsuit.png]]

### Préparation de loot (WIFI)
L'utilisateur "maitre du jeu" peut préparer un coffre au trésor. Il a alors accès à la vue de création du coffre.\
Il peut ajouter des items et des pièces. Une fois que son coffre est prêt, il peut cliquer sur "partager".
Tous les joueurs connectés sur le wifi de l'utilisateur peuvent recevoir le contenu du coffre en appuyant sur le coffre de la vue équipement.\
\
[[image/mockup/lootsuit.png]]