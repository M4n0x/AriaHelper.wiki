# Spécifications

## Application
* Techno : Kotlin, Android
* Capteurs : NFC, Wifi, accéléromètre
* Support visé : smartphones / tablettes

## Contraintes
Le projet est accompagné de contraintes de développement, à choix parmi une liste fournie en phase d'analyse.\
Contraintes respectées :

* Persistance des données : sauvegarde des états de personnages (sorts, équipements)
* Utilisation de capteurs : génération d'entropie pour améliorer les jets de dés random
* Communication wifi et NFC : échanges entre les joueurs

# Principe

## Basique
Aria Helper est une application permettant de faciliter les parties du jeu de rôle papier "Aria" basé sur l'univers de [Game of rôle](https://gameofroles.wiki/view/Accueil)\
\
Durant les parties de jeu de rôle, la gestion des personnages (points de vie, seuils de compétence, etc...) et de l'équipement sur feuilles de papier peut vite se révéler fastidieuse. Aria helper vise à répondre à cette problématique en offrant un management personnage par personnage.

## Inspiration
Le jeu de rôle Donjon et Dragon, le référent en matière de jeux de rôle, dispose d'une application d'aide à la gestion du jeu : [D&D Beyond](https://www.dndbeyond.com/). Certains visuels (personnages, équipements) peuvent servir d'inspiration pour Aria Helper.

[[image/DnD beyond perso.jpeg]]\
_"Character sheet" sur D&D Beyond_


[[image/DnD stuff list.png]]\
_"Equipement" - Vue en layout 'list' sur D&D Beyond_

## Services offerts

* Gestion des personnages
    * Fiche de personnage
        * Vue avec un résumé du personnage (caractéristiques)
        * Possibilité de paramétrer les caractéristiques et de changer en tout temps
        * Possibilité de "topper" certaines caractéristiques
    * Possibilité de changer de personnage
        * Un "environnement" par personnage
* Possibilité de lancer des dés
    * Au minimum : d6, d10, d100
    * Génération d'entropie pour le lancer par l'utilisation de capteurs
* Gestion de l'inventaire
    * Ajouter/Modifier/Supprimer un équipement
    * Gestion de l'argent : pièce de cuivre (pc), pièce d'argent (pa), pièce d'or (po)
    * Possibilité de partager l'équipement ou po par contact NFC

### Feature ++

* Gestion d'un mode MJ (page dédiée ?)
    * Possibilité de distribuer des loots aux joueurs
    * Gérée par connexion wifi

# Suite de la conception
La phase de conception se poursuit avec les [schémas techniques](Schémas-techniques) pour la partie analyse, et par les [maquettes](mockup) pour la partie design/apparence.