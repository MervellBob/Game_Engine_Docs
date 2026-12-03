---
tags:
  - Game_Developpement
  - Engine_Programmation
  - Engine_Core
---

# Introduction 
Dans ce document, je commencerai par une introduction à l’ECS, avec une définition rapide et un aperçu du contenu. Je détaillerai ensuite son utilité, son fonctionnement et l’architecture de mon ECS, ainsi que les choix de conception retenus. Enfin, je présenterai la documentation de son implémentation en Rust, module par module.

## Sommaire
- [[#Introduction]]
	- [[#Sommaire]]
	- [[#Présentation]]
- [[#Architecture et principes de conception]]
	-  [[#Intérêts d'une architecture ECS]]
	- [[#Fonctionnement d'un ECS]]
	- [[#Choix d'architecture de mon ECS]]
- [[#Documentation de mon ECS]]
	- 


## Présentation

![[10-19 General/10 Lexique/10.024 Entity Component System|10.024 Entity Component System]]

# Architecture et principes de conception

## Intérêts d'une architecture ECS

Les deux grandes raison pour lesquels on pourrait choisir une architecture ECS, sans ordre particulier, un ECS peut permettre des gains de performances en optimisant les accès mémoires et en facilitant le multi threading. Un système ECS à aussi comme intérêt de simplifier la composition qui peut simplifier l'organisation du code ainsi que la modification de comportement au runtime.
Pour ces raisons un ECS brille dans un environnements complexe, avec beaucoup d'objets ayant des propriétés et des comportements qui se combine. Mais l'ECS est pertinent seulement si cette composition de données et de traitement apporte quelque chose au projet. (Donc pas sur un jeu simple, ni sur du web-dev par exemple)

### Performances
Dans cette section je vais détailler les deux principales raisons pour lesquels un ECS peut avoir un impact positif sur la performance d'un projet informatique. 
#### L'optimisation des accès mémoire
##### La latence mémoire
La performance d'un programme informatique est dictée par les réalité physique des composants (hardware) qui compose un ordinateur. Donc pour comprendre quels optimisations on peut apporter à un programme il faut comprendre dans une certaine mesure le fonctionnement des composants d'un ordinateur. 
Pour faire simple on va s'intéresser seulement au CPU et a la RAM en ignorant les autres par exemple le GPU qui lui peut facilement basculer d'une tache à une autre et donc peut accepter le temps d'attente d'un appel mémoire.

Le CPU (processeur) est le cerveau de l'ordinateur, et la ram (mémoire vive) est la mémoire à court terme de l'ordinateur, c'est dedans que les programmes stockent ce qui sert a leurs fonctionnement. (A l'opposé de la mémoire de stockage qui est plus lente mais stocke de l'information sur le long terme comme les documents).
Donc lorsque l'ordinateur à besoin de faire un calcul, ce qui se passe derrière c'est grossièrement le CPU demande l'information à calculer à la mémoire, puis fait son calcul et enfin stocke le résultat dans la mémoire.
On comprend donc que le temps réel de calcul dépend **en général** de la vitesse du processeur, mais aussi de la latence mémoire, c'est à dire le temps entre le moment ou le processeur demande une information et le moment ou il la reçoit. Le débit de mémoire est important aussi mais moins nécessaire à la compréhension de notre problème précis.

**Notre problème étant la latence mémoire**, en effet, un cycle de calcul d'un CPU est de l'ordre de 0.25 nanosecondes (pour un CPU à 4 GHz) tandis que la latence d'un aces mémoire depuis la RAM est de l'ordre de 60 à 100 nanosecondes. **Soit autour de 200 fois plus lent dans le meilleur des cas**. Ce qui signifie que même pour des calculs *"lent"* comme divisions ou racines carré (une dizaine de cycles), l'accès mémoire depuis la RAM est toujours 20 fois plus lente que le calcul.
Donc un core de CPU qui fait une seule division depuis la ram passe la majorité de son temps à attendre pour pouvoir faire son calcul, ce qui est pas fou.

Heureusement les concepteurs d'ordinateurs on compris le problème et on donc fourni plusieurs solutions a ce problème. 
La première est de la **mémoire placé directement sur le CPU qui est donc plus rapide** d'accès mais beaucoup plus petite c'est les fameux L1, L2 et L3. (Je vais pas rentrer en détail ici retenez juste que c'est de la mémoire de plus en plus petite et rapide d'accès de L3 vers L1).
La seconde solution est **le pré-fetching**, l'idée est la suivante: Les accès mémoire ne sont font pas un par un mais 64 bit par 64 bit, et lorsque le CPU détecte qu'on utilise les données dans l'ordre (ascendant ou descendant) il peut demander le prochain morceau de 64 bit en avance pour pas avoir besoin de payer le coût de l'accès mémoire.
##### Les optimisations mémoire.

D'après le fonctionnement vu au dessus, une solution pour augmenter les performances d'un processus serait donc de réduire la quantité de mémoire utilisé pour un calcul <sub>(pour que plus rendre dans les mémoire L1-L3)</sub>, ainsi qu'arranger les données dans l'ordre pour profiter un maximum du pré-fetching.

Avant de montrer comment une architecture ECS répond à ces informations, on va commencer par voir comment se comporte de la programmation orienté objet (POO) classique vis a vis de celle-ci.

Dans un POO, supposons qu'on ait une classe de type "ennemi" qui contient comme information, la position de l'ennemi, sa vitesse, ainsi que son nombre de points de vie. On va regarder la manière dont cet objet rempli la mémoire.
- Pour les PVs (<mark style="background:rgba(5, 117, 197, 0.2)">H pour hp</mark>)on a un entier donc 32 bit donc 4 Octets. 
- Pour la position (<mark style="background:rgba(240, 200, 0, 0.2)">P pour position</mark>) on à un vecteur soit 3 entiers donc 12 Octets.
- Même chose la vitesse  (<mark style="background:rgba(163, 67, 31, 0.2)">S pour Speed</mark>) est représenté par un vecteur donc 12 Octets.

Dans une ligne de cache de 64 octets (la taille d'un bloc mémoire demandé par le CPU) on peut rentrer un peu plus de 2 ennemis de la manière suivante (une case=4 Octets)

| <mark style="background:rgba(5, 117, 197, 0.2)">H</mark> | <mark style="background:rgba(240, 200, 0, 0.2)">P</mark> | <mark style="background:rgba(240, 200, 0, 0.2)">P</mark> | <mark style="background:rgba(240, 200, 0, 0.2)">P</mark> | <mark style="background:rgba(163, 67, 31, 0.2)">S</mark> | <mark style="background:rgba(163, 67, 31, 0.2)">S</mark> | <mark style="background:rgba(163, 67, 31, 0.2)">S</mark> | <mark style="background:rgba(5, 117, 197, 0.2)">H</mark> | <mark style="background:rgba(240, 200, 0, 0.2)">P</mark> | <mark style="background:rgba(240, 200, 0, 0.2)">P</mark> | <mark style="background:rgba(240, 200, 0, 0.2)">P</mark> | <mark style="background:rgba(163, 67, 31, 0.2)">S</mark> | <mark style="background:rgba(163, 67, 31, 0.2)">S</mark> | <mark style="background:rgba(163, 67, 31, 0.2)">S</mark> | …   | …   |
| -------------------------------------------------------- | -------------------------------------------------------- | -------------------------------------------------------- | -------------------------------------------------------- | -------------------------------------------------------- | -------------------------------------------------------- | -------------------------------------------------------- | -------------------------------------------------------- | -------------------------------------------------------- | -------------------------------------------------------- | -------------------------------------------------------- | -------------------------------------------------------- | -------------------------------------------------------- | -------------------------------------------------------- | --- | --- |
Ce qui signifie donc que lorsque le processeur a besoin de faire un calcul pour mettre a jour la valeur des PVs des ennemis du jeu, alors **la majorité des données récupérées sont inutiles pour le calcul** vu qu'elles concernent un autre aspect indépendant de l'ennemi.

L'approche de l'ECS est de plutôt que de créer une liste d'objets ennemies <sub>(et une autre d'allié, et une autre pour les murs et une autre pour les items…)</sub>, on créer plutôt une liste de positions de tous les objets du jeu <sub>(et une liste de toutes les vitesses, et une autre des PVs…)</sub>. Ce qui change donc c'est que désormais on a ordonnée  notre mémoire de façon à ne charger que l'information dont on à réellement besoin pour nos calculs. Ce qui améliore drastiquement nos accès mémoire. Le coût pour cette amélioration est la complexité de mise en place de ce système. 

| <mark style="background:rgba(5, 117, 197, 0.2)">H</mark> | <mark style="background:rgba(5, 117, 197, 0.2)">H</mark> | …                                                        | …                                                        | …                                                        | …                                                        | …   | …   |
| -------------------------------------------------------- | -------------------------------------------------------- | -------------------------------------------------------- | -------------------------------------------------------- | -------------------------------------------------------- | -------------------------------------------------------- | --- | --- |
| <mark style="background:rgba(240, 200, 0, 0.2)">P</mark> | <mark style="background:rgba(240, 200, 0, 0.2)">P</mark> | <mark style="background:rgba(240, 200, 0, 0.2)">P</mark> | <mark style="background:rgba(240, 200, 0, 0.2)">P</mark> | <mark style="background:rgba(240, 200, 0, 0.2)">P</mark> | <mark style="background:rgba(240, 200, 0, 0.2)">P</mark> | …   | …   |
| <mark style="background:rgba(163, 67, 31, 0.2)">S</mark> | <mark style="background:rgba(163, 67, 31, 0.2)">S</mark> | <mark style="background:rgba(163, 67, 31, 0.2)">S</mark> | <mark style="background:rgba(163, 67, 31, 0.2)">S</mark> | <mark style="background:rgba(163, 67, 31, 0.2)">S</mark> | <mark style="background:rgba(163, 67, 31, 0.2)">S</mark> | …   | …   |

#### Le multi threading

Une autre amélioration de performance qui est notable en général  est le multi-threading, qui consiste à avoir deux parties du processeur faire des calculs indépendant <sub>(dans ce qu'on appel de threads)</sub> en simultané. Le multi-threading sous entend que deux données ne sont pas modifiées en même temps<sub>(ou lu et modifié en même temps).</sub> En effet si deux threads essaie de modifier une valeur en même temps, alors on ne peut pas savoir dans quel ordre se font les opérations et donc on ne peut pas savoir si le résultat sera correct. 

L'ECS ne permet pas le multi-threading, cependant **l'organisation des données faite par un système ECS, rend plus facile le fait de déterminer si une information est utilisé par un process quelque part.** C'est donc plus facile d'avoir deux threads qui travail respectivement sur les PVs et les positions en simultané.

### Composition

Autre l'aspect gain de performance, l'architecture ECS a aussi un intérêt du point de vue du game design et de l'architecture du code. C'est celui de la composition, la ou en POO, la composition est possible grâce a des manières détournées <sub>(ex: rajouter une variable qui représente un lien vers un autre objet et utiliser cet objet pour dicter certains comportements.)</sub> Dans une architecture ECS, la composition y est centrale à la manière de l'héritage dans une POO. 

L'avantage de la composition peut être illustrer avec cet example. En supposant un jeu complexe avec un bestiaire d'animaux très complet, on va avoir par exemple un dragon et un arbre. Une structure de classe cohérente serait d'avoir tout en haut de l'architecture la classe des objets du jeux, puis une classe pour les animaux et une autre pour la flore. Puis dans les animaux, une classe pour les dragons et dans la flore une classe pour les arbres.

Maintenant supposons que l'on veuille rajouter un arbre qui crache du feu, il faut donc faire une classe qui hérite de la classe "arbre", mais qui incorpore aussi des éléments de dragons (pour cracher du feu). Hors il n'est pas possible d'hériter des caractéristiques de deux classes. Ce n'est pas un problème insoluble loin de la, par contre plus un jeu est complexe, plus cette limitation pousse à une architecture complexe et à de la duplication de code. 
![[00-09 Gestion des connaissances/09 Pièces jointes/Pasted image 20261125154659.png]]
En composition on a pas vraiment le problème puisqu'il suffit de rajouter un composant "cracheur de feu". 

## Fonctionnement d'un ECS

Maintenant qu'on comprend bien l'utilité d'un système ECS, je vais détailler le fonctionnement d'un tel système et par extension comment un ECS organise les données dans la mémoire et permet la composition triviale.

### Détail des composantes d'un ECS

Comme les définitions précédentes des mécanismes composant un ECS sont de surface, je vais prendre le temps de bien les détailler ainsi que de rajouter d'autres mécanismes fondamentaux a mon implémentation ECS.

- L’entité, dans un système ECS, est la brique dont l'unique but est **d'identifier chaque élément dans le jeu**. Dans son implémentation la plus simple, ce n'est donc qu'un numéro différent pour chaque objet dans le jeu. Cependant beaucoup d'implémentations, dont la mienne, utilisent aussi un autre numéro pour identifier la génération de l'objet <sub>(ce qui permet de s'assurer de la validité d'une entité, plus de détail dans la doc)  </sub>.

- Le composant, **représente  uniquement de l'information à propos de l'entité auquel il est attaché.**  Chaque élément non vide du jeu est décris par son entité et le ou les composants qui y sont attaché. Un composant peut contenir de l'information par exemple un vecteur pour la position, ou même être vide et alors le nom du composant lui même est l'information comme un tag. Un composant peut être ajouter ou retirer à une entité à tout moment. C'est l'organisation des composants dans la mémoire qui permet les gains de performances expliqué au dessus. *(L'idée étant de stocké les composants non pas par entité, mais pas type de composants)*. 

- Le système est la brique algorithmique qui s'applique aux composants. La ou les composants représentent l'information, **les systèmes représentent les comportement.** Ainsi un système n'est pas attaché à une entité mais est conçu pour s'appliquer à une certaines combinaison de composants. Ainsi toutes les entités qui possèdent cette combinaison de composants seront affectées.

- **L'archétype est une solution de stockage des entités et des composants.** Un archétype représente une combinaison exclusive de composants appelé signature. Autrement dit un archétype stocke toutes les entités (et leurs composants) qui possèdent exactement la même signature (même combinaisons de composants). Les instances de composants de chaque types sont rangés de manières contigu dans la mémoire, leurs index étant le même que celui de l'entité correspondante. Cette solution créer donc des îlots de mémoire contiguë pour chaque type de composant plutôt qu'un seul bloc. La raison de ce compromis est que ce stockage permet d'identifier de manière inhérente les composants à modifier. En effet pour un système donné, celui-ci ne s'applique pas nécessairement à tout les composant du "type A", cependant si un système doit s'appliquer à un archétype alors par définition il s'applique a tout les composants du "type A" dans cet archétype. Ça permet d'éviter les caches miss (composants demandé dans la mémoire mais pas utilisé (à ce moment)).

- Une Query est **une requête qui permet de d'identifier les archétypes sur lesquels un système doit s'appliquer**. Comme dit précédemment, un système s'applique à une combinaison de composants *disons A et B* de plus un archétype stocke toutes les entités correspondant à une signature. Ainsi un système doit s'appliquer à toutes les instances de composants dans les archétypes dont la signature contient  A et B. La query permet donc au système d'itérer sur tout les archétypes nécessaire. Une query permet aussi de **mieux détailler sur quoi appliquer un système**, par exemple on peut créer une query qui permet de récupérer les archétypes correspondant à: "Composant A et B mais qui n'ont pas composant C". ou justement qui ont un autre composant (un tag par exemple). Enfin **une query permet aussi de préciser la manière** dont on utilise un composant (simple lecture ou modification), ce qui est utile pour le multi-threading

## Choix d'architecture de mon ECS


Maintenant qu'on connait les principaux éléments qui compose une architecture ECS (et plus particulièrement ceux de mes choix d'architecture). On va pouvoir voir comment marche réellement un ECS, aussi bien du point de vue du game développeur qui en utilise un que du point de vue de l'engine programmer qui le met en place. Pour expliquer comment chaque élément s'articule avec les autres, je vais le faire sous forme de FAQ.
##### 1. On a vu plus tôt que les archetypes servent à stocker les entités et composants, mais en détail, comment est stocké un objet dans un archetype?

Pour rappel tout objet dans le jeu est décrit par son entité (identifiant) et une combinaison de composants (ses caractéristiques). Chaque objet est stocké dans un seul archetype et lorsqu'un composant y est ajouté/retiré alors on change l'objet d'archetype.

Dans le code, un archétype est composé de trois éléments :

- Une colonne d'entités, où chaque ligne correspond à un objet unique.
- Un dictionnaire associant chaque type de composant à un index de colonne spécifique.
- Un ensemble de colonnes de composants, où chaque colonne regroupe toutes les instances d'un seul et même type.

L'élément central de cette structure est l'alignement par index : si l'entité d'un objet se trouve à la ligne *x*, alors l'intégralité de ses composants se trouve également à la ligne *x* dans leurs colonnes respectives. Afin d'optimiser les performances et d'assurer un accès mémoire contigu, l'archétype est maintenu dense ; lors de l'ajout ou du retrait d'un objet, les données sont réorganisées pour combler tout vide, l'ordre des entités n'a pas d'importance.

##### 2. Comment et pourquoi un objet change d'un archétype à un autre?

**Pourquoi?**
Le changement d'archétype est une conséquence du changement des caractéristiques d'un objet. Pour le game développeur, ce qui importe c'est le changement de composant. Par exemple lorsqu'on rajoute une caractéristique à un objet (par exemple un tag *"visible"*) alors l'ECS doit changer la localisation de l'objet.

**Comment?**
Les archetypes sont gérer par un archetype_manager, sont rôle est de connaître tout les archetypes existants, d'en créer ou supprimer au besoin, ainsi que de stocker la localisation de chaque objet (son archetype ainsi que son numéro de ligne). Lorsqu'une modification d'entité à lieu (voir question correspondante), l'archetype manager est ordonné de retirer l'entité de son ancien archetype et de la rajouter à son archetype destination (en le créant si besoin). 

##### 3. Comment est ce que le game développeur créer/modifie un objet ?

Comme dit précédemment un objet dans le jeu, est une entité à laquelle est attaché des composants. Dans mon ECS l'interface vers l'ECS est faite avec un objet *"world"*, le world est le parent de tout l'ECS aussi **le world fourni les fonctions pour l'ajout la suppression et la modification d'une entité.** Par modification d'entité je sous-entend modification/ajout/suppression de ses composants.

##### 4. Comment est ce que le game développeur créer/modifie un composant ?

Il faut distinguer le type de composant et l'instance d'un composant. Les deux peuvent être appelé composant selon le contexte. Le type correspond a la définition du composant, c'est la qu'on dit un composant position contient un vecteur de 3 float. Une instance est une installation unique de ce type de composant, associé à une entité et avec une certaine valeur.

Pour modifier une instance, le *"world"* fourni une fonction dédié. 
Pour créer un type de composant, le game développeur doit créer une structure avec le trait Component. (C'est une abstraction Rust ) Mais ce que ça signifie c'est que le développeur doit fournir au moteur de jeu (à l'ECS) un plan pour pouvoir utiliser et créer ce nouveau type de composant. 
Le moteur de jeu peut venir avec ses propres composants déjà existant pour les besoins commun à la plupart des jeux, comme un composant *position*, ou *nom*…

##### 5. Comment est ce qu'un système fonctionne ?

Pour rappel, le système représente le code qui va modifier la valeur des composants (et donc le comportement des entités). Par exemple un système appelé *"apply_gravity"* va contenir un code qui dont l'unique objectif est de modifié la valeur d'une vitesse selon la force de gravité. Ce sont les queries (et le scheduler) qui détermine sur quoi et quand appliquer le système.
C'est au game développeur  de créer ses systèmes pour obtenir le comportement désirer pour son jeu. Comme pour les composants, Le moteur de jeu peut venir avec ses propres systèmes. (Le moteur de jeu fourni une abstraction pour créer et enregistrer des systèmes)

##### 6. Comment est ce qu'un système trouve les objets concerné sur qui s'appliquer ?

Les queries ont le rôle de permettre aux systèmes de s'appliquer au bonnes entités. Lors de la création d'un système, le game développeur doit préciser des filtres sur quoi s'appliquer. Ainsi il peut/doit préciser:
- Les composants modifiés par le système (ex: *"vitesse"* pour *"Apply_gravity"*)
- Les composants lu sans modification (ex: "*masse*" pour *"Apply_inertie"*)
- Les composants dont la présence exclut l'entité (ex: *"Levitating"* pour *"Apply_gravity"*)
- Les composants requis pour que l'entité soit prise en compte (ex: *"is_processing"*)

La distinction entre simple lecture et modification est nécessaire pour permettre au moteur de jeu de planifier l'execution des systèmes (pour éviter que deux modifient la même valeur en même temps). Les deux autres champs permettent au développeurs de précisément décider sur quoi s'applique un système.

Du point de vue du développeur, tout se fait par les composants  donc de manière organique par les caractéristiques des objets de leur jeu, les archétypes pourrait tout aussi bien ne pas exister.
Du point de vue de l'ECS, les queries utilisent les archétypes et leurs signature (liste des types de composants qui les définissent) afin de permettre au système d'itérer sur chaque entité de chaque archétype qui correspondent à la query.
De plus une modification d'entité ne mène que rarement à la modification des archétypes qui correspondent à une query (seulement lors de la création ou suppression d'un archétype).

##### 7. Quand est-ce que les systèmes sont appliqué ?

Ce n'est pas l'ECS qui décident quand les systèmes doivent s'appliquer mais le scheduler. Le rôle du scheduler est de planifier l'ordre d'execution des systèmes selon les information donnés par les queries (quel composant modifié et lu). Le détail de ce fonctionnement sera donné dans la note dédié [[20-29 Science du numérique/24 Game Developpement/24.01 Game_Engine_Docs/02 Scheduler|02 Scheduler]].
# Documentation de mon ECS
