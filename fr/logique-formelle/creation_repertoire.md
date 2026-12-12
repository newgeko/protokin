**Oui, je vois une réelle nécessité à créer un répertoire&#x20;**`fr/logique-formelle/`**&#x20;dans Protokin.** Je pense même que c'est une évolution importante de la documentation, compte tenu de la place que prennent désormais l'inférence, la correction inférentielle et la justification discursive dans le projet.

J'ai rechargé les principaux documents concernés sur la branche `main` du dépôt `newgeko/protokin`, en vérifiant également les derniers commits.

Dépôt accessible

Branche main · 12 décembre 2026

Dernier commit identifié : `eb1abd490d3eb5fbebd33316dc5c59f3a4550201`.

## **1. Pourquoi ce répertoire devient nécessaire**

Il existe déjà plusieurs ressources qui justifient cette évolution.

J'ai notamment retrouvé :

- `fr/inference.md`
- `fr/inference-formelle.md`
- `fr/inference-materielle.md`
- `fr/la-portee-inferentielle.md`
- `fr/justification.md`
- `fr/raison.md`
- `fr/espace-des-raisons.md`
- `fr/logique-formelle-et-pratiques-inferentielles.md`

Cette dernière page, créée dans le dernier ensemble de commits, constitue déjà une première articulation entre apprentissage de la logique formelle et orientation inférentialiste de Protokin.

[Consulter la page existante](https://github.com/newgeko/protokin/blob/main/fr/logique-formelle-et-pratiques-inferentielles.md?utm_source=chatgpt.com).

Le problème est que nous avons actuellement deux besoins documentaires différents :

1. Comprendre et apprendre les systèmes de logique formelle.
2. Examiner philosophiquement ce que ces systèmes permettent d'établir, et ce qu'ils ne permettent pas d'établir concernant les pratiques inférentielles.

Ces deux besoins sont liés, mais ne doivent pas être confondus.

## **2. La place de la logique formelle dans Protokin**

Je proposerais de retenir cette distinction :

**Trois régimes d'analyse à articuler**

**1. Genèse cognitive d'une inférence**

Comment une inférence est-elle produite ? Quelles conditions biologiques, cognitives et perceptives rendent cette activité possible ?

**2. Correction inférentielle**

Qu'est-ce qui autorise une transition entre des contenus ? Quelles relations logiques, formelles ou matérielles sont en jeu ?

**3. Justification discursive**

Quelles raisons permettent de défendre une inférence ? Quels engagements, autorisations et critères sont reconnus dans une pratique discursive ?

La logique formelle intervient principalement dans le deuxième ensemble.

Elle fournit des instruments rigoureux pour examiner les relations de conséquence, les démonstrations et les propriétés des systèmes.

Mais elle ne détermine pas à elle seule les conditions dans lesquelles un raisonnement est recevable dans une pratique discursive.

C'est précisément là que le dialogue entre logique formelle et inférentialisme de Pittsburgh (Sellars, Brandom) devient intéressant pour Protokin.

## **3. Proposition d'organisation du répertoire**

Je conserverais ton parcours en neuf parties. Il constitue une progression pédagogique cohérente.

Je proposerais cependant de structurer le répertoire ainsi :

**fr/logique-formelle/**

**index.md**

Présentation

Présentation du domaine, de ses objectifs et de son articulation avec Protokin.

**parcours-de-formation.md**

Les neuf parties de ton programme pédagogique, les chapitres, les annexes et les références bibliographiques.

**langages-et-systemes.md**

Syntaxe, formalisation, logique propositionnelle, logique des prédicats et logique modale.

**semantique-et-interpretations.md**

Tables de vérité, interprétations, modèles, conséquence et validité.

**deduction-et-demonstration.md**

Déduction naturelle, règles, démonstrations, correction et complétude.

**philosophie-de-la-logique.md**

Nature de la validité, pluralisme logique, formalisation, conséquences et limites des systèmes.

Je ne créerais pas immédiatement toutes ces pages. Le répertoire pourrait commencer avec son `index.md` et son parcours de formation, puis se développer à mesure des lectures.

## **4. Comment intégrer ton programme en neuf parties**

Je conserverais intégralement sa progression :

| Partie | Domaine                        |
| ------ | ------------------------------ |
| I      | Notions fondamentales          |
| II     | Logique propositionnelle : TFL |
| III    | Tables de vérité               |
| IV     | Déduction naturelle pour TFL   |
| V      | Logique du premier ordre : FOL |
| VI     | Interprétations                |
| VII    | Déduction naturelle pour FOL   |
| VIII   | Logique modale                 |
| IX     | Métathéorie                    |

Il faut cependant ajouter une distinction pédagogique importante : apprendre à utiliser un système logique n'est pas encore apprendre à examiner philosophiquement ce système.

C'est pourquoi je conserverais trois niveaux dans le parcours :

- **Apprentissage technique** : savoir formaliser, calculer et démontrer.
- **Compréhension métalogique** : savoir examiner les propriétés et les limites du système.
- **Examen philosophique** : interroger les conditions de validité, de correction et de justification.

## **5. Ce que je modifierais dans l'organisation actuelle**

Je ne supprimerais surtout pas `fr/inference-formelle.md`.

Cette page a une fonction conceptuelle dans le corpus : elle traite de l'inférence formelle comme objet d'examen.

Le nouveau répertoire aurait une fonction différente : fournir les connaissances et les instruments permettant de mener cet examen.

Je ferais donc évoluer les renvois documentaires :

- `fr/logique-formelle-et-pratiques-inferentielles.md` deviendrait le point d'entrée philosophique vers le nouveau répertoire, ou serait déplacé et remanié en page d'index.
- `fr/inference-formelle.md` resterait une page conceptuelle autonome.
- `fr/tdm.md` présenterait le nouveau domaine documentaire.
- `_sidebar.md` proposerait une rubrique dédiée.

Il faudra également corriger une anomalie dans la page existante : la ligne qui présente la ressource de *forall x: Calgary Remix* contient actuellement une erreur de rédaction (`Rforall x: Calgary Remixessource`).

## **6. Ma recommandation**

Je considère que cette évolution répond à un besoin théorique réel.

Elle permettrait notamment de travailler une question qui traverse plusieurs de nos discussions :

**L'analyse d'un raisonnement ne se confond jamais avec le raisonnement lui-même.**

La formalisation est une reconstruction réglée d'une partie des relations inférentielles. Elle suppose un langage, des conventions, des règles et des critères de traduction. Elle permet ensuite d'établir certaines propriétés de cette reconstruction.

Mais il reste à examiner :

- ce qui a été conservé dans la formalisation ;
- ce qui a été écarté ;
- les conditions de validité du système retenu ;
- les rapports entre validité formelle et correction inférentielle ;
- les conditions discursives de justification et de transmission du raisonnement.

C'est un domaine particulièrement fécond pour Protokin.

**Je recommande donc de créer&#x20;**`fr/logique-formelle/`**, sans en faire une nouvelle composante de l'architecture fonctionnelle de l'enquête.** Ce sera un ensemble de ressources théoriques et techniques mobilisables dans les travaux d'examen, et non une nouvelle opération ou orientation.

La prochaine étape logique serait de rédiger `fr/logique-formelle/index.md`, puis de déplacer progressivement le contenu pédagogique existant vers ce répertoire, en préservant les distinctions conceptuelles déjà établies.&#x20;
