---
layout: page
title: Scrum
permalink: scrum.html
---

## Qu'est-ce que Scrum ?

Scrum est l'une des méthodes agiles les plus utilisées.

Scrum est un cadre de travail léger (*framework*) qui aide les personnes, les équipes et les organisations à générer de la valeur grâce à des solutions adaptatives pour des problèmes complexes. Il peut être utilisé dans de nombreux domaines : développement logiciel, aéronautique, construction, enseignement ou recherche.

Scrum repose sur l'apprentissage empirique : les décisions sont prises à partir de ce que l'équipe observe et apprend. Ce cadre favorise notamment :

- des cycles courts avec des rétroactions fréquentes ;
- la transparence sur le travail et les difficultés rencontrées ;
- l'adaptation continue au contexte et aux changements ;
- la priorité aux éléments ayant le plus de valeur ;
- l'auto-gestion et la responsabilité collective ;
- une amélioration continue des pratiques.

Scrum n'est pas une méthode prescrivant une suite détaillée de tâches. C'est un cadre simple à comprendre, mais qui demande de la pratique pour être appliqué efficacement.

## Les éléments de Scrum

Scrum rassemble trois éléments principaux :

| Élément | Nombre |
|---|---:|
| Responsabilités dans la Scrum Team | 3 |
| Événements | 5 |
| Artefacts | 3 |

### Responsabilités

Une **Scrum Team** est une petite équipe pluridisciplinaire et auto-gérée. Elle réunit généralement dix personnes au maximum et comprend trois responsabilités :

1. **Product Owner** (PO) : responsable de la maximisation de la valeur produite par l'équipe. Le Product Owner définit les objectifs du produit, gère le Product Backlog et décide de l'ordre des éléments qui y sont inscrits.
2. **Scrum Master** (SM) : responsable de l'efficacité de la Scrum Team. Il ou elle accompagne l'équipe dans l'application de Scrum, aide à résoudre les obstacles, facilite les événements et soutient les parties prenantes. Le Scrum Master n'est pas responsable de la hiérarchie de l'équipe ni du suivi détaillé de ses tâches.
3. **Developers** : responsables de la création de chaque incrément utilisable. Ils planifient le travail, construisent le produit, vérifient sa qualité et assurent le respect de la Definition of Done.

### Événements

Scrum organise le travail en **sprints** : des cycles de durée fixe d'un mois maximum, souvent d'une ou deux semaines. Chaque sprint permet de produire une nouvelle version utilisable du produit.

Les cinq événements prescrits par Scrum sont :

1. **Sprint** : cycle de travail fixe pendant lequel l'équipe poursuit un Sprint Goal et produit un incrément conforme à la Definition of Done.
2. **Sprint Planning** : jusqu'à huit heures pour un sprint d'un mois, avec des durées réduites pour les sprints plus courts. L'équipe définit le Sprint Goal, sélectionne les éléments du Product Backlog et prépare le plan de travail.
3. **Daily Scrum** : réunion quotidienne de quinze minutes maximum réservée aux développeurs. Elle permet d'inspecter les progrès vers le Sprint Goal et d'adapter le plan du Sprint Backlog.
4. **Sprint Review** : à la fin du sprint, l'équipe présente les résultats aux parties prenantes. Ensemble, ils examinent l'incrément et adaptent le Product Backlog en tenant compte de nouvelles informations.
5. **Sprint Retrospective** : jusqu'à trois heures pour un sprint d'un mois. L'équipe inspecte ses relations de travail, ses outils, ses processus et ses résultats, puis choisit des améliorations à expérimenter pendant le sprint suivant.

Pour davantage de formats de rétrospective, voir [le chapitre consacré aux rétrospectives](retrospectives.html).

### Artefacts

Les trois artefacts Scrum rendent le travail visible et favorisent l'inspection et l'adaptation :

1. **Product Backlog** : liste évolutive des besoins nécessaires à l'amélioration du produit. Le Product Owner est responsable de sa gestion. Chaque élément est priorisé selon sa valeur, son urgence, ses risques et sa dépendance aux autres éléments.
   - Engagement associé : le **Product Goal**, qui décrit l'état futur recherché pour le produit.
2. **Sprint Backlog** : plan formé par le Sprint Goal, les éléments du Product Backlog sélectionnés pour le sprint et un plan d'action pour les réaliser.
   - Engagement associé : le **Sprint Goal**, qui donne une direction commune à l'équipe.
3. **Incrément** : somme de toutes les modifications terminées pendant le sprint. Pour être présenté, il doit être utilisable et respecter la **Definition of Done**.
   - Engagement associé : la **Definition of Done**, qui définit la qualité et l'état d'achèvement attendu.

Le **Burndown Chart** (« graphique d'avancement ») peut être utilisé pour visualiser le travail restant. Il ne fait pas partie des artefacts obligatoires de Scrum.

Pour la gestion du Product Backlog dans Git, voir [une vidéo sur YouTube](https://www.youtube.com/watch?v=zg6JmIyvpa0).

## Pratiques

### Planning Poker

Le Planning Poker est un jeu d'estimation permettant à une équipe d'évaluer collectivement la taille relative d'un besoin ou d'une tâche. Il est souvent utilisé pendant le Sprint Planning ou la préparation du Product Backlog.

- Chaque personne estime en secret, puis les estimations sont révélées simultanément.
- Les écarts provoquent des discussions sur les attentes, la complexité, les risques et les connaissances manquantes.
- Les valeurs représentent des **story points** : elles expriment une taille relative, pas une durée fixe.
- Les cartes peuvent suivre une séquence telle que 1, 2, 3, 5, 8, 13 ou 21, inspirée de la suite de Fibonacci.

L'objectif n'est pas d'obtenir une estimation « exacte », mais d'améliorer la compréhension commune et de faciliter les décisions de planification.

Voir [la page Wikipédia sur le Planning Poker](https://fr.wikipedia.org/wiki/Planning_poker).

## Exemple de sprint

Dans un projet de création d'un site web, une équipe pourrait avoir les éléments suivants :

| Élément | Exemple |
|---|---|
| Product Goal | Permettre aux visiteurs de trouver rapidement les informations sur les formations |
| Sprint Goal | Permettre à un visiteur de consulter les cours disponibles |
| Sprint Backlog | Récupérer les cours, concevoir la liste, créer les filtres et tester la navigation |
| Incrément | Une page de cours publiée et utilisable |
| Definition of Done | Code vérifié, contenu validé, responsive, accessible et déployé |

Cette situation montre comment Scrum relie les objectifs du produit, le travail du sprint et le résultat concret livré à la fin du cycle.

## Questions de révision

- Quels sont les trois rôles, ou plutôt les trois responsabilités, de Scrum ?
- Quelle différence existe entre le Product Backlog et le Sprint Backlog ?
- À quoi sert le Sprint Goal ?
- Pourquoi la Sprint Retrospective est-elle essentielle ?
- Que signifie une Definition of Done commune ?

## Ressources Scrum

- **The Scrum Guide** : [scrumguides.org](https://scrumguides.org/) - la source officielle écrite par Ken Schwaber et Jeff Sutherland, les co-créateurs de Scrum. Le guide est disponible en français sous licence Creative Commons Attribution-ShareAlike.
- **[The Scrum Checklist](https://www.crisp.se/scrum/checklist)** : une checklist utile pour aider à mettre en œuvre Scrum dans une équipe.
- **[EduScrum](https://eduscrum.nl/)** : des pistes pour adapter Scrum à un contexte éducatif.
