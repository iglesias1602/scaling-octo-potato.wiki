# Rapport du Projet

## Groupe et membres

**Groupe n°2**

* IGLESIAS GARCIA Carlos Antonio
* MAES Simon
* MOENS PENNEWAERT Antoine
* PIRONET Lucas
* SAUCEZ Désiré

## Objectifs du projet:
L'objectif principal de ce projet est la création d'un circuit imprimé permettant de mesurer et afficher une distance et de contrôler des leds en fonction de la distance mesurée, laquelle peut être modifiée grâce à une interface graphique. Ce projet sera réalisé à l'aide d'un microcontrôleur Raspberry pi pico programmé en micro python.

Ce projet à également pour but d'évaluer les compétences en électronique pratique, électronique de programmation et organisation de groupe des différents membres.

## Répartition du travail:

Carlos et Lucas se sont concentré sur la programmation, afin de déterminer l'utilité d'électronique supplémentaire au microcontrôleur.

Antoine, Désiré et Simon se sont occupés des différents schémas ainsi que de compléter le wiki/rapport.

## Schéma dans Eagle:
![shéma](https://i.imgur.com/H1v6wTZ.png)
## Etat d'avancement du projet:

La simulation et la programmation démontrent le minimum requis pour le fonctionnement de base du projet, comprenant:

* -La mesure d'une distance grâce au senseur de distance HC-SR04

* -L'utilisation de cette distance par le programme et son affichage sur deux afficheurs 7 segments. Le comportement des afficheur en fonction du nombre mesuré est également implémenté:
  * Seul un seul afficheur s'allume si le nombre est plus petit que 10 cm
  * Dans le cas d'une mesure supérieure à 100 cm, le nombre des dizaines s'affiche sur le deuxième afficheur et les centaines s'affiche sur le premier avec le dot point de l'afficheur.

* -Le contrôle de deux leds en fonction de la distance mesurée

* -La possibilité de modifier la distance de seuil

* Une première interface graphique à déjà été réalisée


Les éléments non considérés par la simulation sont:

* -La nécessité de mettre une résistance à chaque pin des afficheurs

* -le pont diviseur de tension 5V-3.3V pour le HC-SR04


Les éléments à encore implémenter au code sont:

* Le lien entre une interface graphique et le programme principal

-L'établissement du schéma électronique sur Eagle est fait et le schéma brd aussi.

## Choix de l'électronique et programmation:
La programmation du microcontrôleur s'est faite en ayant comme objectif de pouvoir se contenter un maximum du raspberry en lui-même, afin d'avoir un minimum de pins inutilisée et dans un soucis d'économie et de simplicité du nombre d'éléments électroniques constituant le projet.


##  Etat de la simulation

![image](https://user-images.githubusercontent.com/93054207/224496357-7b08beee-a7be-4131-bdee-a9c133370f78.png)

[Lien du code](https://github.com/iglesias1602/scaling-octo-potato/blob/e97d95165850db136a31b570d5682745259578eb/code_pico.mpy)


## Aperçu de l'interface graphique


![gif](https://user-images.githubusercontent.com/92795126/219708763-d95c829b-2dfa-490d-b9af-1fa8079ecec7.gif)

