# Choix du SDK
La première question à se poser lors du développement d'une application mobile est la version du SDK choisie.\
En effet, chaque version apporte de nouvelles features, résous certains bugs, et offre de nouvelles possibilitées d'intégration hardware aux développeurs.\
Mais cela a un prix : L'application ne peut tourner que sur des appareils avec version d'android superieure ou égale à celle utilisée durant le développement.

## Choix possibles
* Les exercices de cours sont effectués sous [android 8.0 (Oreo)](https://developer.android.com/about/versions/oreo/android-8.0). Ce SDK a une compatibilité de devices de 60%, et offre toutes les fonctionnalitées dont a besoin Aria Helper, et a l'avantage d'être relativement connue du groupe de développement.
   * La [SDK 8.1](https://developer.android.com/about/versions/oreo/android-8.1) est une "version itérative" du SDK 8.0, qui corrige quelques bugs gênants sur certains appareils, et surtout, replace le fromage au-dessus de la viande dans l'emoji hamburger (Voir Annexe). Malgré ce détail très important, aucune amélioration majeur ne serait un atout pour notre projet.
* La [SDK 9.0](https://developer.android.com/about/versions/pie/android-9.0) touche 40% des appareils andrdoid. Elle perd 20% de compatibilité par rapport à la version 8.0. Elle apporte cependant son lot de features, dont un gros effort sur les notifications intelligentes et les bitmaps. Ces features ne sont pas au coeur d'Aria Helper, la perte de 20% ne semble pas se justifier ici.
* La [SDK 10.0](https://developer.android.com/about/versions/10?gclid=Cj0KCQjwoJX8BRCZARIsAEWBFMIv_gAIzdgNE2qJ79mv0AykoRs8i7Og78jZvaMy-oq2Vgu9tc1yeoIaAp0gEALw_wcB&gclsrc=aw.ds) offre 8.2% de compatibilité avec les appareils actuels. La part de marché touchée est jugée bien trop faible pour notre application, qui se veut communeautaire et doit pouvoir se partager sur un grand nombre d'appareils.

## Choix retenu
Le meilleurs compromis est de rester sur la SDK 8.0. C'est un environnement sur lequel nous nous entraînons en cours, et les analyses des versions suivantes n'ont pas relevé de feature essentielle ou utile pour notre application. C'est donc celle qui est retenue.

## Annexe
\
[[image/android/ham8.0.png]]
\
_Emoji hamburger, android 8.0 (cheese below patty on google android 8.0)_
\
[[image/android/ham8.1.png]]
\
_Emoji hamburger, android 8.1 (cheese fixes, above patty)_