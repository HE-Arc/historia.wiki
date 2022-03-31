![](https://i.imgur.com/pW7K0Xp.png)

Projet Historia

<font size="4pt"><sup>*Semestre printemps 2022*</sup></font>

###### tags: `Projet - Historia`

# <font size="8pt"><b>Cahier des charges : </b></font>

<font size="4pt"><strong>Nom du projet : </strong>Historia</font> 

---

<font size="3pt">_**Auteurs :**_</font>
@Alex.Mozerski 
@Simon.Meier 
@Yasmine.Margueron

<font size="5pt"><b>Table des matières : </b></font>
  * [1. Contexte](#1-contexte)
  * [2. Objectifs](#2-objectifs)
    + [2.1 Principaux](#21-principaux)
    + [2.2 Secondaires](#22-secondaires)
  * [3. Besoins et contraintes](#3-besoins-et-contraintes)

---

## 1. Contexte

Dans le cadre du cours de développement web, un projet utilisant le *framework* Django doit être réalisé en équipe.

Le projet doit contenir une base de données avec une relation N-N ainsi que différents utilisateurs.

## 2. Objectifs

L'objectif est de développer une application de quiz portant sur des personnages historique.

L'utilisateur peut lancer une partie pouvant porter sur une catégorie, par exemple les sciences:

![](https://i.imgur.com/Wbs1q2P.png)

Puis il doit ensuite répondre à une série de questions en rapport avec le thème sous la forme:

![](https://i.imgur.com/Cwy6CzA.png)

Enfin, une fois le quiz terminé, un score est calculé en fonction du nombre de réponses justes. Il est enregistré et affiché dans un panneau de score consultable depuis le menu principal sous forme de leaderboard.

![](https://i.imgur.com/6acmg21.png)

### 2.1 Principaux

- Base de donnée:
    - Avoir des catégories de questions.
    - Questions portent sur des personnages historique.
    - Relation question-réponse.
- Administrateur : 
    - Création de nouvelles catégories.
    - Création de nouvelles questions et réponses.
    - Création de quiz.
- Page d'accueil :
    - Enregistrement et création de l'utilisateur.
    - Une fois User enregistré, accès au démarrage d'un quiz.
    - Affichage du leaderboard.
- Page de quiz:
    - Affichage des différentes catégories de quiz.
    - Questions au fur et à mesure avec de l'aléatoire parmi la liste de questions de la catégorie.
    - Boucle de jeu:
        - Nombre de questions.
        - Niveau de difficulté.
- User :
    - Participation à un quiz.
    - Avoir un score.

### 2.2 Secondaires

- Théorie :
    - Réaliser des pages théoriques, permettant aux utilisateurs de s'instruire.
    - Page de réponses et sources / bibliographies (est-ce vraiment la bonne réponse?)
- Système de classements

## 3. Besoins et contraintes

- Le projet doit être réalisé avec le *framework* [Django](https://www.djangoproject.com/).
- Le projet doit être rendu la semaine 15, soit entre le 11 et le 18 avril 2022.
- La base de donnée doit comporter au minimum une relation n à n.
