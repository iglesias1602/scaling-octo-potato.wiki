# Rapport du Projet

## Objectifs du projet:
L'objectif principal de ce projet est la création du circuit imprimé permettant de mesurer et afficher une distance et de contrôler des leds en fonction de la distance mesurée, laquelle peut être modifiée grâce à une interface graphique. Ce projet sera réalisé à l'aide d'un microcontrôleur Raspberry pi pico programmé en micro python.

## Répartition du travail:
A l'heure actuelle une partie du groupe s'est concentré sur la programmation, afin de déterminer l'utilité d'électronique supplémentaire au microcontrôleur.

## Schéma dans Eagle:
TBA
## Etat d'avancement du projet:

-La simulation et la programmation démontrent le minimum requis pour le fonctionnement de base du projet, comprenant:

-La mesure d'une distance grâce au senseur de distance HC-SR04

-L'utilisation de cette distance par le programme et son affichage sur deux afficheurs 7 segments

-Le contrôle de deux leds en fonction de la distance mesurée

-La possibilité de modifier la distance de seuil grâce à une interface graphique

-Les éléments non considérés par la simulation sont:

-La nécessité de mettre une résistance à chaque pin des afficheurs

-le pont diviseur de tension 5V-3.3V pour le HC-SR04

-L'établissement du schéma électronique sur Eagle n'est pas encore officiellement commencé
## Choix de l'électronique et programmation:
La programmation du microcontroleur s'est faite en ayant comme objectif de pouvoir un maximum se contenter du raspberry en lui-même, afin d'avoir un minimum de pins inutilisée et dans un soucis d'économie et de simplicité du nombre d'éléments constituant le projet. (oui, oui, la bonne excuse)


## Etat de la simulation

![image](https://user-images.githubusercontent.com/93054207/224496357-7b08beee-a7be-4131-bdee-a9c133370f78.png)
