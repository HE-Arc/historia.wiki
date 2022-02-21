![](https://i.imgur.com/pW7K0Xp.png)
Projet Historia
<font size="4pt"><sup>*Semestre printemps 2022*</sup></font>
###### tags: `Projet - Historia`

# <font size="8pt"><b>Cahier des charges </b></font>

<font size="4pt"><strong>Nom du projet : </strong>Historia</font> 

<font size="3pt">_**Professeur**_ : David Grunenwald et Alexander Wohlfahrt</font>

---

<font size="3pt">_**Auteurs :**_</font>
Alex Mozerski 
Simon Meier 
Yasmine Margueron

---

## 1. Contexte

Dans le cadre du cours de développement web, un projet utilisant le *framework* Django doit être réalisé par équipe de trois.

Le projet doit contenir une base de données avec une relation N-N ainsi que différents utilisateurs.

## 2. Objectifs

L'objectif de notre projet est de développer une application de quiz portant sur des personnages historique.

L'utilisateur peut lancer une partie pouvant porter sur une catégorie, par exemple les sciences :

![](https://i.imgur.com/Wbs1q2P.png)

Puis il doit ensuite répondre à une série de questions en rapport à ce thème sous la forme :

![](https://i.imgur.com/Cwy6CzA.png)

Une fois le quiz terminé, un score est calculé en fonction du nombre de réponses correctes. Il est enregistré et affiché dans un panneau de score consultable depuis le menu principal sous forme de leaderboard :

<img src="https://i.imgur.com/l4D1fCw.png" width="400">



### 2.1 Principaux

- Base de données :
    - Avoir des catégories de questions
    - Questions portant sur des personnages historique et réponses.

- Page d'accueil :
    - Enregistrement et création de l'utilisateur
    - Une fois enregistré, accès au quiz
    - Affichage des différentes catégories de quiz

### 2.2 Secondaires

- Administrateur : 
    - Création de nouvelles catégories.
    - Création de nouvelles questions.

- Théorie :
    - Réaliser des pages théoriques, permettant aux utilisateurs de s'instruire.


## 3. Besoins et contraintes

- Le projet doit être réalisé avec le *framework* [Django](https://www.djangoproject.com/).
- Le projet doit être rendu la semaine 15, soit entre le 11 et le 18 avril 2022.
- La base de donnée doit comporter au minimum une relation n à n.