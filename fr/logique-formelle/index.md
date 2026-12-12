# Logique formelle

## Fonction du répertoire

Ce répertoire rassemble les ressources nécessaires à l'apprentissage, à la pratique et à l'examen de la logique formelle.

Il prend pour support pédagogique principal l'ouvrage *[forall x: Calgary — An Introduction to Formal Logic](https://forallx.openlogicproject.org/)*, de P. D. Magnus, Tim Button, Robert Trueman et Richard Zach.

L'objectif est de construire progressivement une connaissance des langages formels, des systèmes de démonstration, des méthodes sémantiques et des propriétés métathéoriques qui permettent d'examiner la validité des raisonnements.

Ce parcours poursuit également un objectif propre à Protokin : comprendre les conditions dans lesquelles une formalisation permet de reconstruire, d'expliciter et d'examiner certaines relations inférentielles, sans assimiler cette reconstruction au raisonnement lui-même.

La logique formelle constitue ainsi une ressource théorique et technique mobilisable dans l'examen des pratiques descriptives. Elle ne constitue ni une méthode générale d'enquête ni une théorie exhaustive de l'inférence.

---

## 1. Pourquoi étudier la logique formelle dans Protokin ?

Les pratiques descriptives mobilisent continuellement des relations entre des contenus : une affirmation autorise une conclusion, une proposition en exclut une autre, une caractérisation implique certaines conséquences ou entre en contradiction avec d'autres affirmations.

Ces relations ne sont pas toutes de même nature.

Certaines peuvent être examinées à partir de la structure logique des propositions. D'autres dépendent du contenu des concepts, des conditions d'application des termes ou des pratiques dans lesquelles les affirmations sont employées.

L'étude de la logique formelle permet notamment de :

- distinguer la validité d'un raisonnement de la vérité de ses prémisses ;
- reconnaître les formes logiques des arguments ;
- formaliser des énoncés en respectant les règles d'un langage déterminé ;
- examiner les relations de conséquence logique ;
- construire et vérifier des démonstrations ;
- comparer les approches sémantiques et les approches déductives ;
- étudier les propriétés et les limites des systèmes formels ;
- déterminer ce qu'une formalisation permet effectivement d'établir.

Ces compétences sont nécessaires pour examiner rigoureusement certaines transitions inférentielles.

Elles ne suffisent cependant pas à déterminer si les prémisses sont appropriées à une situation, si les catégories mobilisées sont pertinentes ou si les conclusions sont justifiées dans une pratique discursive.

### 1.1. Validité formelle et correction inférentielle

La validité formelle concerne la relation logique entre des prémisses et une conclusion.

Dans un système classique, un argument est valide lorsque, dans toute interprétation admissible, la vérité de toutes ses prémisses garantit celle de sa conclusion.

Cette propriété ne garantit pas :

- la vérité effective des prémisses ;
- la pertinence des catégories employées ;
- l'adéquation des descriptions à la situation examinée ;
- la recevabilité de toutes les transitions matérielles ;
- la justification discursive des affirmations avancées.

Il faut donc distinguer la validité formelle, la correction inférentielle et la justification discursive.

Ces dimensions sont articulables, mais ne se substituent pas les unes aux autres.

### 1.2. Formaliser n'est pas simplement traduire

La formalisation consiste à reconstruire des expressions ou des raisonnements dans un langage régi par des règles explicites.

Cette reconstruction implique des choix : déterminer les unités pertinentes, distinguer le vocabulaire logique du vocabulaire non logique, identifier les connecteurs, préciser la portée des quantificateurs et retenir une représentation adaptée au problème examiné.

Une formalisation peut ainsi rendre visible une structure qui ne l'était pas dans l'expression ordinaire.

Elle peut également laisser de côté des éléments pragmatiques, contextuels ou matériels qui contribuent à la recevabilité du raisonnement initial.

L'analyse d'un raisonnement ne se confond donc jamais avec le raisonnement lui-même. Elle porte sur une reconstruction dont les choix et les limites doivent pouvoir être examinés.

---

## 2. Le parcours de référence : *forall x: Calgary*

*forall x: Calgary* constitue le support principal de ce répertoire.

L'ouvrage propose une introduction progressive à la logique formelle, depuis les notions fondamentales relatives aux arguments jusqu'à la métathéorie des systèmes étudiés.

Il organise l'apprentissage autour de neuf parties.

Les parties II à IV introduisent la logique propositionnelle vérifonctionnelle (TFL). Les parties V à VII développent la logique du premier ordre (FOL). La partie VIII introduit la logique modale et la partie IX aborde plusieurs questions de métathéorie.

Le parcours est présenté ci-dessous en conservant la numérotation et l'organisation de l'ouvrage.

### Partie I — Notions fondamentales de logique

*Key notions of logic*

Cette partie introduit les arguments, la validité et les principales notions logiques sans recourir encore à un langage formel.

1. **Les arguments** (*Arguments*) — Identifier les prémisses et les conclusions d'un argument.
2. **La portée de la logique** (*The scope of logic*) — Examiner la validité, la forme logique et les limites de l'évaluation logique.
3. **Autres notions logiques** (*Other logical notions*) — Introduire les notions nécessaires à l'étude des arguments et de leurs relations.

### Partie II — Logique propositionnelle vérifonctionnelle

*Truth-functional logic — TFL*

Cette partie introduit un langage formel dans lequel des énoncés complexes sont construits à partir d'énoncés atomiques et de connecteurs logiques.

4. **Premiers pas vers la symbolisation** (*First steps to symbolization*).
5. **Les connecteurs** (*Connectives*).
6. **Les énoncés de TFL** (*Sentences of TFL*).
7. **L'ambiguïté** (*Ambiguity*).
8. **Usage et mention** (*Use and mention*).

### Partie III — Tables de vérité

*Truth tables*

Cette partie développe l'approche sémantique de la logique propositionnelle à partir des conditions de vérité des énoncés.

9. **Tables de vérité caractéristiques** (*Characteristic truth tables*).
10. **Les connecteurs vérifonctionnels** (*Truth-functional connectives*).
11. **Tables de vérité complètes** (*Complete truth tables*).
12. **Concepts sémantiques** (*Semantic concepts*).
13. **Les limites de TFL** (*Limitations of TFL*).
14. **Raccourcis pour les tables de vérité** (*Truth table shortcuts*).
15. **Tables de vérité partielles** (*Partial truth tables*).

### Partie IV — Déduction naturelle pour TFL

*Natural deduction for TFL*

Cette partie introduit la théorie de la démonstration à travers un système de déduction naturelle.

16. **L'idée de la déduction naturelle** (*The very idea of natural deduction*).
17. **Règles fondamentales pour TFL** (*Basic rules for TFL*).
18. **Construire des preuves** (*Constructing proofs*).
19. **Règles supplémentaires pour TFL** (*Additional rules for TFL*).
20. **Concepts de théorie de la démonstration** (*Proof-theoretic concepts*).
21. **Règles dérivées** (*Derived rules*).
22. **Correction et complétude** (*Soundness and completeness*).

### Partie V — Logique du premier ordre

*First-order logic — FOL*

Cette partie étend le langage propositionnel en introduisant les noms, les prédicats, l'identité et les quantificateurs.

23. **Les éléments fondamentaux de FOL** (*Building blocks of FOL*).
24. **Les énoncés avec un quantificateur** (*Sentences with one quantifier*).
25. **Généralité multiple** (*Multiple generality*).
26. **L'identité** (*Identity*).
27. **Les énoncés de FOL** (*Sentences of FOL*).
28. **Descriptions définies** (*Definite descriptions*).
29. **L'ambiguïté** (*Ambiguity*).

### Partie VI — Interprétations

*Interpretations*

Cette partie examine la sémantique de la logique du premier ordre à partir des interprétations.

30. **L'extensionnalité** (*Extensionality*).
31. **La vérité en FOL** (*Truth in FOL*).
32. **Concepts sémantiques** (*Semantic concepts*).
33. **Utiliser les interprétations** (*Using interpretations*).
34. **Raisonner sur les interprétations** (*Reasoning about interpretations*).
35. **Propriétés des relations** (*Properties of relations*).

### Partie VII — Déduction naturelle pour FOL

*Natural deduction for FOL*

Cette partie étend les systèmes de démonstration aux quantificateurs et à l'identité.

36. **Règles fondamentales pour FOL** (*Basic rules for FOL*).
37. **Preuves avec quantificateurs** (*Proofs with quantifiers*).
38. **Conversion des quantificateurs** (*Conversion of quantifiers*).
39. **Règles pour l'identité** (*Rules for identity*).
40. **Règles dérivées** (*Derived rules*).
41. **Preuves et sémantique** (*Proofs and semantics*).

### Partie VIII — Logique modale

*Modal logic — ML*

Cette partie introduit les opérateurs modaux et les systèmes permettant d'examiner la nécessité et la possibilité.

42. **Introduction à la logique modale** (*Introducing modal logic*).
43. **Déduction naturelle pour ML** (*Natural deduction for ML*).
44. **Sémantique pour ML** (*Semantics for ML*).

### Partie IX — Métathéorie

*Metatheory*

Cette partie examine certaines propriétés des systèmes logiques étudiés, notamment les formes normales, la complétude fonctionnelle et la correction.

45. **Formes normales** (*Normal forms*).
46. **Complétude fonctionnelle** (*Functional completeness*).
47. **Démontrer des équivalences** (*Proving equivalences*).
48. **Correction** (*Soundness*).

### Annexes et glossaire

L'ouvrage comprend également trois annexes :

- **Annexe A :** Notation symbolique (*Symbolic notation*).
- **Annexe B :** Systèmes de preuve alternatifs (*Alternative proof systems*).
- **Annexe C :** Référence rapide (*Quick reference*).
- **Glossaire** (*Glossary*).

---

## 3. Les dimensions de l'étude logique

La progression de *forall x* permet de distinguer plusieurs dimensions complémentaires de l'étude de la logique.

### 3.1. Syntaxe et formalisation

La syntaxe détermine les expressions qui peuvent être construites dans un langage formel conformément à ses règles de formation.

Elle permet notamment d'examiner :

- les symboles et leur fonction ;
- les énoncés atomiques et complexes ;
- les règles de formation ;
- la portée des connecteurs ;
- la portée des quantificateurs ;
- les ambiguïtés de formalisation ;
- la distinction entre usage et mention.

La syntaxe permet de déterminer si une expression appartient au langage considéré. Elle ne détermine pas, à elle seule, sa vérité ou sa validité.

### 3.2. Sémantique et interprétation

La sémantique examine les conditions dans lesquelles les expressions d'un langage sont vraies ou fausses relativement à une interprétation.

Elle permet notamment d'étudier :

- les tables de vérité ;
- les interprétations ;
- les conditions de vérité ;
- la satisfaction ;
- la conséquence logique ;
- la compatibilité et l'incompatibilité ;
- les propriétés des relations.

Cette approche permet de déterminer certaines propriétés des arguments sans devoir construire explicitement une démonstration pour chacun d'eux.

### 3.3. Théorie de la démonstration

La théorie de la démonstration examine les règles qui autorisent les transformations d'expressions au sein d'un système formel.

Elle permet notamment d'étudier :

- les règles d'introduction et d'élimination ;
- les hypothèses et leur décharge ;
- les dérivations ;
- les règles dérivées ;
- les stratégies de démonstration ;
- les relations entre preuves et sémantique.

Une démonstration établit qu'une conclusion peut être obtenue à partir d'hypothèses conformément aux règles du système considéré.

### 3.4. Métathéorie

La métathéorie porte sur les propriétés des langages et des systèmes de démonstration eux-mêmes.

Elle permet notamment d'examiner :

- la correction d'un système ;
- sa complétude ;
- les formes normales ;
- l'équivalence de certaines expressions ;
- la complétude fonctionnelle ;
- les relations entre les méthodes sémantiques et déductives.

Il faut distinguer les propriétés établies à l'intérieur d'un système de celles qui portent sur le système lui-même.

---

## 4. Articulation avec les ressources de Protokin

Le répertoire de logique formelle ne remplace pas les pages conceptuelles déjà présentes dans Protokin.

Il leur apporte des ressources techniques et théoriques complémentaires.

Les pages suivantes conservent leurs fonctions propres :

### Inférence et validité

- [Inférence](../inference.md) — Examiner les transitions entre contenus dans les pratiques discursives.
- [Inférence formelle](../inference-formelle.md) — Définir la validité formelle et préciser la portée de son examen.
- [Inférence matérielle](../inference-materielle.md) — Examiner les transitions dont la recevabilité dépend du contenu conceptuel.
- [La portée inférentielle](../la-portee-inferentielle.md) — Examiner les conséquences et les engagements associés aux contenus.

### Raisons et justification

- [Raison](../raison.md) — Examiner le rôle des raisons dans les pratiques discursives.
- [Justification](../justification.md) — Examiner les conditions dans lesquelles des affirmations peuvent être défendues.
- [Espace des raisons](../espace-des-raisons.md) — Situer les pratiques de justification et de responsabilité discursive.

### Organisation et mobilisation de l'enquête

- [Architecture fonctionnelle de l'enquête](../architecture-fonctionnelle-de-l-enquete.md) — Présenter les ressources et les fonctions susceptibles d'être mobilisées dans l'examen.
- [Mobilisation de l'enquête](../mobilisation-de-l-enquete.md) — Examiner la sélection, l'association et la transformation située des ressources.

Ces pages ne sont pas des chapitres supplémentaires du manuel de logique. Elles permettent d'examiner les rapports entre les systèmes formels et les pratiques inférentielles auxquelles ils peuvent contribuer.

---

## 5. Questions philosophiques associées à l'apprentissage

L'apprentissage de la logique formelle soulève des questions qui dépassent la seule maîtrise technique des systèmes.

Elles constituent un second axe de travail pour Protokin.

### 5.1. Forme logique et reconstruction

Comment déterminer la forme logique d'un raisonnement exprimé en langage ordinaire ?

Quels éléments sont conservés dans la formalisation ? Quels éléments sont laissés de côté ?

La formalisation est-elle une traduction, une reconstruction ou une idéalisation réglée du raisonnement ?

### 5.2. Validité et correction

Qu'établit exactement la validité d'un argument ?

Une inférence matériellement recevable doit-elle nécessairement pouvoir être reconstruite sous une forme déductive ?

Quelles conditions sont nécessaires pour qu'une reconstruction formelle conserve les engagements du raisonnement initial ?

### 5.3. Règles et justification

Comment justifier les règles d'un système logique ?

La correction d'une démonstration dépend-elle uniquement de l'application des règles formelles ou également de pratiques de reconnaissance et de justification ?

Comment distinguer la conformité à un système de la recevabilité de ce système dans une pratique discursive ?

### 5.4. Pluralisme logique

Les différents systèmes logiques répondent-ils aux mêmes questions ?

Quelles conséquences découlent du choix d'un système classique, modal ou non classique ?

Dans quelles conditions plusieurs systèmes peuvent-ils être pertinents pour examiner des raisonnements différents ?

### 5.5. Analyse d'un raisonnement et raisonnement lui-même

L'explicitation d'une inférence ne reproduit pas nécessairement toutes les conditions de sa production et de sa recevabilité.

L'analyse logique reconstruit certaines relations entre des contenus. Elle ne doit pas être confondue avec la genèse cognitive du raisonnement, son usage dans une pratique ou sa justification discursive.

Cette distinction constitue un point de vigilance permanent dans l'utilisation de la logique formelle au sein de Protokin.

---

## 6. Principes de travail

Le parcours suit plusieurs exigences.

**1. Distinguer apprentissage et examen philosophique.**

La maîtrise d'un système formel ne suppose pas l'adhésion à une philosophie particulière de la logique. Inversement, une réflexion philosophique sur la validité ne dispense pas de connaître les systèmes auxquels elle se rapporte.

**2. Conserver les définitions et les règles propres à chaque système.**

Une propriété démontrée dans un système ne doit pas être généralisée sans examen à tous les systèmes logiques.

**3. Distinguer syntaxe, sémantique et démonstration.**

Une expression bien formée, une proposition vraie dans une interprétation et une formule démontrable sont des caractérisations différentes.

**4. Ne pas confondre validité et vérité.**

La validité concerne la relation entre les prémisses et la conclusion. La vérité concerne les propositions et leurs conditions d'évaluation.

**5. Ne pas confondre validité formelle et justification discursive.**

Une démonstration valide ne suffit pas à justifier toutes les prémisses, les choix de formalisation ou les conditions d'application du raisonnement.

**6. Examiner les choix de formalisation.**

Toute reconstruction doit permettre de retrouver les conventions et les décisions qui ont déterminé la représentation retenue.

**7. Maintenir la possibilité de révision.**

Les systèmes, les formalismes et leurs usages peuvent eux-mêmes devenir objets d'examen.

---

## 7. Organisation documentaire du répertoire

Le répertoire est destiné à se développer progressivement autour des ressources suivantes.

| Fichier | Fonction |
|---|---|
| `index.md` | Présentation du domaine, du parcours et de son articulation avec Protokin. |
| `parcours-de-formation.md` | Organisation pédagogique des lectures et des exercices de *forall x*. |
| `notions-fondamentales.md` | Arguments, validité, conséquence et portée de la logique. |
| `logique-propositionnelle.md` | Syntaxe et formalisation de TFL. |
| `tables-de-verite.md` | Méthodes sémantiques pour TFL. |
| `deduction-naturelle-tfl.md` | Systèmes de preuve pour la logique propositionnelle. |
| `logique-du-premier-ordre.md` | Syntaxe et formalisation de FOL. |
| `interpretations.md` | Sémantique et interprétations de FOL. |
| `deduction-naturelle-fol.md` | Systèmes de preuve pour la logique du premier ordre. |
| `logique-modale.md` | Introduction à la logique modale. |
| `metatheorie.md` | Propriétés et examen des systèmes formels. |
| `philosophie-de-la-logique.md` | Questions philosophiques relatives à la formalisation, à la validité et aux systèmes logiques. |

Cette liste constitue une organisation documentaire envisagée. Elle ne signifie pas que les fichiers sont déjà créés ni que chaque chapitre du manuel doit nécessairement donner lieu à une page autonome.

Les développements pourront être regroupés lorsque leur séparation n'apporte pas de gain pédagogique ou conceptuel.

---

## 8. Ressources pédagogiques et bibliographiques

### Ouvrage principal

**P. D. Magnus, Tim Button, Robert Trueman et Richard Zach, *forall x: Calgary — An Introduction to Formal Logic*.**

- [Version HTML de l'ouvrage](https://forallx.openlogicproject.org/html/)
- [Site officiel et versions PDF](https://forallx.openlogicproject.org/)
- [Projet source sur GitHub](https://github.com/rzach/forallx-yyc/)

La version de référence consultée est la révision Fall 2025, mise à jour le 22 octobre 2026.

L'ouvrage est distribué sous licence Creative Commons Attribution 4.0 International (CC BY 4.0). Toute reprise ou adaptation de son contenu doit respecter les conditions de cette licence.

### Exercices et environnement de travail

- [Carnap](https://carnap.io/) — Environnement permettant notamment de travailler la symbolisation, les tables de vérité et les démonstrations formelles.

### Prolongements possibles

Les lectures complémentaires pourront être introduites progressivement, notamment autour de la philosophie de la logique, de la métalogique, de l'inférentialisme et du pluralisme logique.

Elles ne doivent pas être confondues avec le parcours technique de référence.

---

## Synthèse

La logique formelle fournit des langages, des règles et des méthodes permettant d'examiner rigoureusement certaines relations entre des propositions.

L'étude de *forall x: Calgary* donne les moyens de comprendre et de pratiquer plusieurs systèmes fondamentaux : logique propositionnelle, logique du premier ordre, logique modale, sémantique, déduction naturelle et métathéorie.

Dans Protokin, ces connaissances ont une fonction déterminée : permettre l'examen des reconstructions formelles et des relations de conséquence qu'elles rendent explicites.

Elles ne constituent pas une théorie générale de l'inférence. La genèse cognitive d'une inférence, sa correction inférentielle et sa justification discursive relèvent de régimes d'analyse distincts, dont l'articulation doit être examinée plutôt que présupposée.

**La logique formelle permet d'établir ce qui découle de certaines prémisses dans un système déterminé. Elle ne décide pas à elle seule de la pertinence des prémisses, de l'adéquation des descriptions ni de la recevabilité discursive des conclusions.**

C'est dans cette distinction, et dans les possibilités d'articulation qu'elle ouvre, que se situe sa place dans Protokin.
