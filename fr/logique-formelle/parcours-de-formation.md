# Parcours de formation — Logique formelle

## Fonction

Cette page organise le travail d'apprentissage à partir de [*forall x: Calgary — An Introduction to Formal Logic*](<https://forallx.openlogicproject.org/>). Elle précise l'ordre de lecture, les compétences à acquérir, les exercices à effectuer et les points de vigilance propres à leur mobilisation dans Protokin.

Le parcours suit l'organisation de l'ouvrage. Il ne constitue pas un programme concurrent et ne remplace pas ses définitions, ses conventions symboliques, ses règles de preuve ou ses exercices. Il ajoute des repères pour rendre l'apprentissage progressif et pour distinguer les acquis techniques des questions philosophiques qu'ils permettent ensuite d'examiner.

La maîtrise des systèmes formels demande une pratique régulière. La lecture seule ne suffit pas : il faut apprendre à symboliser, construire des tables de vérité, produire des démonstrations, construire des interprétations et vérifier les résultats obtenus.

La progression proposée est cumulative au sens pédagogique : les compétences acquises dans les premières parties sont reprises dans les suivantes. Elle ne signifie pas que les pratiques inférentielles ordinaires ou les enquêtes de Protokin suivent elles-mêmes cet ordre.

---

## 1\. Principes de travail

### 1.1. Travailler avec l'ouvrage

Pour chaque chapitre :

1. Lire le chapitre en conservant les définitions et les conventions de l'ouvrage.
2. Refaire les exemples sans regarder immédiatement leur solution.
3. Effectuer les exercices proposés, en privilégiant d'abord ceux qui vérifient directement la compétence étudiée.
4. Reprendre les erreurs et identifier leur origine : compréhension d'un concept, symbolisation, application d'une règle, construction d'une interprétation ou simple erreur de notation.
5. Rédiger une courte synthèse avec ses propres exemples.
6. Ne passer à la suite que lorsque les opérations techniques centrales peuvent être reproduites sans dépendre constamment du corrigé.

Les solutions sélectionnées dans l'ouvrage servent à contrôler le travail, non à remplacer la résolution personnelle. Lorsque cela est possible, refaire un exercice après un délai permet de vérifier que la méthode a été comprise et pas seulement reconnue.

### 1.2. Tenir un cahier de logique

Pour chaque notion ou méthode, conserver quatre éléments :

- **Définition :** formulation précise de la notion dans le système étudié.
- **Procédure :** manière de réaliser le travail demandé.
- **Exemple :** cas résolu et vérifié.
- **Limite :** ce que la méthode permet d'établir et ce qu'elle ne permet pas d'établir.

Il est utile d'ajouter les erreurs rencontrées et leur correction. Une erreur récurrente peut signaler une confusion conceptuelle qu'une simple répétition d'exercices ne résoudra pas.

### 1.3. Séparer trois plans de travail

Le parcours distingue trois plans qui doivent être articulés sans être confondus :

- **Apprentissage technique :** savoir appliquer les règles et les méthodes d'un système formel.
- **Examen logique :** déterminer ce que ces règles et ces méthodes permettent d'établir à propos d'un argument.
- **Examen philosophique :** interroger les choix de formalisation, la portée de la validité, le statut des règles et les rapports entre systèmes formels et pratiques de raisonnement.

Une difficulté technique doit d'abord être résolue comme telle. Une question philosophique ne doit pas servir à contourner l'apprentissage effectif des règles. Inversement, la maîtrise technique ne règle pas automatiquement les questions philosophiques relatives à la logique.

### 1.4. Ne pas confondre les résultats

Au cours du parcours, il faudra maintenir les distinctions suivantes :

- une expression peut être syntaxiquement bien formée sans être vraie ;
- une formule peut être vraie dans une interprétation sans être démontrable dans le système étudié ;
- une démonstration peut être correctement construite selon les règles du système sans que les prémisses soient vraies ;
- un argument peut être formellement valide sans que ses prémisses soient établies ou pertinentes dans une situation ;
- une formalisation correcte au regard d'un langage peut ne pas conserver tous les engagements du raisonnement ordinaire qu'elle reconstruit.

Ces distinctions reprennent les problèmes exposés dans [Inférence formelle](<../inference-formelle.md>), [Inférence matérielle](<../inference-materielle.md>) et [Justification](<../justification.md>).

---

## 2\. Vue d'ensemble du parcours

L'ouvrage est organisé en neuf parties. Le tableau indique la fonction pédagogique de chacune et le résultat attendu avant de poursuivre.

| Partie | Chapitres | Travail principal | Acquis attendu |
| --- | ---: | --- | --- |
| I. Notions fondamentales | 1–3 | Arguments, validité, portée de la logique | Identifier prémisses et conclusion, comprendre ce que signifie la validité et reconnaître les limites de l'évaluation logique. |
| II. Logique propositionnelle (TFL) | 4–8 | Symbolisation, connecteurs, syntaxe, ambiguïté, usage et mention | Traduire des énoncés simples dans un langage propositionnel et reconnaître les formules bien formées. |
| III. Tables de vérité | 9–15 | Sémantique vérifonctionnelle | Évaluer des formules, tester la validité et construire des contre-exemples. |
| IV. Déduction naturelle pour TFL | 16–22 | Règles et démonstrations | Construire et vérifier des preuves propositionnelles. |
| V. Logique du premier ordre (FOL) | 23–29 | Prédicats, identité, quantificateurs et symbolisation | Formaliser des énoncés portant sur des individus, des propriétés et des relations. |
| VI. Interprétations | 30–35 | Sémantique de FOL | Construire et examiner des interprétations et déterminer la vérité de formules dans celles-ci. |
| VII. Déduction naturelle pour FOL | 36–41 | Preuves avec quantificateurs et identité | Construire des démonstrations dans le système de preuve du premier ordre. |
| VIII. Logique modale | 42–44 | Nécessité, possibilité, preuves et sémantique modales | Comprendre les premiers outils d'un système modal. |
| IX. Métathéorie | 45–48 | Formes normales, complétude fonctionnelle, équivalences, correction | Examiner certaines propriétés des systèmes formels eux-mêmes. |

Les numéros de chapitres renvoient à l'édition de *forall x: Calgary* indiquée dans [la présentation du répertoire](<index.md>). Les intitulés détaillés sont conservés dans cette page de référence.

---

## 3\. Déroulement des neuf parties

### Partie I — Notions fondamentales de logique

**Chapitres 1 à 3 :** *Arguments* ; *The scope of logic* ; *Other logical notions*.

Cette partie doit être étudiée avec attention : elle établit les distinctions qui orientent tout le travail ultérieur. Il ne s'agit pas encore de manipuler un langage symbolique, mais de comprendre ce que l'on évalue lorsqu'on examine un argument.

**Compétences à acquérir**

- distinguer les prémisses et la conclusion ;
- reconnaître qu'un texte argumentatif peut contenir des éléments qui ne jouent pas directement le rôle de prémisses ou de conclusion ;
- distinguer vérité des prémisses et validité de l'argument ;
- comprendre la notion de forme logique ;
- utiliser des contre-exemples pour mettre à l'épreuve une prétention à la validité ;
- reconnaître que toute relation pertinente entre des contenus n'est pas nécessairement une conséquence logique.

**Travail à effectuer**

Pour chaque argument étudié, isoler les prémisses et la conclusion, puis reformuler l'argument de manière à rendre explicite sa structure. Lorsque la validité est contestée, chercher un cas dans lequel les prémisses pourraient être vraies et la conclusion fausse.

**Point de vigilance pour Protokin**

La validité ne porte pas sur la qualité générale d'une description. Elle concerne la relation logique entre les prémisses et la conclusion. L'examen de la pertinence des prémisses, de leurs conditions d'application et de leur justification demeure distinct.

Cette première partie doit notamment permettre de comprendre pourquoi une forme valide ne suffit pas à établir qu'une conclusion décrit correctement une situation.

### Partie II — Logique propositionnelle vérifonctionnelle (TFL)

**Chapitres 4 à 8 :** *First steps to symbolization* ; *Connectives* ; *Sentences of TFL* ; *Ambiguity* ; *Use and mention*.

Cette partie introduit le premier langage formel du parcours. Les énoncés sont représentés à l'aide de lettres propositionnelles et de connecteurs dont les conditions d'emploi sont définies.

**Compétences à acquérir**

- distinguer les propositions atomiques des propositions complexes ;
- symboliser des énoncés en langage ordinaire ;
- maîtriser les connecteurs étudiés dans l'ouvrage ;
- déterminer la structure et la portée des connecteurs ;
- reconnaître les règles de formation des formules ;
- repérer les ambiguïtés qui affectent une symbolisation ;
- distinguer l'emploi d'une expression et la mention de cette expression.

**Travail à effectuer**

Construire un répertoire personnel d'exemples de symbolisation. Pour chaque exemple, conserver l'énoncé initial, la formule retenue et une explication des choix effectués. Lorsque plusieurs lectures sont possibles, formaliser séparément chacune d'elles plutôt que de masquer l'ambiguïté.

**Point de vigilance pour Protokin**

La symbolisation est une reconstruction réglée. Elle suppose de décider quelles distinctions du langage ordinaire sont pertinentes pour le problème traité et quelles différences seront laissées de côté. La formule obtenue ne doit donc pas être présentée comme la reproduction intégrale du raisonnement initial.

### Partie III — Tables de vérité

**Chapitres 9 à 15 :** *Characteristic truth tables* ; *Truth-functional connectives* ; *Complete truth tables* ; *Semantic concepts* ; *Limitations of TFL* ; *Truth table shortcuts* ; *Partial truth tables*.

Cette partie développe l'approche sémantique de TFL. Les tables de vérité permettent d'établir les conditions dans lesquelles une formule est vraie ou fausse et d'examiner certaines relations entre formules.

**Compétences à acquérir**

- construire les tables caractéristiques des connecteurs ;
- calculer la valeur de vérité d'une formule complexe ;
- distinguer les propriétés sémantiques étudiées dans le chapitre ;
- tester la validité d'un argument au moyen d'une table ;
- identifier un contre-exemple à une prétention de validité ;
- utiliser les méthodes abrégées et les tables partielles ;
- comprendre les limites expressives de TFL.

**Travail à effectuer**

Résoudre des exercices de difficulté croissante : d'abord des formules simples, puis des arguments comportant plusieurs prémisses et des formules plus complexes. Pour chaque argument, être capable d'expliquer pourquoi la table établit la validité ou fournit un contre-exemple.

**Point de vigilance pour Protokin**

Une table de vérité établit un résultat relativement à un langage et à une sémantique déterminés. Elle ne vérifie pas la vérité empirique des prémisses ni la pertinence de la formalisation choisie. Le contre-exemple est un instrument d'épreuve de la conséquence logique, non une réfutation automatique de toute la description initiale.

### Partie IV — Déduction naturelle pour TFL

**Chapitres 16 à 22 :** *The very idea of natural deduction* ; *Basic rules for TFL* ; *Constructing proofs* ; *Additional rules for TFL* ; *Proof-theoretic concepts* ; *Derived rules* ; *Soundness and completeness*.

Cette partie introduit un système de démonstration. La validité n'est plus examinée seulement par les tables de vérité : elle est également étudiée à travers les règles qui autorisent la construction d'une preuve.

**Compétences à acquérir**

- comprendre le principe de la déduction naturelle ;
- maîtriser les règles fondamentales d'introduction et d'élimination présentées dans l'ouvrage ;
- construire une dérivation à partir d'hypothèses ;
- comprendre le rôle des sous-démonstrations et de la décharge des hypothèses ;
- reconnaître les règles dérivées et leur rapport aux règles de base ;
- distinguer une preuve correcte d'une suite de formules qui ne respecte pas les règles ;
- comprendre le sens des résultats de correction et de complétude présentés dans cette partie.

**Travail à effectuer**

Pour chaque règle, produire plusieurs démonstrations courtes et expliquer le rôle de la règle dans chacune d'elles. Refaire les preuves en vérifiant systématiquement les hypothèses ouvertes, leur décharge et les justifications de chaque ligne.

**Point de vigilance pour Protokin**

Une preuve établit qu'une conclusion est dérivable à partir d'hypothèses dans un système donné. Elle ne garantit pas la vérité de ces hypothèses. Les propriétés du système doivent être distinguées de la justification des prémisses et du choix de représenter un raisonnement ordinaire dans ce système.

### Partie V — Logique du premier ordre (FOL)

**Chapitres 23 à 29 :** *Building blocks of FOL* ; *Sentences with one quantifier* ; *Multiple generality* ; *Identity* ; *Sentences of FOL* ; *Definite descriptions* ; *Ambiguity*.

La logique du premier ordre étend les moyens de représentation. Elle permet notamment de formaliser des énoncés portant sur des individus, des propriétés et des relations, et d'exprimer des généralisations à l'aide de quantificateurs.

**Compétences à acquérir**

- distinguer noms, prédicats, variables et quantificateurs ;
- symboliser des énoncés comportant un quantificateur ;
- maîtriser la portée des quantificateurs ;
- formaliser des énoncés comportant plusieurs quantifications ;
- comprendre l'usage du symbole d'identité ;
- reconnaître les difficultés liées aux descriptions définies ;
- analyser les ambiguïtés de portée et de formalisation.

**Travail à effectuer**

Construire une série d'exemples en commençant par des prédications simples, puis en introduisant progressivement les quantificateurs, les relations et l'identité. Pour chaque formule, indiquer quelles variables sont liées et quelle est la portée de chaque quantificateur.

**Point de vigilance pour Protokin**

La formalisation d'une catégorie ou d'une relation suppose de préciser ce que représentent les prédicats, les individus et les quantificateurs dans la reconstruction retenue. La notation ne décide pas à elle seule si la catégorie est pertinente, si le domaine est adéquat ou si les critères d'identification sont recevables.

### Partie VI — Interprétations

**Chapitres 30 à 35 :** *Extensionality* ; *Truth in FOL* ; *Semantic concepts* ; *Using interpretations* ; *Reasoning about interpretations* ; *Properties of relations*.

Cette partie développe la sémantique de FOL. Elle examine comment les expressions du langage sont interprétées et dans quelles conditions les formules sont satisfaites ou vraies dans une interprétation.

**Compétences à acquérir**

- comprendre le rôle d'un domaine d'interprétation ;
- interpréter les noms et les prédicats ;
- déterminer la vérité d'une formule dans une interprétation ;
- distinguer les propriétés sémantiques abordées dans l'ouvrage ;
- construire ou utiliser des interprétations pour tester des affirmations ;
- raisonner sur les interprétations ;
- examiner les propriétés formelles des relations.

**Travail à effectuer**

Construire de petites interprétations explicites et y évaluer des formules. Pour chaque exercice, indiquer le domaine choisi, l'interprétation des noms et des prédicats, puis justifier le résultat obtenu. Utiliser des interprétations différentes pour tester si une formule est vraie de manière générale ou seulement dans un cas particulier.

**Point de vigilance pour Protokin**

Une interprétation formelle attribue un domaine et des extensions aux expressions non logiques selon les conventions du système. Elle ne doit pas être confondue avec l'identification empirique d'un référent ni avec la validation d'une classification dans une pratique descriptive. Le choix du domaine et des prédicats constitue lui-même un choix de reconstruction.

### Partie VII — Déduction naturelle pour FOL

**Chapitres 36 à 41 :** *Basic rules for FOL* ; *Proofs with quantifiers* ; *Conversion of quantifiers* ; *Rules for identity* ; *Derived rules* ; *Proofs and semantics*.

Cette partie étend la déduction naturelle aux quantificateurs et à l'identité.

**Compétences à acquérir**

- appliquer les règles propres aux quantificateurs ;
- construire des preuves comportant des variables et des constantes ;
- respecter les conditions d'application des règles ;
- maîtriser les règles relatives à l'identité ;
- utiliser les règles dérivées présentées dans l'ouvrage ;
- comprendre les rapports établis entre preuves et sémantique.

**Travail à effectuer**

Reprendre les démonstrations en vérifiant particulièrement les conditions de généralisation et d'instanciation. Une preuve peut échouer non parce que sa stratégie générale est mauvaise, mais parce qu'une règle est appliquée dans des conditions qui ne sont pas satisfaites.

**Point de vigilance pour Protokin**

Les règles de quantification rendent explicites certaines conditions de généralité. Elles ne déterminent pas quelles généralisations sont pertinentes dans une enquête réelle, ni si le domaine choisi couvre adéquatement les cas concernés. Ces questions demandent un examen des catégories, des critères et des conditions d'application.

### Partie VIII — Logique modale

**Chapitres 42 à 44 :** *Introducing modal logic* ; *Natural deduction for ML* ; *Semantics for ML*.

Cette partie introduit les opérateurs modaux et les outils permettant d'examiner des propositions relatives à la nécessité et à la possibilité.

**Compétences à acquérir**

- comprendre la différence entre les opérateurs modaux et les connecteurs vérifonctionnels ;
- lire et formaliser des expressions modales dans le système étudié ;
- appliquer les règles de déduction naturelle présentées ;
- comprendre la sémantique modale exposée dans l'ouvrage ;
- distinguer les résultats qui dépendent du système modal retenu.

**Travail à effectuer**

Reprendre les exemples du manuel en identifiant précisément le système et les règles utilisés. Ne pas transposer automatiquement une règle de TFL ou de FOL à la logique modale.

**Point de vigilance pour Protokin**

Les notions ordinaires de possibilité et de nécessité interviennent dans des pratiques variées. Leur formalisation dans un système modal donné constitue une détermination technique particulière. Elle ne suffit pas à établir que ce système est le mieux adapté à toute question de possibilité, de contrainte ou de nécessité rencontrée dans une enquête.

### Partie IX — Métathéorie

**Chapitres 45 à 48 :** *Normal forms* ; *Functional completeness* ; *Proving equivalences* ; *Soundness*.

La dernière partie porte sur certaines propriétés des systèmes formels et des langages étudiés. Le travail change donc de niveau : il ne s'agit plus seulement d'utiliser un système, mais d'examiner des propriétés de ses expressions et de ses règles.

**Compétences à acquérir**

- reconnaître et construire les formes normales étudiées ;
- comprendre la complétude fonctionnelle ;
- démontrer des équivalences entre expressions ;
- comprendre le résultat de correction (*soundness*) et sa portée ;
- distinguer une démonstration menée dans un système et une démonstration portant sur ce système.

**Travail à effectuer**

Pour chaque résultat métathéorique, noter précisément : le langage concerné, le système de preuve, les hypothèses et la propriété établie. Reconstituer l'argument de démonstration plutôt que de mémoriser uniquement son énoncé.

**Point de vigilance pour Protokin**

La métathéorie permet d'examiner les propriétés d'un système formel déterminé. Elle ne transforme pas ces propriétés en justification générale de l'usage du système dans toutes les pratiques. Le choix d'un langage, d'une sémantique et d'un système de preuve peut lui-même devenir un objet d'examen.

---

## 4\. Points d'étape

Les points d'étape permettent de vérifier les acquis avant de poursuivre. Ils ne constituent pas des examens indépendants du parcours : ils servent à repérer les compétences qui restent fragiles.

### Point d'étape A — Après la partie I

Être capable de :

- reconstruire un argument en identifiant ses prémisses et sa conclusion ;
- expliquer la différence entre vérité des prémisses et validité ;
- donner un contre-exemple à un argument invalide ;
- expliquer pourquoi une conclusion plausible ne découle pas nécessairement des prémisses.

### Point d'étape B — Après les parties II et III

Être capable de :

- symboliser un argument simple en TFL ;
- reconnaître une formule bien formée ;
- construire une table de vérité complète ;
- déterminer si un argument est valide ;
- fournir un contre-exemple lorsque l'argument est invalide ;
- expliquer les limites de la représentation propositionnelle.

### Point d'étape C — Après la partie IV

Être capable de :

- construire une preuve en déduction naturelle pour TFL ;
- expliquer l'application de chaque règle ;
- contrôler les hypothèses et leur décharge ;
- distinguer dérivabilité et vérité des prémisses ;
- comprendre le rapport entre preuve et sémantique tel qu'il est présenté dans l'ouvrage.

### Point d'étape D — Après les parties V et VI

Être capable de :

- formaliser des énoncés simples en FOL ;
- traiter des quantificateurs et leur portée ;
- construire une interprétation ;
- évaluer une formule dans une interprétation ;
- expliquer pourquoi une interprétation constitue une détermination du domaine et des expressions non logiques.

### Point d'étape E — Après les parties VII à IX

Être capable de :

- construire des preuves en FOL ;
- appliquer correctement les règles relatives aux quantificateurs et à l'identité ;
- lire les bases du système modal étudié ;
- expliquer la fonction des résultats métathéoriques abordés ;
- distinguer les propriétés d'un système de la justification de son emploi.

---

## 5\. Exercices transversaux : reprendre les exemples de Protokin

Une fois les outils nécessaires acquis, il est utile de reprendre quelques exemples déjà présents dans le dépôt. Il ne s'agit pas de les transformer artificiellement en exercices de logique formelle, mais d'identifier les aspects qui peuvent effectivement être reconstruits dans un langage formel.

### 5.1. L'arbre incliné

À partir de l'exemple de l'arbre qui penche au-dessus d'une habitation :

- isoler les affirmations susceptibles de jouer le rôle de prémisses ;
- distinguer la conclusion « il faut évaluer le risque » de la conclusion « il faut abattre l'arbre » ;
- identifier les prémisses supplémentaires nécessaires pour soutenir chacune de ces conclusions ;
- déterminer quelles relations peuvent être formalisées et lesquelles dépendent du contenu des concepts ou de connaissances relatives à la situation.

L'exercice doit montrer qu'une validité formelle éventuelle ne suffit pas à justifier le choix de la conclusion ni les prémisses introduites pour la soutenir.

### 5.2. L'échantillon de cuivre

À partir de l'exemple « cet échantillon est en cuivre ; il conduit l'électricité » :

- expliciter la relation matérielle qui autorise la transition ;
- proposer une reconstruction formelle en rendant visible la prémisse générale éventuellement implicite ;
- distinguer la validité de cette reconstruction et la recevabilité de la prémisse générale ;
- examiner les conditions d'identification de l'échantillon et les conditions d'application de la caractérisation « en cuivre ».

Cet exercice permet de comprendre qu'une formalisation peut rendre une dépendance inférentielle explicite sans établir elle-même la vérité ou la pertinence de la prémisse ajoutée.

### 5.3. Une classification descriptive

Choisir une classification déjà discutée dans le dépôt, par exemple une classification d'objets ou de phénomènes :

- préciser le domaine retenu ;
- identifier les prédicats et les relations utilisés ;
- formaliser une ou deux affirmations générales ;
- examiner ce que les quantificateurs engagent ;
- comparer les conséquences de deux choix de domaine ou de prédicats.

L'objectif n'est pas de démontrer qu'une classification est correcte au moyen de la seule logique formelle. Il est de rendre explicites certaines conséquences du choix de ses catégories et de ses relations.

### 5.4. Bilan de chaque exercice

Pour chaque reconstruction, rédiger une note qui distingue :

1. le raisonnement ou la pratique descriptive de départ ;
2. les choix de formalisation ;
3. le résultat établi dans le système ;
4. les éléments du raisonnement initial qui n'ont pas été représentés ;
5. les questions qui demeurent ouvertes concernant les prémisses, les catégories, les critères ou la justification.

Cette note doit permettre de retrouver le rapport entre la reconstruction formelle et le problème descriptif initial.

---

## 6\. Articulation avec les pages de Protokin

Le parcours technique doit être relié aux pages conceptuelles existantes sans les remplacer.

- [Inférence](<../inference.md>) — Pour situer les transitions entre contenus et leurs engagements discursifs.
- [Inférence formelle](<../inference-formelle.md>) — Pour préciser la portée de la validité formelle.
- [Inférence matérielle](<../inference-materielle.md>) — Pour examiner les transitions dont la recevabilité dépend du contenu.
- [La portée inférentielle](<../la-portee-inferentielle.md>) — Pour examiner les conséquences et les engagements associés à un contenu.
- [Raison](<../raison.md>) — Pour distinguer une raison de ce qui explique causalement une prise de position.
- [Justification](<../justification.md>) — Pour examiner les raisons permettant de défendre une affirmation.
- [Espace des raisons](<../espace-des-raisons.md>) — Pour situer les pratiques de justification et de responsabilité discursive.
- [Architecture fonctionnelle de l'enquête](<../architecture-fonctionnelle-de-l-enquete.md>) — Pour situer la logique formelle parmi les ressources susceptibles d'être mobilisées.
- [Mobilisation de l'enquête](<../mobilisation-de-l-enquete.md>) — Pour examiner les choix situés par lesquels une ressource formelle peut être retenue, adaptée ou écartée.

La logique formelle n'ajoute pas une opération à l'architecture fonctionnelle de l'enquête. Elle fournit des ressources qui peuvent être mobilisées lorsqu'une difficulté porte sur la structure d'un argument, la conséquence logique, la formalisation ou les propriétés d'un système.

Le choix de mobiliser une méthode formelle dépend de la difficulté examinée. Il doit pouvoir être expliqué et ses limites doivent rester explicites. Une enquête peut avoir besoin d'une table de vérité, d'une démonstration ou d'une interprétation ; elle peut aussi avoir besoin d'une analyse matérielle ou d'un examen justificatif que ces outils ne remplacent pas.

---

## 7\. Prolongements philosophiques

Les questions philosophiques ne sont pas réservées à la fin de la formation. Elles peuvent être consignées au fil de l'apprentissage, puis reprises lorsque les outils techniques nécessaires sont maîtrisés.

Quelques questions doivent accompagner le parcours :

- Comment déterminer la forme logique d'un raisonnement exprimé en langage ordinaire ?
- Quelles transformations une formalisation impose-t-elle au contenu initial ?
- Une inférence matériellement recevable peut-elle être reconstruite dans un système formel sans perte de ses conditions d'application ?
- Comment justifier les règles d'un système logique ?
- Que signifie reconnaître une preuve comme correcte ?
- Quelles propriétés sont communes à plusieurs systèmes et lesquelles dépendent du système choisi ?
- Dans quelles conditions le recours à un système classique, modal ou autre est-il pertinent ?
- Comment distinguer la genèse cognitive d'une inférence, sa correction inférentielle et sa justification discursive ?

Ces questions ne doivent pas conduire à anticiper des réponses avant l'étude des systèmes concernés. Elles constituent des points de reprise pour l'examen philosophique.

La distinction directrice reste la suivante : **l'analyse d'un raisonnement ne se confond jamais avec le raisonnement lui-même**. La formalisation reconstruit certaines relations entre des contenus ; elle ne reproduit pas à elle seule les conditions causales de production du raisonnement, ses usages pratiques ni les engagements normatifs qui rendent ses conclusions discutables et justifiables.

---

## 8\. Ressources de travail

### Ouvrage principal

P. D. Magnus, Tim Button, Robert Trueman et Richard Zach, [*forall x: Calgary — An Introduction to Formal Logic*](<https://forallx.openlogicproject.org/html/>).

- [Lire l'ouvrage en HTML](<https://forallx.openlogicproject.org/html/>)
- [Consulter les éditions PDF et les informations éditoriales](<https://forallx.openlogicproject.org/>)
- [Consulter le dépôt source de l'ouvrage](<https://github.com/rzach/forallx-yyc/>)

### Exercices

- [Carnap](<https://carnap.io/>) — Environnement de travail pour la symbolisation et les exercices de logique formelle. Vérifier les conventions du cours ou du chapitre étudié avant de transposer une notation.
- Les exercices et les solutions sélectionnées de *forall x* — À utiliser en complément de la résolution personnelle, en respectant les conventions de l'édition suivie.

---

## Synthèse

Le parcours suit les neuf parties de *forall x: Calgary*, depuis l'analyse des arguments jusqu'à l'examen de propriétés métathéoriques. Il vise une maîtrise effective des langages, des méthodes sémantiques et des systèmes de démonstration étudiés.

Pour Protokin, cette formation a une fonction déterminée : rendre possible un examen rigoureux de certaines structures inférentielles et des reconstructions formelles qui les rendent explicites. Elle ne confond pas validité, vérité, correction matérielle et justification discursive.

La logique formelle est ainsi une ressource spécialisée de l'enquête. Sa mobilisation doit rester liée au problème examiné et à ce que ses méthodes permettent effectivement d'établir.
