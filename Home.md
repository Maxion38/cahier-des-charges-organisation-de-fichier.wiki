# Cahier des charges

## Contexte / client
Mr Sébastien est un photographe professionnel. Il réalise des prestations et doit être efficace dans son travail pour une meilleure satisfaction du client et pour pouvoir travailler d'avantage. Il aimerai alors optimiser le processus de photographie, surtout la postproduction. Une de ses pertes de temps est au niveau du tri et du choix des photos. A force de faire des prestation Sébastien à énormément de photos sur son disque et ses fichiers sont mal organisés, il aimerai organiser tout ça avant de les traiter ou de les archiver. Pour plus de clareté il trie manuellement ses photos par jour, donc un dossier par jour de photo. Mais cela lui prend en temps fou car il a beaucoup de photos et Windows met du temps à afficher les dates de prises de vue des photos en fromat raw. Plusieurs de ses amis photographes rencontrent la même problèmatique et souhaiterais aussi une solution. Il a principalement des fichiers raw, jpeg, mp4 et parfois des fichiers txt.

## Présentation du projet 
Mr Sébastien à de nombreuses photos non organisées sur son disque, il passe bcp de temps à trier toutes ces photos par jour de photo. Il aimerai alors avoir un programme qui serait capable de faire cela. C'est-à-dire un programme qui recupère la date de prise de vue d'une photo, si ce n'est pas déjà fait créer un dossier avec la date comme nom et déplace la photos dedans. Et cela pour toutes ces photos. 

## Objectif du client
Mr Sébastien souhaite optimiser son travail pour pouvoir se concentrer sur d'autres étapes plus créatives et moins pénible de la photographie, en automatisant l'organisation de ses fichiers ce qui lui permetrais ainsi d'augmenter sa productivité. Il veut organiser ses photos en prenant compte de la date comme critère de tri.

## Intervenants 
Client : Mr Sébastien.<br>
Prestataire : Maxime Bongartz, étudiant à l’EPHEC en technologie de l’informatique est resonsable de la conception et du développement du projet.

## Utilisateurs 
Le programme est la demande de Mr Sébastien et sera conçu selon ses besoins, mais il sera programmé correctement pour pouvoir être utilisé par ses amis. Le programme est initialement codé pour windows et une compatibilité avec d'autres systèmes d'exploitations classiques est préfèré mais n'est pas nécessaire.

## Demandes fonctionnelles 
* Interface simple en ligne de commande pour l'utilsation personelle du client
1.  Argument obligatoire: le chemin du dossier à trier <br>
2.  Arguments optionnels permettant de choisir le format de la date

* Interface graphique (gui) simple pour une utilisation plus convetionelle (pour les amis du client par exemple)
1.  Sélection du dossier que l'utilisateur veut trier <br>
2.  Bouton qui lance le tri du dossier <br>
* Rapidité et optimisation, si besoin utilisation de plusieurs coeurs du cpu.
* Algorithme simple et facilement compréhensible  
* Personalisation des noms de dossiers (choix du format de la date)
* Support des formats classiques (jpg, mp4, txt, etc). Le plus important est le support des formats raw (cr2, cr3, tiff, dng, etc) et donc l'extraction des métadonées afin de récupèrer la date de prise de vue de la photo. 
* En cas d'erreur par exemple lorsqu'une photo ne peut pas être déplacée pour une raison ou l'autre, elle restera intouchée et le programme continuera de tourner. Si il y a une erreur de paramètre par exemple, le programme plantera avec un message d'erreur cohérent.

## Contraintes
Mr Sébastien connais les bases de python et aimerais vérifier l'algorithme avant utilisation pour s'assurer qu'il n'y aura aucune perte de données. Le programme sera alors codé d'une manière très sécuritaire (programmation défensive), en python et sera fournis avec une documentation claire.

## Budget
Mr Sébastien vise un prix de 2400€ pour le programme complet en un mois avec un mvp après 2 semaines. Ainsi qu'une maintenace pendant 3 mois d'utilisation. Il est ouvert à la négociation.

## Planification 
Mr Sébastien estime que un mois pour la réalisation complète du programme est légitime et souhaiterais une démonstration d'un MVP après 2 semaines de travail. Ce MVP devra démontrer la capacité du programme à réaliser la structure des dossiers et le déplacement des fichiers. Sur bases de cela il fera des feedback qui devrons être pris en compte pour la suite. Une nouvelle instance serait préférée au bout de 3 semaines afin de faire d'éventuels derniers feedback et la remise du programme complet se fera au bout de 4 semaines. Mr Sébastien souhaite faire des réunions de type visio tous les 3 jours. La réalisation du projet est préfèrée à distance.
