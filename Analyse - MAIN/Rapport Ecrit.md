# Rapport d’analyse et conception

---

## 1. Introduction

### 1.1 Contexte du projet

Le projet **Lymen Studio** s'inscrit dans le cadre d'une Situation d'Apprentissage et d'Évaluation (SAE) visant à concevoir et développer une plateforme e-commerce complète dédiée à la vente de services numériques. Ce projet répond à un besoin croissant du marché digital où les entreprises et les particuliers recherchent des prestations professionnelles dans le domaine du numérique.

#### **Présentation de Lymen Studio**

Lymen Studio est une plateforme de vente en ligne spécialisée dans les services numériques, proposant une gamme variée de prestations destinées aux professionnels et aux particuliers souhaitant développer leur présence digitale. Le site met en relation des clients avec des prestataires qualifiés capables de réaliser des missions dans différents domaines créatifs et techniques.

#### **Services proposés**

La plateforme Lymen Studio couvre quatre grandes catégories de services numériques :

**1. Graphisme**  
Création d'identités visuelles, conception de logos, réalisation de supports graphiques (affiches, flyers, bannières), design d'infographies, retouche photo professionnelle et création de chartes graphiques complètes.

**2. Développement Web**  
Conception et développement de sites web sur mesure (sites vitrines, sites institutionnels, applications web), intégration de solutions e-commerce, développement d'applications web responsive, maintenance et optimisation de sites existants.

**3. Web Design**  
Conception d'interfaces utilisateur (UI Design), création d'expériences utilisateur optimales (UX Design), prototypage et maquettage de sites web, conception responsive adaptée à tous les supports (desktop, tablette, mobile), design de landing pages et pages d'atterrissage.

**4. Marketing Digital**  
Gestion de campagnes publicitaires en ligne (Google Ads, Facebook Ads), stratégies de référencement naturel (SEO) et payant (SEA), animation de réseaux sociaux (community management), création de contenu marketing (copywriting, newsletters), analyse de performances et reporting.

#### **Problématique et enjeux**

Le marché des services numériques connaît une croissance exponentielle, mais souffre d'un manque de plateformes structurées permettant aux clients de trouver facilement des prestataires de confiance. Les enjeux du projet Lymen Studio sont multiples :

- **Faciliter l'accès aux services numériques** : offrir une interface simple et intuitive permettant aux clients de découvrir et commander des prestations adaptées à leurs besoins
- **Garantir la qualité des services** : mettre en place un système de validation et de suivi des prestations
- **Sécuriser les transactions** : assurer la protection des paiements et des données personnelles
- **Assurer un suivi client** : proposer un système de support réactif et un suivi des commandes transparent

#### **Positionnement sur le marché**

Lymen Studio se positionne comme une plateforme généraliste dans l'univers des services numériques, en proposant une expérience utilisateur soignée et un catalogue structuré. Contrairement aux plateformes de freelancing généralistes, Lymen Studio se concentre exclusivement sur les métiers du digital, permettant ainsi une spécialisation et une expertise accrue.

#### **Public cible**

La plateforme s'adresse à deux types de publics principaux :

**Clients professionnels** : TPE, PME, associations et entrepreneurs individuels ayant besoin de services numériques pour développer leur activité (création de site web, campagnes marketing, supports de communication).

**Clients particuliers** : individus souhaitant créer leur présence en ligne (portfolio, blog personnel, site vitrine) ou bénéficier de prestations créatives pour des projets personnels (création de logo pour une association, support graphique pour un événement).

---

### 1.2 Objectifs du rapport

Ce rapport d'analyse et de conception constitue un livrable majeur dans le cadre du projet Lymen Studio. Il documente l'ensemble de la démarche méthodologique suivie durant la phase d'analyse et présente les résultats obtenus sous forme de modèles UML structurés.

#### **Finalité du document**

L'objectif principal de ce rapport est de **produire une analyse exhaustive des besoins clients et des exigences fonctionnelles** du projet Lymen Studio, en s'appuyant sur une démarche d'ingénierie des exigences rigoureuse et sur des techniques de modélisation éprouvées.

Ce document a pour vocation de :
- Formaliser la compréhension du système à développer
- Servir de référentiel pour les phases ultérieures (conception détaillée et développement)
- Assurer la traçabilité entre les besoins exprimés et les fonctionnalités modélisées
- Faciliter la communication entre les différentes parties prenantes du projet

#### **Objectifs spécifiques**

Ce rapport vise plusieurs objectifs complémentaires :

**1. Recueillir et formaliser les exigences**  
Documenter de manière structurée l'ensemble des exigences fonctionnelles et non fonctionnelles du système, en distinguant clairement ce qui relève du périmètre du projet et ce qui en est exclu.

**2. Modéliser les interactions système-acteurs**  
Identifier les différents acteurs du système (clients, administrateurs, support) et modéliser leurs interactions avec la plateforme à travers un diagramme de cas d'utilisation complet.

**3. Détailler les processus métier**  
Décrire précisément les scénarios d'utilisation principaux via des diagrammes d'activités UML, couvrant aussi bien les flux nominaux que les cas d'erreur et les scénarios alternatifs.

**4. Concevoir le modèle structurel**  
Élaborer un diagramme de classes d'analyse permettant d'identifier les entités métier du système, leurs attributs, leurs méthodes et leurs relations, constituant ainsi la base de la future architecture logicielle.

**5. Documenter la démarche méthodologique**  
Expliciter les méthodes d'analyse employées, la répartition des rôles au sein de l'équipe, les outils utilisés et le planning suivi, afin d'assurer la reproductibilité de la démarche et de capitaliser sur les apprentissages.

**6. Assurer la cohérence globale**  
Vérifier la cohérence entre les différents niveaux de modélisation (cas d'utilisation, activités, classes) et garantir que tous les aspects fonctionnels du système sont correctement couverts.

#### **Structure du rapport**

Le rapport est organisé en huit sections principales :

1. **Introduction** : présentation du contexte, des objectifs et de l'équipe
2. **Recueil des exigences** : méthodologie employée pour collecter et formaliser les besoins
3. **Diagramme de cas d'utilisation** : modélisation des interactions entre acteurs et système
4. **Scénarios via diagrammes d'activités** : détail des processus métier principaux
5. **Diagramme de classes d'analyse** : modélisation structurelle du système
6. **Phase d'analyse et méthodologie** : description de la démarche suivie et de l'organisation du travail
7. **Conclusion** : synthèse des résultats, retours d'expérience et perspectives
8. **Annexes** : ressources complémentaires et références

---

#### Présentation rapide de l’équipe et de l’organisation du travail  
Nous sommes une équipe composée de 5 personnes :
- Swann Patissier
- Loucas Lebeaupin
- Simon Bertaux
- Max Poëdras
- Titouan Jego

#### **Organisation du travail**

La réalisation du projet s'est organisée selon un découpage en phases successives, chacune mobilisant l'équipe selon des intensités variables en fonction des compétences requises.

**Phase 1 : Choix de la thématique du site (5 jours)**  
Mobilisation de l'équipe complète pour décider ce que notre site proposerait aux utilisateurs. 

**Phase 2 : Analyse et modélisation (14 jours)**  
Concentration des efforts sur Swann (75% du travail analytique), avec support de Loucas (5%) et Simon (20%). Max et Titouan ont été sollicités ponctuellement pour des validations techniques spécifiques.

**Phase 3 : Conception détaillée (planifiée, non couverte par ce rapport)**  
Mobilisation de l'équipe complète avec une répartition plus équilibrée : Swann et Max sur l'architecture backend, Titouan et Loucas sur les interfaces utilisateur, Simon sur les aspects sécurité.

**Phase 4 : Développement et tests (planifiée, non couverte par ce rapport)**  
Travail en binômes : Max et Swann pour le backend, Titouan et Loucas pour le frontend, Simon en transverse sur la sécurité et les tests.

#### **Outils et méthodes de collaboration**

Pour faciliter le travail en équipe, plusieurs outils et pratiques ont été adoptés :

- **Git et GitHub** : versionnement de tous les documents et du code source
- **Discord** : réseau social privilégié pour les échanges quotidiens
- **Markdown** : format de documentation facilitant la collaboration et le versionnement
- **PlantUML et Draw.io** : outils de modélisation UML
- **Réunions hebdomadaires** : points d'avancement collectifs pour synchroniser l'équipe
- **Revues de pairs** : validation croisée des livrables avant leur finalisation

Cette organisation collaborative a permis de maintenir une vision partagée du projet tout au long de son avancement et de garantir la qualité des livrables produits.

#### **Valeurs et principes de travail**

L'équipe s'est engagée à respecter plusieurs principes fondamentaux durant la réalisation du projet :

- **Rigueur méthodologique** : application stricte des techniques d'ingénierie des exigences et de modélisation UML
- **Transparence** : documentation systématique des décisions et partage continu de l'information
- **Qualité** : revue systématique des livrables et acceptation d'itérations pour amélioration
- **Responsabilité** : engagement de chaque membre sur les tâches qui lui sont confiées
- **Entraide** : soutien mutuel et partage de connaissances au sein de l'équipe


---


## 2. Recueil des exigences

### 2.1 Méthode employée pour le recueil des besoins

Le recueil des exigences constitue une phase cruciale dans le développement d'un site e-commerce, car elle permet de définir précisément les attentes et besoins du client avant d'entamer toute activité de conception ou de développement. Pour le projet Lymen Studio, nous avons adopté une approche combinant plusieurs techniques complémentaires afin de garantir une compréhension exhaustive et partagée du périmètre fonctionnel.

#### **Approche méthodologique globale**

Notre démarche de recueil des exigences s'est structurée autour d'une **méthode mixte** combinant :
- Des techniques d'observation et d'analyse de l'existant (analyse concurrentielle)
- Des techniques collaboratives (réunions)

Cette approche hybride nous a permis de croiser plusieurs sources d'information et de valider progressivement notre compréhension des besoins.

#### **Techniques d'élicitation employées**

**1. Analyse concurrentielle (benchmarking)**

Pour enrichir notre compréhension des attentes implicites et identifier les standards du marché, nous avons réalisé une analyse de sites e-commerce similaires spécialisés dans la vente de services numériques. Cette étude comparative a porté sur :
- Les fonctionnalités proposées (gestion du panier, processus de commande, interface d'administration)
- L'expérience utilisateur (navigation, ergonomie, clarté des informations)
- Les mécanismes de paiement et de sécurisation des transactions
- Les systèmes de support client intégrés

Cette analyse nous a permis d'identifier les **fonctionnalités standards** attendues sur ce type de plateforme et de proposer des améliorations par rapport à l'existant.

**2. Réunions en équipe**

Des réunions ont été organisées au sein de l'équipe projet afin de :
- Générer des idées de fonctionnalités complémentaires
- Anticiper les cas d'usage complexes ou atypiques
- Identifier les risques fonctionnels et techniques
- Proposer des solutions innovantes pour se démarquer de la concurrence

Ces sessions collaboratives ont favorisé l'émergence d'idées propres à notre équipe au lieu de simplement copier le design d'un autre site.

#### **Classification et priorisation des exigences**

Pour structurer les exigences recueillies, nous avons appliqué la **méthode MoSCoW**, qui permet de classer chaque exigence selon son niveau de priorité :

- **Must have (Indispensable)** : fonctionnalités critiques sans lesquelles le système ne peut fonctionner (authentification, gestion du panier, passage de commande, administration du catalogue)
- **Should have (Important)** : fonctionnalités fortement souhaitées mais non bloquantes pour la première version (système de tickets support, statistiques administrateur, gestion des avis clients)
- **Could have (Souhaitable)** : fonctionnalités à valeur ajoutée modérée, implémentables si le temps le permet (système de recommandations, programme de fidélité)
- **Won't have (Hors périmètre)** : fonctionnalités volontairement exclues de la version actuelle, reportées à des évolutions futures (intégration d'un blog, système de chat en temps réel)

Cette priorisation a permis de concentrer les efforts d'analyse et de développement sur les fonctionnalités essentielles tout en gardant une vision claire des évolutions possibles.

---

### 2.2 Répartition des rôles entre les membres de l'équipe

Le recueil des exigences a mobilisé l'ensemble de l'équipe projet, avec une répartition claire des responsabilités permettant de capitaliser sur les compétences de chacun.

#### **Structure de l'équipe pour la phase de recueil**

L'équipe de cinq personnes s'est organisée autour des rôles suivants :

**Swann Patissier – Responsable du recueil et de la formalisation**
- Coordination de l'ensemble de la phase de recueil des exigences
- Consolidation et structuration de l'ensemble des exigences recueillies
- Gestion de la traçabilité et du versionnement des exigences

**Loucas Lebeaupin – Support à l'élicitation et validation**
- Relecture critique des exigences formalisées
- Identification des incohérences ou ambiguïtés dans les exigences
- Contribution à la priorisation des fonctionnalités (méthode MoSCoW)

**Simon Bertaux – Analyse concurrentielle et benchmark**
- Réalisation de l'étude comparative des sites e-commerce concurrents
- Identification des standards du marché et des bonnes pratiques
- Synthèse des fonctionnalités observées sur les plateformes similaires
- Proposition de fonctionnalités différenciantes
- Contribution à la définition des exigences ergonomiques

**Max Poedras – Analyse technique et faisabilité**
- Évaluation de la faisabilité technique des exigences exprimées
- Identification des contraintes technologiques
- Estimation préliminaire de la complexité de développement pour chaque exigence
- Formulation des exigences techniques (architecture, performance, sécurité)
- Validation de la cohérence des exigences avec la stack technique envisagée

**Titouan Jego – Perspective utilisateur et ergonomie**
- Analyse de l'expérience utilisateur attendue
- Contribution à la définition des exigences ergonomiques et d'accessibilité
- Identification des parcours utilisateur critiques
- Proposition d'améliorations en termes d'interface et d'interaction
- Veille sur les tendances UI/UX pour les sites e-commerce

#### **Modalités de collaboration**

Pour assurer une coordination efficace durant cette phase, plusieurs mécanismes ont été mis en place :

**Réunions hebdomadaires de synchronisation**  
Chaque semaine, l'équipe se réunissait une demi-journée à l'IUT pour partager les avancées, confronter les informations recueillies et prendre collectivement les décisions sur les exigences ambiguës.

**Sessions de travail en binôme**  
Pour les tâches critiques, des binômes ont été constitués pour garantir une double lecture et limiter les risques d'incompréhension.

**Revues croisées**  
Chaque livrable produit a fait l'objet d'une revue par au moins deux autres membres de l'équipe avant validation.

**Espace de documentation partagé**  
Un dépôt Git commun a été utilisé pour centraliser tous les documents de recueil (comptes-rendus, grilles d'analyse, matrices de priorisation), permettant à chacun de suivre l'évolution du travail en temps réel.

Cette organisation collaborative a permis de croiser les perspectives (métier, technique, utilisateur) et d'aboutir à un recueil d'exigences robuste et partagé par l'ensemble de l'équipe.

---

### 2.3 Outils et documents utilisés

Pour mener à bien la phase de recueil des exigences, l'équipe a utilisé un ensemble d'outils et de documents structurés, permettant de capitaliser les informations et de maintenir la traçabilité.

#### **Outils de travail collaboratif**

**Git et GitHub**  
Le versionnement de tous les documents de recueil a été assuré via Git, avec un dépôt GitHub dédié au projet. Cette approche a permis :
- De suivre l'historique des modifications des documents
- De travailler en parallèle sans risque de conflit
- De revenir à des versions antérieures en cas de besoin
- D'assurer la sauvegarde sécurisée de l'ensemble des livrables

**Discord**  
Discord a été utilisé pour les échanges informels et les questions rapides entre membres de l'équipe. Un groupe constitué de tous les membres de notre équipe aété créé, où nous partagions nos avancées personnelles, et qui nous permettait de faire des réunions à distance lorsqu'il n'était pas possible de se voir, par exemple durant les vacances.

---

## 3. Diagramme de cas d'utilisation

### 3.1 Description des acteurs
Le système de site e-commerce fait intervenir trois acteurs principaux :
- **Client**
- **Administrateur**
- **Support**

---

### Rôle et responsabilités de chaque acteur

#### **Client**
Le client représente un utilisateur du site e-commerce souhaitant consulter les produits et effectuer des achats.

Ses responsabilités principales sont :
- naviguer sur le site et consulter son contenu ;
- gérer son panier d'achat ;
- gérer ses commandes (passer, consulter ou suivre une commande) ;
- gérer son compte personnel ;
- contacter le support en cas de besoin.

Certaines actions sensibles nécessitent une authentification préalable du client.

---

#### **Administrateur**
L'administrateur représente un utilisateur disposant de droits étendus pour gérer le contenu et le bon fonctionnement du site.

Ses responsabilités principales sont :
- gérer les produits proposés sur le site ;
- gérer les comptes clients ;
- consulter les statistiques liées à l'activité du site ;
- gérer son propre compte administrateur.

Toutes les actions de l'administrateur nécessitent une authentification.

---

#### **Support**
Le support représente un membre de l'équipe d'assistance chargé de répondre aux demandes des clients et de gérer certaines situations exceptionnelles.

Ses responsabilités principales sont :
- traiter les tickets de support créés par les clients ;
- gérer et mettre à jour le statut des commandes en cas de problème ;
- gérer son propre compte support.

Toutes les actions du support nécessitent une authentification.

### 3.2 Cas d'utilisation principaux
Les cas d'utilisation présentés ci-dessous décrivent les fonctionnalités globales offertes par le système, du point de vue des acteurs.

---

### Cas d'utilisation 1 : Consulter le site

- **Acteur principal** : Client  
- **Description** :  
  Ce cas d'utilisation permet au client de naviguer librement sur le site afin de consulter les informations disponibles, notamment les produits et les différentes pages publiques.
- **Objectif** :  
  Permettre au client de découvrir le contenu du site sans authentification.
- **Préconditions** :  
  Aucune.
- **Postconditions** :  
  Le client a consulté les informations souhaitées.

---

### Cas d'utilisation 2 : Gérer le panier

- **Acteur principal** : Client  
- **Description** :  
  Le client peut gérer son panier en ajoutant, supprimant ou modifiant des produits.
- **Objectif** :  
  Préparer une commande avant validation.
- **Préconditions** :  
  Le client a accès au site.
- **Postconditions** :  
  Le panier du client est mis à jour.

---

### Cas d'utilisation 3 : Gérer sa commande

- **Acteur principal** : Client  
- **Description** :  
  Ce cas d'utilisation permet au client de gérer ses commandes, notamment de passer une commande et de suivre son état.
- **Objectif** :  
  Permettre au client de finaliser et de suivre ses achats.
- **Préconditions** :  
  Le client est authentifié (via le cas d'utilisation "S'authentifier client").
- **Postconditions** :  
  La commande est enregistrée ou consultée selon l'action réalisée.
- **Inclusion** :  
  Ce cas d'utilisation inclut obligatoirement "S'authentifier client".

---

### Cas d'utilisation 4 : Gérer son compte

- **Acteur principal** : Client  
- **Description** :  
  Le client peut gérer les informations liées à son compte personnel.
- **Objectif** :  
  Permettre au client de gérer son identité sur le site.
- **Préconditions** :  
  Le client est authentifié (via le cas d'utilisation "S'authentifier client").
- **Postconditions** :  
  Les informations du compte sont mises à jour.
- **Inclusion** :  
  Ce cas d'utilisation inclut obligatoirement "S'authentifier client".

---

### Cas d'utilisation 5 : Contacter le support

- **Acteur principal** : Client  
- **Description** :  
  Le client peut contacter le support du site pour poser une question ou signaler un problème en créant un ticket de support.
- **Objectif** :  
  Assurer une assistance aux utilisateurs en transmettant leurs demandes au service support.
- **Préconditions** :  
  Le client est authentifié (via le cas d'utilisation "S'authentifier client").
- **Postconditions** :  
  Un ticket de support est créé et transmis à l'équipe support.
- **Inclusion** :  
  Ce cas d'utilisation inclut obligatoirement "S'authentifier client".

---

### Cas d'utilisation 6 : Gérer les produits

- **Acteur principal** : Administrateur  
- **Description** :  
  L'administrateur gère les produits disponibles sur le site (ajout, modification, suppression).
- **Objectif** :  
  Maintenir un catalogue de produits à jour.
- **Préconditions** :  
  L'administrateur est authentifié (via le cas d'utilisation "S'authentifier administrateur").
- **Postconditions** :  
  Les produits sont ajoutés, modifiés ou supprimés du catalogue.
- **Inclusion** :  
  Ce cas d'utilisation inclut obligatoirement "S'authentifier administrateur".

---

### Cas d'utilisation 7 : Gérer les clients

- **Acteur principal** : Administrateur  
- **Description** :  
  L'administrateur gère les comptes clients (consultation, modification, désactivation).
- **Objectif** :  
  Assurer la gestion et la supervision des utilisateurs du site.
- **Préconditions** :  
  L'administrateur est authentifié (via le cas d'utilisation "S'authentifier administrateur").
- **Postconditions** :  
  Les informations clients sont consultées ou mises à jour.
- **Inclusion** :  
  Ce cas d'utilisation inclut obligatoirement "S'authentifier administrateur".

---

### Cas d'utilisation 8 : Consulter les statistiques

- **Acteur principal** : Administrateur  
- **Description** :  
  L'administrateur consulte les statistiques liées à l'activité du site (ventes, clients actifs, chiffre d'affaires).
- **Objectif** :  
  Suivre et analyser les performances du site.
- **Préconditions** :  
  L'administrateur est authentifié (via le cas d'utilisation "S'authentifier administrateur").
- **Postconditions** :  
  Les statistiques sont affichées et peuvent être exportées.
- **Inclusion** :  
  Ce cas d'utilisation inclut obligatoirement "S'authentifier administrateur".

---

### Cas d'utilisation 9 : Gérer compte admin

- **Acteur principal** : Administrateur  
- **Description** :  
  L'administrateur gère les informations relatives à son propre compte (nom, email, mot de passe, permissions).
- **Objectif** :  
  Maintenir ses informations administrateur à jour et sécuriser son accès.
- **Préconditions** :  
  L'administrateur est authentifié (via le cas d'utilisation "S'authentifier administrateur").
- **Postconditions** :  
  Les informations du compte administrateur sont mises à jour.
- **Inclusion** :  
  Ce cas d'utilisation inclut obligatoirement "S'authentifier administrateur".

---

### Cas d'utilisation 10 : Traiter les tickets

- **Acteur principal** : Support  
- **Description** :  
  Le membre du support consulte les tickets de support créés par les clients, y répond et met à jour leur statut.
- **Objectif** :  
  Assurer une assistance rapide et efficace aux clients rencontrant des difficultés.
- **Préconditions** :  
  Le support est authentifié (via le cas d'utilisation "S'authentifier support") et au moins un ticket existe.
- **Postconditions** :  
  Le ticket est traité, une réponse est fournie au client et le statut est mis à jour (ouvert, en cours, résolu, fermé).
- **Inclusion** :  
  Ce cas d'utilisation inclut obligatoirement "S'authentifier support".

---

### Cas d'utilisation 11 : Traiter les commandes

- **Acteur principal** : Support  
- **Description** :  
  Le support peut consulter et mettre à jour le statut des commandes clients en cas de situation exceptionnelle (problème de paiement, annulation, remboursement).
- **Objectif** :  
  Permettre une intervention du support sur les commandes pour résoudre les problèmes clients.
- **Préconditions** :  
  Le support est authentifié (via le cas d'utilisation "S'authentifier support") et la commande existe.
- **Postconditions** :  
  Le statut de la commande est mis à jour et le client est informé du changement.
- **Inclusion** :  
  Ce cas d'utilisation inclut obligatoirement "S'authentifier support".

---

### Cas d'utilisation 12 : Gérer compte support

- **Acteur principal** : Support  
- **Description** :  
  Le membre du support gère les informations relatives à son propre compte (nom, email, mot de passe).
- **Objectif** :  
  Maintenir ses informations support à jour et sécuriser son accès.
- **Préconditions** :  
  Le support est authentifié (via le cas d'utilisation "S'authentifier support").
- **Postconditions** :  
  Les informations du compte support sont mises à jour.
- **Inclusion** :  
  Ce cas d'utilisation inclut obligatoirement "S'authentifier support".

---



### 3.3 Diagramme de cas d'utilisation

![](Images/UseCaseUmlV2.png)

### Explications du diagramme

Le diagramme met en évidence :
- **les trois acteurs principaux du système** : **Client**, **Administrateur** et **Support** ;
- **les cas d'utilisation globaux** associés à chaque acteur ;
- **l'utilisation de la relation `<<include>>`** pour représenter l'authentification comme une fonctionnalité nécessaire à certaines actions sensibles :
  - Les clients doivent s'authentifier pour gérer leurs commandes, leur compte et contacter le support
  - Les administrateurs doivent s'authentifier pour toutes leurs actions
  - Les membres du support doivent s'authentifier pour toutes leurs actions
- **une séparation claire** entre les fonctionnalités accessibles à chaque type d'acteur :
  - **Client** : consultation publique, gestion du panier, commandes, compte personnel, support
  - **Administrateur** : gestion des produits, des clients, consultation des statistiques, gestion de compte admin
  - **Support** : traitement des tickets, gestion des commandes problématiques, gestion de compte support

Ce diagramme permet d'avoir une vision synthétique et globale des fonctionnalités du site e-commerce, avec une représentation claire des mécanismes d'authentification différenciés par rôle, servant de base à la conception détaillée du système.

---


## 4. Scénarios via des diagrammes d’activités

### 4.1 Scénario : 1 S’authentifier

Le scénario « S’authentifier » décrit le processus permettant à un utilisateur d’accéder à son espace personnel sur le site e-commerce.

Le processus débute lorsque l’utilisateur saisit ses identifiants. Le système vérifie alors l’existence du compte associé.
Si l’utilisateur ne dispose pas encore d’un compte, il lui est proposé de créer un compte. Une fois le compte créé, l’utilisateur peut poursuivre le processus d’authentification.

Si le compte existe, le système vérifie la validité des identifiants saisis.
Lorsque les identifiants sont corrects, l’utilisateur accède à son espace personnel et le scénario se termine avec succès.
Dans le cas contraire, un message d’erreur est affiché et l’utilisateur a la possibilité de réessayer.

Le processus est réitéré tant que l’utilisateur souhaite effectuer une nouvelle tentative d’authentification.
À tout moment, l’utilisateur peut décider de ne plus réessayer et revenir au site sans être authentifié, ce qui met fin au scénario.

Ce scénario modélise de manière globale le fonctionnement de l’authentification, en intégrant les cas d’erreur et la création de compte, tout en restant à un niveau d’abstraction adapté à un diagramme d’activités UML.

![](Images/ActivitéLoginUml.png)

---

### 4.2 Scénario 2 : Gérer le panier

Le scénario « Gérer le panier » permet au client de préparer sa commande avant sa validation.

Le scénario débute lorsque le client consulte le site et ajoute un ou plusieurs produits à son panier.
Il peut ensuite consulter le contenu de son panier afin de visualiser les produits sélectionnés.

Le client a la possibilité de modifier son panier en ajoutant, supprimant ou modifiant des produits. Cette opération peut être répétée autant de fois que nécessaire tant que le client souhaite poursuivre la gestion de son panier.

Lorsque le client a terminé la gestion de son panier, deux choix s’offrent à lui.
S’il souhaite valider son panier, il passe alors au processus de gestion de commande afin de finaliser son achat.
Dans le cas contraire, il peut quitter le panier et mettre fin au scénario.

À l’issue de ce scénario, le panier du client est mis à jour conformément aux actions effectuées, permettant ainsi la préparation de la commande.

Ce scénario modélise de manière globale la gestion du panier par le client, sans entrer dans les détails des opérations unitaires, conformément au niveau d’abstraction attendu pour un diagramme d’activités UML.

![](Images/ActivitéBasketUml.png)

---

### 4.3 Scénario 3 : Gérer sa commande

Le scénario « Gérer sa commande » décrit le processus permettant à un utilisateur de finaliser un achat sur le site e-commerce.

Le scénario débute lorsque l’utilisateur consulte le contenu de son panier.
Si le panier est vide, le système affiche un message informant l’utilisateur et le redirige vers le site, ce qui met fin au scénario.

Si le panier contient au moins un article, l’utilisateur valide sa commande. Il doit alors s’authentifier afin de poursuivre le processus.
Une fois authentifié, l’utilisateur choisit un mode de livraison.

L’utilisateur sélectionne ensuite un mode de paiement. Le système vérifie la validité du paiement.
Si le paiement est accepté, la commande est confirmée, une confirmation est affichée et l’utilisateur accède au suivi de sa commande. Le scénario se termine alors avec succès.

Si le paiement est refusé, un message d’erreur est affiché. L’utilisateur a alors la possibilité de réessayer le paiement en sélectionnant un autre mode de paiement ou d’abandonner la procédure, ce qui met fin au scénario.

Ce scénario modélise de manière globale le processus de gestion d’une commande, en intégrant les principaux points de décision tout en conservant un niveau d’abstraction adapté à un diagramme d’activités UML.

![](Images/ActivitéOrderUml.png)

---

### 4.4 Scénario 4 : Gérer son compte (valable pour tout type de compte)

Le scénario « Gérer son compte » permet au client a l'adminisatrateur ou au support de gérer les informations liées à son compte personnel sur le site.

Le scénario débute lorsque l'utilisateur s’authentifie et accède à son espace personnel.
Il peut alors consulter les informations associées à son compte.

L'utilisateur a la possibilité de modifier les informations de son compte. Lorsque des modifications sont effectuées, celles-ci sont enregistrées par le système.
Cette opération peut être répétée tant que l'utilisateur souhaite poursuivre la gestion de son compte.

Une fois les modifications terminées, l'utilistateur quitte son espace personnel, ce qui met fin au scénario.

À l’issue de ce scénario, les informations du compte de l'utilisateur sont mises à jour conformément aux modifications apportées.

Ce scénario modélise de manière globale la gestion du compte d l'utilisateur, sans entrer dans les détails des informations spécifiques modifiables, afin de respecter le niveau d’abstraction attendu pour un diagramme d’activités UML.

![](Images/ActivitéAccountUml.png)

---

### 4.5 Scénario 5 :Contacter le support

Le scénario « Contacter le support » permet au client d’entrer en contact avec le service de support du site afin de poser une question ou de signaler un problème.

Le scénario débute lorsque le client accède à la page dédiée au support.
Il remplit ensuite un formulaire de contact en saisissant les informations nécessaires à la transmission de sa demande.

Le système vérifie la validité du message saisi.
Si le message est valide, la demande de support est envoyée et une confirmation d’envoi est affichée au client. Le scénario se termine alors avec succès.
Dans le cas contraire, un message d’erreur est affiché, invitant le client à corriger sa saisie.

À l’issue de ce scénario, une demande de support est transmise au service concerné.

Ce scénario modélise de manière globale le processus de contact avec le support, sans entrer dans les détails techniques du traitement interne des demandes, conformément au niveau d’abstraction attendu pour un diagramme d’activités UML.

![](Images/ActivitéSupportUml.png)

---

### 4.6 Scénario 6 : Gérer les produits

Le scénario « Gérer les produits » décrit le processus permettant à un administrateur de maintenir le catalogue des produits sur le site e-commerce.

Le processus débute lorsque l’administrateur accède à l’interface de gestion. Il doit alors choisir le type d’opération qu’il souhaite effectuer : l’ajout, la modification ou la suppression d’un produit.

    En cas d'ajout, l'administrateur saisit les informations du nouveau produit. Le système valide la conformité des données. Si les données sont invalides, un message d'erreur est affiché pour permettre une correction. Une fois validé, le produit est enregistré.

    En cas de modification, l'administrateur sélectionne un produit existant et met à jour ses informations. Le système applique les mêmes contrôles de validité que pour l'ajout avant d'enregistrer les modifications.

    En cas de suppression, l'administrateur sélectionne le produit concerné. Le système demande une confirmation avant de procéder au retrait définitif du produit du catalogue.

Le processus est réitéré tant que l’administrateur souhaite effectuer une autre opération de gestion. À tout moment, il peut décider de quitter l'interface, ce qui met fin au scénario et valide la mise à jour globale du catalogue.

![](Images/scenario6.png)


### 4.7 Scénario 7 : Gérer les clients

Le scénario « Gérer les clients » décrit le processus permettant à un administrateur de superviser les comptes utilisateurs et d'assurer le suivi de la base client.

Le processus débute par l'accès à la liste des comptes clients. L'administrateur sélectionne un client spécifique pour consulter ou modifier ses informations.

S’il souhaite mettre à jour un compte, il modifie les données nécessaires (coordonnées, adresses, ou statut du compte). Le système vérifie alors la validité des modifications. Si les données sont incorrectes, un message d’erreur s'affiche et l'administrateur peut corriger sa saisie. Une fois validées, les informations sont enregistrées et le système confirme la mise à jour.

L'administrateur a également la possibilité de désactiver ou de suspendre un compte client (par exemple en cas de fraude ou de demande de suppression). Le système demande une confirmation avant d'appliquer ce changement de statut.

Le processus peut être répété pour plusieurs clients. À tout moment, l’administrateur peut quitter l'interface de gestion des comptes, ce qui met fin au scénario.

![](Images/scenario7.png)


### 4.8 Scénario 8 : Consulter les statistiques

Le scénario « Consulter les statistiques » décrit le processus permettant à un administrateur d'analyser les performances de vente et l'activité des utilisateurs sur la plateforme.

Le processus débute lorsque l’administrateur accède au tableau de bord des statistiques. Le système génère alors un affichage par défaut des indicateurs clés (chiffre d'affaires, nombre de commandes, nouveaux clients).

L’administrateur a la possibilité de personnaliser l'affichage en sélectionnant une période spécifique (journalière, mensuelle ou annuelle) ou en filtrant par catégorie de produits. Le système recalcule les données et met à jour les graphiques en temps réel.

Si l'administrateur souhaite conserver une trace des données, il peut demander l'exportation d'un rapport (au format PDF ou CSV). Le système génère le document et propose le téléchargement.

L'administrateur peut naviguer entre différents types de rapports tant qu'il le souhaite. Le scénario se termine lorsque l’administrateur quitte le tableau de bord.

![](Images/scenario8.png)

### 4.9 Scénario 9 : Traiter les tickets

Le scénario « Traiter les tickets » décrit le processus permettant à un membre du support de gérer les demandes d'assistance émises par les clients.

Le processus débute lorsque le membre du support consulte la liste des tickets disponibles. Le système vérifie alors si des tickets sont en attente de traitement.

Si aucun ticket n'est disponible, le système affiche un message indiquant qu'il n'y a aucun ticket à traiter. Le scénario se termine alors.

Si des tickets sont disponibles, le membre du support sélectionne un ticket spécifique dans la liste. Il peut alors consulter le contenu détaillé du ticket, incluant le sujet, le message du client et l'historique des échanges éventuels.

Le membre du support rédige une réponse adaptée à la demande du client. Une fois la réponse rédigée, il met à jour le statut du ticket (par exemple, de "Ouvert" à "En cours" ou "Résolu"). Le système notifie automatiquement le client de la mise à jour, généralement par email.

Le processus peut être répété pour traiter plusieurs tickets successivement. À tout moment, le membre du support peut quitter l'interface de gestion des tickets, ce qui met fin au scénario.

Ce scénario modélise de manière globale le processus de traitement des tickets de support, en se concentrant sur les étapes principales sans entrer dans les détails techniques de l'implémentation, conformément au niveau d'abstraction attendu pour un diagramme d'activités UML.

![](Images/ActivitéTicketsUml.png)

---

### 4.10 Scénario 10 : Traiter les commandes

Le scénario « Traiter les commandes » décrit le processus permettant à un membre du support de gérer les commandes clients nécessitant une intervention manuelle, notamment en cas de problème ou de situation exceptionnelle.

Le processus débute lorsque le membre du support consulte la liste des commandes. Le système vérifie alors l'existence de commandes nécessitant une intervention.

Si aucune commande n'est présente ou ne nécessite d'intervention, le système affiche un message indiquant qu'il n'y a aucune commande à traiter. Le scénario se termine alors.

Si une commande existe et nécessite une intervention, le membre du support sélectionne la commande concernée dans la liste. Il peut alors consulter les informations détaillées de la commande, incluant les produits commandés, le statut actuel, les informations client et l'historique des transactions.

Le système détermine ensuite si une interaction avec le client est nécessaire. Si un échange avec le client est requis (par exemple, pour clarifier un problème de paiement, confirmer une annulation ou valider un remboursement), le membre du support engage une discussion avec le client pour clarifier les détails de la commande. Une fois les éléments clarifiés, le client valide les actions proposées.

Si aucune action spécifique avec le client n'est nécessaire, le membre du support peut directement mettre à jour la commande sans interaction supplémentaire.

Le processus peut être répété pour traiter plusieurs commandes successivement. À tout moment, le membre du support peut quitter l'interface de gestion des commandes, ce qui met fin au scénario.

Ce scénario modélise de manière globale le processus de traitement des commandes par le support, en intégrant les cas où une interaction client est nécessaire, tout en maintenant un niveau d'abstraction adapté à un diagramme d'activités UML.

![](Images/ActivitéCommandeUml.png)

---

## 5. Diagramme de classes d'analyse

### 5.1 Description des classes principales

#### **Classe Utilisateur** *(abstraite)*

**Nature** : Classe abstraite servant de base à tous les types d'utilisateurs du système.

**Attributs** :
- `id` (int) : Identifiant unique de l'utilisateur
- `nom` (string) : Nom de famille de l'utilisateur
- `prenom` (string) : Prénom de l'utilisateur
- `email` (string) : Adresse email utilisée pour l'authentification
- `numTel` (string) : Numéro de téléphone de contact
- `motDePasse` (string) : Mot de passe chiffré
- `dateInscription` (date) : Date de création du compte

**Méthodes** :
- `sAuthentifier(email: string, motDePasse: string): bool` : Vérifie les identifiants et authentifie l'utilisateur
- `modifierProfil(nouveauxDonnees: array): void` : Met à jour les informations du profil utilisateur
- `consulterProfil(): array` : Retourne les données du profil de l'utilisateur

**Relations** :
- **Héritage** : Classe parente de `Client`, `Administrateur` et `Support`
- **Association** : Liée à `Session` (1 à 1) - chaque utilisateur peut avoir une session active

**Notes** : Classe abstraite qui stocke les informations communes à tous les utilisateurs et fournit les méthodes de base d'authentification et de gestion de profil.

---

#### **Classe Client**

**Nature** : Classe concrète héritant de `Utilisateur`, représentant les clients du site e-commerce.

**Attributs** :
- `adresseFac` (string) : Adresse de facturation du client
- `historiqueCommandes` (array) : Liste des commandes passées par le client
- `panier` (Panier) : Référence au panier d'achat du client

**Méthodes** :
- `ajouterAuPanier(produit: Produit, quantite: int): void` : Ajoute un produit au panier avec une quantité spécifiée
- `passerCommande(): Commande` : Valide le panier et crée une nouvelle commande
- `contacterSupport(sujet: string, message: string): Ticket` : Crée un ticket de support
- `suivreCommande(idCommande: int): string` : Retourne le statut actuel d'une commande

**Relations** :
- **Héritage** : Hérite de `Utilisateur`
- **Association** : Possède exactement 1 `Panier` (1 à 1)
- **Association** : Passe 0 à plusieurs `Commande` (1 à 0..*)
- **Association** : Crée 0 à plusieurs `Ticket` (1 à 0..*)

**Notes** : Gère un panier unique et peut passer des commandes. Peut également contacter le support pour obtenir de l'aide.

---

#### **Classe Administrateur**

**Nature** : Classe concrète héritant de `Utilisateur`, représentant les administrateurs du site avec des permissions étendues.

**Attributs** :
- `role` (string) : Rôle attribué (ex: "super-admin", "admin")
- `permissions` (array) : Liste des autorisations accordées à cet administrateur

**Méthodes** :
- `gererUtilisateurs(action: string, utilisateur: Utilisateur): void` : Gère les comptes utilisateurs (création, modification, suppression)
- `gererCatalogue(action: string, produit: Produit): void` : Administre le catalogue de produits
- `consulterStats(periode: string): array` : Accède aux statistiques du site pour une période donnée
- `attribuerRole(utilisateur: Utilisateur, role: string): void` : Attribue un rôle à un utilisateur

**Relations** :
- **Héritage** : Hérite de `Utilisateur`
- **Association** : Gère plusieurs `Utilisateur` (1 à 0..*)
- **Association** : Administre 1 `Catalogue` (1 à 1)
- **Association** : Consulte 1 `Statistiques` (1 à 1)

**Notes** : Permissions étendues permettant la gestion des utilisateurs, la modification du catalogue et l'accès aux statistiques.

---

#### **Classe Support**

**Nature** : Classe concrète héritant de `Utilisateur`, représentant les membres de l'équipe support.

**Attributs** :
- `tickets` (array) : Liste des tickets traités par ce membre du support

**Méthodes** :
- `creerTicket(client: Client, sujet: string, message: string): Ticket` : Crée un nouveau ticket de support
- `traiterTicket(idTicket: int, reponse: string): void` : Répond à un ticket et met à jour son statut
- `traiterrCommande(commande: Commande, nouveauStatut: string): void` : Met à jour le statut d'une commande
- `archiverTicket(idTicket: int): void` : Archive un ticket résolu

**Relations** :
- **Héritage** : Hérite de `Utilisateur`
- **Association** : Gère 0 à plusieurs `Ticket` (1 à 0..*)
- **Association** : Met à jour 0 à plusieurs `Commande` (1 à 0..*)

**Notes** : Traite les tickets de support et peut également gérer le statut des commandes.

---

#### **Classe Panier**

**Nature** : Classe métier représentant le panier d'achat d'un client.

**Attributs** :
- `id` (int) : Identifiant unique du panier
- `dateCreation` (date) : Date de création du panier
- `produits` (array) : Liste des produits contenus dans le panier
- `quantites` (array) : Quantités associées à chaque produit

**Méthodes** :
- `ajouterProduit(produit: Produit, quantite: int): void` : Ajoute un produit avec sa quantité
- `supprimerProduit(idProduit: int): void` : Retire un produit du panier
- `calculerTotal(): float` : Calcule le montant total du panier
- `mettreAJourQuantite(idProduit: int, nouvelleQuantite: int): void` : Modifie la quantité d'un produit

**Relations** :
- **Association** : Appartient à 1 `Client` (1 à 1)
- **Association** : Contient 0 à plusieurs `Produit` (1 à 0..*)

**Notes** : Chaque client possède un panier unique qui peut contenir plusieurs produits avec des quantités variables.

---

#### **Classe Produit**

**Nature** : Classe métier représentant un service numérique proposé à la vente.

**Attributs** :
- `id` (int) : Identifiant unique du produit
- `nom` (string) : Nom du produit/service
- `prix` (float) : Prix unitaire du produit
- `categorie` (string) : Catégorie du produit (Graphisme, Développement Web, Web Design, Marketing Digital)
- `stock` (int) : Quantité disponible (illimité pour les services numériques)
- `imageURL` (string) : URL de l'image du produit
- `description` (string) : Description détaillée du produit

**Méthodes** :
- `mettreAJourStock(quantite: int): void` : Ajuste la quantité en stock
- `afficherDetails(): string` : Retourne les détails formatés du produit

**Relations** :
- **Association** : Appartient à 1 `Catalogue` (1 à 1)
- **Association** : Présent dans 0 à plusieurs `Panier` (1 à 0..*)
- **Association** : Contenu dans 1 à plusieurs `Commande` (1 à 1..*)

**Notes** : Catégories possibles - "Graphisme", "Développement Web", "Web Design", "Marketing Digital".

---

#### **Classe Commande**

**Nature** : Classe métier représentant une transaction d'achat validée.

**Attributs** :
- `id` (int) : Identifiant unique de la commande
- `dateCommande` (date) : Date de création de la commande
- `statut` (string) : État actuel de la commande
- `montantTotal` (float) : Montant total de la commande
- `modePaiement` (string) : Mode de paiement utilisé
- `produits` (array) : Liste des produits commandés

**Méthodes** :
- `calculerMontant(): float` : Calcule le montant total de la commande
- `genererFacture(): string` : Génère la facture au format demandé
- `paiement(): string` : Traite le paiement et retourne le statut
- `mettreAJourStatut(nouveauStatut: string): void` : Met à jour le statut de la commande

**Relations** :
- **Association** : Passée par 1 `Client` (1 à 1)
- **Association** : Contient 1 à plusieurs `Produit` (1 à 1..*)
- **Association** : Peut être mise à jour par 1 `Support` (0..* à 1)

**Notes** : Statuts possibles - "En attente", "Payée", "En cours", "Fini", "Annulée".

---

#### **Classe Catalogue**

**Nature** : Classe métier représentant l'ensemble des produits disponibles sur le site.

**Attributs** :
- `produits` (array) : Ensemble des produits disponibles
- `categories` (array) : Liste des catégories de produits existantes

**Méthodes** :
- `ajouterProduit(produit: Produit): void` : Ajoute un nouveau produit au catalogue
- `supprimerProduit(idProduit: int): void` : Retire un produit du catalogue
- `filtrerParCategorie(categorie: string): array` : Retourne les produits d'une catégorie spécifique
- `rechercherProduit(nom: string): array` : Recherche des produits par nom

**Relations** :
- **Association** : Géré par 1 `Administrateur` (1 à 1)
- **Association** : Contient 0 à plusieurs `Produit` (1 à 0..*)

**Notes** : Point central de gestion de tous les produits et services proposés sur la plateforme.

---

#### **Classe Ticket**

**Nature** : Classe métier représentant une demande d'assistance client.

**Attributs** :
- `id` (int) : Identifiant unique du ticket
- `client` (Client) : Référence au client ayant créé le ticket
- `sujet` (string) : Sujet du ticket
- `message` (string) : Message détaillé du client
- `dateCreation` (date) : Date de création du ticket
- `statut` (string) : État actuel du ticket (Ouvert, En cours, Résolu, Fermé)
- `reponse` (string) : Réponse du support

**Méthodes** :
- `mettreAJourStatut(nouveauStatut: string): void` : Modifie le statut du ticket
- `ajouterReponse(reponse: string): void` : Ajoute une réponse du support

**Relations** :
- **Association** : Créé par 1 `Client` (1 à 1)
- **Association** : Géré par 1 `Support` (0..* à 1)

**Notes** : Permet la gestion des demandes d'assistance et le suivi des problèmes clients.

---

#### **Classe Statistiques**

**Nature** : Classe métier gérant les données analytiques du site.

**Attributs** :
- `ventesParJour` (array) : Données de ventes quotidiennes
- `clientsActifs` (int) : Nombre de clients actifs
- `chiffreAffaires` (float) : Chiffre d'affaires total
- `tickets` (float) : Nombre de tickets traités

**Méthodes** :
- `genererRapport(periode: string): array` : Génère un rapport pour la période spécifiée
- `exporterDonnees(format: string): file` : Exporte les statistiques dans le format demandé (PDF, CSV)
- `mettreAJourStats(): void` : Recalcule toutes les statistiques

**Relations** :
- **Association** : Consultée par 1 `Administrateur` (1 à 1)

**Notes** : Fournit des indicateurs clés de performance pour le suivi de l'activité du site.

---

#### **Classe Session**

**Nature** : Classe métier gérant les sessions d'authentification des utilisateurs.

**Attributs** :
- `id` (int) : Identifiant unique de la session
- `utilisateur` (Utilisateur) : Référence à l'utilisateur authentifié
- `dateConnexion` (date) : Date et heure de connexion
- `dateExpiration` (date) : Date et heure d'expiration de la session

**Méthodes** :
- `validerSession(): bool` : Vérifie si la session est toujours valide
- `fermerSession(): void` : Termine la session de l'utilisateur
- `prolongerSession(): void` : Étend la durée de validité de la session

**Relations** :
- **Association** : Appartient à 1 `Utilisateur` (1 à 1)

**Notes** : Gère l'état d'authentification des utilisateurs et la durée de leur connexion au système.

---

### 5.2 Diagramme de classes UML

Le diagramme ci-dessous représente la modélisation complète du système Lymen Studio sous forme de diagramme de classes UML. Il illustre l'ensemble des 11 classes métier identifiées lors de l'analyse, leurs attributs, leurs méthodes ainsi que les relations qui les unissent.

La structure repose sur une classe abstraite `Utilisateur` dont héritent les trois types d'acteurs du système (`Client`, `Administrateur`, `Support`). Les autres classes représentent les entités métier essentielles au fonctionnement de la plateforme e-commerce : `Panier`, `Produit`, `Commande`, `Catalogue`, `Ticket`, `Statistiques` et `Session`.

Les cardinalités précisent la nature des associations entre les classes, permettant de comprendre les règles de gestion du système (par exemple, un client possède exactement un panier, mais peut passer plusieurs commandes).

![](Images/class.png)

---

## 6. Phase d'analyse et méthodologie

### 6.1 Méthode d'analyse choisie

Pour ce projet, nous avons opté pour une **approche itérative et incrémentale**, particulièrement adaptée à un projet de développement web de cette envergure. Cette méthodologie nous a permis de structurer notre travail d'analyse en cycles successifs, chacun apportant une couche de détail supplémentaire à notre compréhension du système.

#### **Justification du choix méthodologique**

L'approche itérative s'est imposée pour plusieurs raisons :
- La complexité inhérente d'un site e-commerce nécessite une progression par étapes pour éviter toute surcharge cognitive
- Les exigences fonctionnelles évoluent naturellement au fil de l'analyse, rendant impossible une spécification exhaustive dès le départ
- Cette méthode favorise la détection précoce des incohérences et des oublis fonctionnels
- Elle permet d'ajuster progressivement le niveau de détail en fonction des besoins identifiés

#### **Techniques d'analyse employées**

Notre démarche s'est structurée autour de plusieurs techniques complémentaires :

**1. Analyse ascendante (bottom-up)**  
Nous avons débuté par l'identification des fonctionnalités élémentaires du système (authentification, consultation de produits, ajout au panier) avant de les assembler en processus métier plus complexes. Cette approche nous a permis de garantir que chaque brique fonctionnelle soit clairement définie avant d'être intégrée dans un ensemble plus large.

**2. Modélisation par abstraction successive**  
Chaque itération a consisté à affiner le niveau de détail des modèles :
- **Itération 1** : identification des acteurs principaux et des cas d'utilisation de haut niveau
- **Itération 2** : décomposition des cas d'utilisation en scénarios détaillés via des diagrammes d'activités
- **Itération 3** : extraction des entités métier et modélisation des relations dans le diagramme de classes

**3. Technique de questionnement systématique**  
Pour chaque fonctionnalité identifiée, nous avons appliqué une grille d'analyse :
- **Qui ?** Quels acteurs sont concernés ?
- **Quoi ?** Quelle est la nature de l'action ?
- **Quand ?** À quel moment cette action peut-elle être déclenchée ?
- **Où ?** Dans quel contexte système se situe cette fonctionnalité ?
- **Pourquoi ?** Quel est l'objectif métier poursuivi ?
- **Comment ?** Quelles sont les étapes du processus ?

Cette approche systématique a permis d'éviter les angles morts et de garantir une couverture fonctionnelle exhaustive.

**4. Analyse par les scénarios nominaux et alternatifs**  
Pour chaque cas d'utilisation majeur, nous avons documenté :
- Le **scénario nominal** (déroulement idéal sans erreur)
- Les **scénarios alternatifs** (branches conditionnelles en fonction des choix utilisateur)
- Les **scénarios d'exception** (gestion des erreurs, validations échouées, timeouts)

Cette triple vision a été essentielle pour anticiper les cas limites et concevoir un système robuste.

**5. Validation par confrontation des modèles**  
À chaque itération, nous avons confronté les différents diagrammes UML entre eux pour détecter les incohérences :
- Les entités du diagramme de classes correspondent-elles aux concepts manipulés dans les diagrammes d'activités ?
- Les acteurs des cas d'utilisation sont-ils tous représentés dans les scénarios ?
- Les méthodes des classes couvrent-elles l'ensemble des actions décrites dans les activités ?

#### **Cycle itératif appliqué**

Notre processus d'analyse s'est déroulé en quatre itérations principales :

**Itération 1 : Vue d'ensemble (3 jours)**  
- Identification des acteurs du système
- Définition des cas d'utilisation principaux
- Ébauche du périmètre fonctionnel global

**Itération 2 : Détail des processus (5 jours)**  
- Modélisation détaillée de 10 scénarios majeurs via diagrammes d'activités
- Documentation des préconditions et postconditions
- Identification des points de décision et des flux alternatifs

**Itération 3 : Modélisation structurelle (4 jours)**  
- Extraction des entités métier à partir des scénarios
- Construction du diagramme de classes d'analyse
- Définition des attributs et méthodes principales
- Établissement des relations et cardinalités

**Itération 4 : Raffinement et validation (2 jours)**  
- Relecture croisée des modèles
- Correction des incohérences détectées
- Ajout des détails manquants
- Validation de la cohérence globale

Cette approche cyclique nous a permis d'obtenir une vision à la fois globale et détaillée du système, en minimisant les risques d'oublis fonctionnels majeurs.

---

### 6.2 Coordination entre les membres de l'équipe

La réussite de cette phase d'analyse repose en grande partie sur une organisation claire des responsabilités et une communication efficace entre les membres de l'équipe.

#### **Structure de l'équipe**

L'équipe projet est composée de cinq membres :
- **Swann Patissier** : Responsable principal de l'analyse et de la modélisation
- **Simon Bertaux** : Contribution aux diagrammes d'activités et relecture
- **Max Poedras** : Support à l'analyse et validation des modèles
- **Loucas Lebeaupin** : Développement backend (intervenant principalement en phase de conception)
- **Titouan Jego** : Développement frontend (intervenant principalement en phase de conception)

#### **Répartition des rôles et responsabilités**

La phase d'analyse a été portée principalement par **Swann Patissier**, qui a assuré la coordination méthodologique et la production de la majorité des livrables analytiques. Son rôle a été central dans :
- La structuration de la démarche d'analyse et la définition des itérations
- L'identification exhaustive des cas d'utilisation et la modélisation des acteurs
- La production des neuf diagrammes d'activités représentant les scénarios majeurs
- La construction du diagramme de classes d'analyse, incluant l'identification des entités, attributs, méthodes et relations
- La rédaction des descriptions textuelles accompagnant chaque modèle
- L'organisation des sessions de travail et la planification des jalons intermédiaires
- La validation de la cohérence globale entre les différents modèles UML

**Max Poëdras** a apporté un support analytique complémentaire, en se concentrant sur :
- La relecture critique des diagrammes produits et la détection d'incohérences
- La contribution à la modélisation de certains scénarios complexes (notamment les processus d'authentification et de gestion des commandes)
- La vérification de l'alignement entre les besoins exprimés et les modèles réalisés
- La documentation des scénarios alternatifs et d'exception

**Simon Bertaux** a contribué de manière ciblée sur :
- La validation des diagrammes d'activités du point de vue de la faisabilité technique
- La proposition d'améliorations sur certains flux utilisateurs
- La relecture finale du rapport d'analyse

Les deux autres membres de l'équipe, **Loucas Lebeaupin** et **Titouan Jego**, se sont concentrés sur la préparation de la phase de développement et n'ont été que ponctuellement sollicités durant l'analyse pour des validations techniques spécifiques.

#### **Mécanismes de coordination**

Pour assurer une collaboration fluide malgré cette répartition asymétrique, plusieurs mécanismes ont été mis en place :

**1. Réunions hebdomadaires de synchronisation**  
Chaque semaine, l'ensemble de l'équipe se réunissait pour un point d'avancement. Swann présentait les modèles produits, Max et Simon apportaient leurs retours, et l'équipe validait collectivement les orientations pour la semaine suivante.

**2. Revues de pairs**  
À la fin de chaque itération d'analyse, Max et Simon effectuaient une revue formelle des livrables avant leur validation définitive. Cette double lecture a permis de détecter plusieurs incohérences et imprécisions.

**3. Utilisation d'outils collaboratifs**  
- **Git** pour le versionnement du rapport et des diagrammes
- **Discord** pour les échanges informels et questions rapides
- **Markdown** pour la documentation, permettant une édition collaborative simplifiée

**4. Documentation continue**  
Swann a veillé à documenter en temps réel les décisions d'analyse, les hypothèses formulées et les points nécessitant une clarification ultérieure. Cette documentation a été partagée via un dépôt Git commun, permettant à tous les membres de suivre l'évolution du travail.

**5. Sessions de travail en binôme**  
Sur les scénarios les plus complexes (gestion des commandes, administration du catalogue), Swann et Loucas ont travaillé en binôme pour confronter leurs visions et aboutir à une modélisation consensuelle.

Cette organisation a permis de capitaliser sur l'expertise analytique de Swann tout en bénéficiant des regards extérieurs de Loucas et Simon, garantissant ainsi la qualité et la robustesse des livrables.

---

### 6.3 Délais et jalons pour cette phase

La phase d'analyse s'est étalée sur une période de **deux semaines** (14 jours calendaires), découpée en jalons intermédiaires clairement définis.

#### **Planning détaillé**

**Semaine 1 : Modélisation des interactions**

- **Jours 1-2** : Cadrage et identification des acteurs
  - Définition du périmètre fonctionnel
  - Identification des acteurs (Client, Administrateur, Support)
  - Ébauche des cas d'utilisation principaux
  - **Jalon 1** : validation du périmètre avec l'équipe

- **Jours 3-5** : Diagramme de cas d'utilisation
  - Formalisation des cas d'utilisation
  - Définition des relations (include, extend)
  - Production du diagramme global
  - Rédaction des descriptions détaillées de chaque cas d'utilisation
  - **Jalon 2** : revue et validation du diagramme de cas d'utilisation

- **Jours 6-7** : Début de la modélisation des scénarios
  - Sélection des scénarios prioritaires à modéliser
  - Production des diagrammes d'activités pour les scénarios 1 à 5 (authentification, panier, commande, gestion compte, contact support)
  - Rédaction des descriptions textuelles associées

**Semaine 2 : Modélisation structurelle et consolidation**

- **Jours 8-9** : Suite de la modélisation des scénarios
  - Production des diagrammes d'activités pour les scénarios 6 à 10 (gestion produits, gestion clients, statistiques, traiter tickets, traiter commande)
  - Validation croisée entre les différents scénarios
  - **Jalon 3** : revue complète des diagrammes d'activités

- **Jours 10-11** : Diagramme de classes d'analyse
  - Extraction des entités métier à partir des scénarios
  - Définition des attributs, méthodes et relations
  - Production du diagramme de classes
  - Rédaction des descriptions détaillées de chaque classe
  - **Jalon 4** : revue et validation du diagramme de classes

- **Jours 12-13** : Consolidation et validation globale
  - Vérification de la cohérence entre tous les modèles
  - Correction des incohérences détectées
  - Relecture croisée par Max et Simon
  - Ajustements finaux

- **Jour 14** : Finalisation du rapport
  - Mise en forme finale du rapport d'analyse
  - Intégration de tous les diagrammes
  - Rédaction des sections méthodologiques
  - **Jalon 5** : livraison du rapport d'analyse complet

#### **Indicateurs de suivi**

Pour suivre l'avancement de cette phase, plusieurs indicateurs ont été utilisés :
- **Nombre de diagrammes produits** (objectif : 12 diagrammes)
- **Taux de couverture fonctionnelle** (pourcentage des exigences modélisées)
- **Nombre d'incohérences détectées et corrigées** (indicateur de qualité)
- **Respect des jalons intermédiaires** (indicateur de maîtrise des délais)

#### **Risques identifiés et gestion**

Plusieurs risques ont été anticipés en début de phase :
- **Risque de surcharge** : pris en compte par la focalisation de Swann sur l'analyse et l'allègement de ses autres responsabilités durant cette période
- **Risque d'incohérence** : mitigé par les revues de pairs systématiques à chaque jalon
- **Risque de dérive des délais** : contrôlé par un découpage en itérations courtes avec validation intermédiaire

Au final, le planning a été globalement respecté, avec un léger retard de 1 jour sur la production des diagrammes d'activités, compensé par une efficacité accrue sur la phase de modélisation structurelle.

---


## 7. Conclusion

### 7.1 Résumé des résultats

La phase d'analyse du projet Lymen Studio s'est achevée avec succès, aboutissant à une modélisation complète et cohérente du système e-commerce de services numériques. Cette phase a permis d'établir les fondations solides nécessaires au développement du site.

#### **Livrables produits**

Au terme de cette phase d'analyse, nous disposons d'un ensemble complet de modèles UML couvrant les différentes dimensions du système :

**1. Modélisation des interactions système-acteurs**
- Un diagramme de cas d'utilisation structuré autour de **trois acteurs principaux** (Client, Administrateur et Support)
- **12 cas d'utilisation majeurs** documentés avec leurs préconditions, postconditions et objectifs
- Une identification claire des fonctionnalités nécessitant une authentification via la relation `<<include>>`

**2. Modélisation des processus métier**
- **10 diagrammes d'activités** détaillant les scénarios opérationnels du système
- Couverture complète des processus côté client (authentification, gestion du panier, passage de commande, gestion du compte, contact support)
- Modélisation exhaustive des processus d'administration (gestion des produits, des clients, consultation des statistiques, gestion du compte administrateur)
- Documentation systématique des scénarios nominaux, alternatifs et d'exception pour chaque processus

**3. Modélisation structurelle**
- Un diagramme de classes d'analyse comprenant **11 classes métier**
- Modélisation de l'héritage via la classe abstraite `Utilisateur`
- Définition précise de **plus de 40 attributs** et **35 méthodes** répartis sur l'ensemble des classes
- Établissement de **15 relations** avec leurs cardinalités, assurant la cohérence du modèle de données

**4. Documentation technique**
- Un rapport d'analyse structuré de plus de 1500 lignes
- Des descriptions textuelles détaillées accompagnant chaque modèle
- Une documentation méthodologique complète explicitant les choix d'analyse

#### **Couverture fonctionnelle**

L'analyse a permis d'identifier et de modéliser l'intégralité du périmètre fonctionnel initialement défini :

- **Fonctionnalités publiques** : consultation du catalogue, navigation sur le site
- **Fonctionnalités client** : gestion du panier, passage de commande, suivi des commandes, contact support
- **Fonctionnalités administrateur** : gestion du catalogue produits, administration des comptes utilisateurs, consultation des statistiques
- **Fonctionnalités support** : traitement des tickets, traitement des commandes
- **Fonctionnalités transverses** : authentification, gestion des sessions, gestion du profil, système de tickets support

Cette couverture exhaustive garantit qu'aucune fonctionnalité majeure n'a été omise, réduisant ainsi les risques de découverte tardive d'exigences non satisfaites en phase de développement.

#### **Validation de la cohérence**

Un effort particulier a été consacré à la validation croisée des différents modèles :
- Les entités manipulées dans les diagrammes d'activités correspondent aux classes du diagramme de classes
- Les méthodes définies dans les classes couvrent l'ensemble des actions décrites dans les scénarios
- Les relations entre classes reflètent fidèlement les interactions modélisées dans les processus métier
- Les cardinalités ont été définies en cohérence avec les règles de gestion identifiées

Cette cohérence inter-modèles constitue un gage de qualité pour la suite du projet et facilitera la transition vers la phase de conception détaillée.

#### **Valeur ajoutée de l'analyse**

Au-delà des livrables formels, cette phase d'analyse a apporté plusieurs bénéfices stratégiques :

- **Vision partagée** : tous les membres de l'équipe disposent désormais d'une compréhension commune du système à développer
- **Réduction des risques** : l'identification précoce des processus complexes (gestion des commandes, système de paiement) permet d'anticiper les difficultés techniques
- **Base de communication** : les modèles UML servent de langage commun entre les analystes, les développeurs et les parties prenantes
- **Traçabilité** : chaque fonctionnalité est documentée et reliée aux besoins initiaux, facilitant la justification des choix de conception

---

### 7.2 Points forts et difficultés rencontrées

#### **Points forts du processus d'analyse**

**1. Approche méthodologique rigoureuse**

L'adoption d'une démarche itérative et incrémentale s'est révélée particulièrement pertinente pour ce projet. Elle a permis de progresser par raffinements successifs, en validant chaque niveau d'abstraction avant de passer au suivant. Cette approche a considérablement réduit le risque d'incohérences majeures et a facilité la détection précoce des problèmes de modélisation.

La technique de questionnement systématique (Qui ? Quoi ? Quand ? Où ? Pourquoi ? Comment ?) a apporté une structure claire à l'analyse, garantissant qu'aucun aspect fonctionnel n'était négligé. Cette systématisation a été particulièrement utile pour les scénarios complexes comme la gestion des commandes.

**2. Qualité de la collaboration**

Malgré une répartition asymétrique des responsabilités, la collaboration au sein de l'équipe a été efficace. Les mécanismes de revue de pairs ont permis de bénéficier de regards extérieurs sur les modèles produits, conduisant à plusieurs améliorations significatives :
- Détection d'une incohérence dans la modélisation du panier (initialement modélisé comme une collection simple plutôt qu'une entité à part entière)
- Identification d'un cas d'utilisation manquant concernant la réinitialisation du mot de passe
- Amélioration de plusieurs diagrammes d'activités en ajoutant des branches alternatives oubliées

L'utilisation d'outils collaboratifs (Git, Discord, Markdown) a facilité le travail à distance et a permis une traçabilité complète des évolutions du rapport.

**3. Documentation continue**

Le choix de documenter en parallèle de la production des modèles s'est avéré judicieux. Cette approche a évité l'effet "perte de contexte" qui survient souvent lorsque la documentation est réalisée a posteriori. Les descriptions textuelles accompagnant chaque diagramme sont riches et précises, car rédigées immédiatement après la modélisation, alors que tous les détails étaient encore frais dans l'esprit des analystes.

**4. Anticipation des cas limites**

La modélisation systématique des scénarios alternatifs et d'exception constitue un point fort majeur de cette analyse. Elle a permis d'identifier très tôt des problématiques qui auraient pu émerger tardivement en phase de développement :
- Gestion des paniers abandonnés
- Comportement du système en cas de stock insuffisant lors de la validation d'une commande
- Traitement des erreurs de paiement et procédures de récupération
- Gestion des tentatives d'authentification multiples

Cette anticipation facilitera grandement la phase de développement en fournissant aux développeurs une vision claire des comportements attendus dans toutes les situations.

#### **Difficultés rencontrées**

**1. Définition du niveau de détail approprié**

L'une des difficultés majeures a été de trouver le bon équilibre entre abstraction et précision. En phase d'analyse, il est tentant de descendre dans des détails d'implémentation qui relèvent davantage de la conception. 

Par exemple, lors de la modélisation du diagramme de classes, nous avons initialement inclus des types de données précis (VARCHAR, INT, DATETIME) qui relèvent de la conception de base de données. Après une revue critique, nous avons retiré ces détails pour nous concentrer sur les concepts métier, reportant les décisions techniques à la phase de conception.

Cette difficulté a été gérée grâce aux revues de pairs régulières qui ont permis de détecter et corriger ces dérives.

**2. Ambiguïtés dans les exigences initiales**

Certaines exigences fonctionnelles n'étaient pas explicitement définies au démarrage du projet, conduisant à des moments d'incertitude :
- Le système doit-il gérer plusieurs adresses de livraison par client ou une seule ?
- Les statistiques administrateur doivent-elles être calculées en temps réel ou via un système de cache ?
- Quel est le comportement attendu si un produit est supprimé alors qu'il figure dans des commandes existantes ?

Face à ces ambiguïtés, nous avons adopté une approche pragmatique :
- Formulation d'hypothèses de travail documentées dans le rapport
- Notation des points nécessitant une clarification ultérieure
- Adoption de solutions génériques permettant plusieurs implémentations possibles

Ces points devront être clarifiés avec les parties prenantes avant la phase de conception détaillée.

**3. Gestion de la complexité du système de commande**

Le processus de gestion des commandes s'est révélé plus complexe qu'anticipé initialement. Il implique de nombreuses interactions entre différentes entités (Client, Panier, Produit, Commande, Paiement) et de multiples points de décision.

La modélisation de ce processus a nécessité plusieurs itérations :
- Une première version trop simpliste ne prenait pas en compte les cas d'erreur
- Une deuxième version trop détaillée mélangeait analyse et conception
- La version finale, après trois révisions, atteint un équilibre satisfaisant

Cette difficulté illustre l'importance de l'approche itérative : sans la possibilité de réviser nos modèles, nous serions probablement restés sur une modélisation insatisfaisante.

**4. Synchronisation dans une équipe avec implication variable**

La répartition asymétrique des responsabilités, bien que nécessaire et justifiée, a créé quelques difficultés de coordination :
- Risque de perte de vue d'ensemble pour les membres moins impliqués dans l'analyse
- Nécessité de résumés fréquents pour maintenir tout le monde à niveau
- Difficulté pour Max et Titouan de s'approprier pleinement les modèles auxquels ils n'ont pas contribué

Ces difficultés ont été partiellement compensées par les réunions hebdomadaires de synchronisation et la documentation détaillée, mais elles soulignent l'importance d'impliquer davantage l'ensemble de l'équipe dans les phases futures.

**5. Outils de modélisation UML**

Bien que les outils utilisés (PlantUML, Draw.io) soient fonctionnels, nous avons rencontré quelques limitations :
- Difficulté à versionner proprement les diagrammes (formats binaires ou textuels difficiles à merger)
- Absence de validation automatique de la cohérence entre diagrammes
- Nécessité de maintenir manuellement la cohérence lorsqu'un élément change de nom

Ces limitations ont généré un surcoût de maintenance des modèles. L'utilisation d'un outil de modélisation plus intégré pourrait être envisagée pour la suite du projet.

---

## 8. Annexes

### 8.1 Liste des diagrammes produits

Ce rapport contient l'ensemble des diagrammes UML suivants, organisés par type de modélisation :

#### **Diagrammes de cas d'utilisation**
- **Diagramme de cas d'utilisation global** (section 3.3)  
  Représente l'ensemble des cas d'utilisation du système pour les acteurs Client et Administrateur

#### **Diagrammes d'activités**
- **Scénario 1 : S'authentifier** (section 4.1)  
  Modélise le processus d'authentification et de création de compte
  
- **Scénario 2 : Gérer le panier** (section 4.2)  
  Modélise le processus de gestion du panier d'achat
  
- **Scénario 3 : Gérer sa commande** (section 4.3)  
  Modélise le processus complet de passage de commande avec paiement
  
- **Scénario 4 : Gérer son compte** (section 4.4)  
  Modélise la gestion du profil utilisateur (client, administrateur et support)
  
- **Scénario 5 : Contacter le support** (section 4.5)  
  Modélise le processus de création d'un ticket de support
  
- **Scénario 6 : Gérer les produits** (section 4.6)  
  Modélise les opérations d'administration du catalogue produits
  
- **Scénario 7 : Gérer les clients** (section 4.7)  
  Modélise la gestion des comptes utilisateurs par l'administrateur
  
- **Scénario 8 : Consulter les statistiques** (section 4.8)  
  Modélise l'accès et l'exploitation des statistiques du site
  
- **Scénario 9 : Traiter les tickets** (section 4.9)  
  Modélise le traitement d'un ticket par le support

- **Scénario 10 : Traiter les commandes** (section 4.10)  
  Modélise le traitement d'une commande par le support

#### **Diagrammes de classes**
- **Diagramme de classes d'analyse** (section 5.2)  
  Représente la structure complète du système avec 11 classes métier et leurs relations

### 8.2 Glossaire des termes métier

| Terme | Définition |
|-------|-----------|
| **Acteur** | Entité externe (personne ou système) interagissant avec le système |
| **Administrateur** | Utilisateur disposant de droits étendus pour gérer le site |
| **Authentification** | Processus de vérification de l'identité d'un utilisateur |
| **Cardinalité** | Nombre minimum et maximum d'occurrences dans une relation entre classes |
| **Cas d'utilisation** | Description d'une fonctionnalité du système du point de vue utilisateur |
| **Catalogue** | Ensemble des produits et services proposés sur le site |
| **Client** | Utilisateur du site souhaitant consulter et acheter des services |
| **Commande** | Transaction d'achat validée par un client |
| **Héritage** | Relation entre classes permettant la réutilisation de propriétés |
| **Panier** | Conteneur temporaire de produits avant validation de commande |
| **Précondition** | État requis avant l'exécution d'un cas d'utilisation |
| **Postcondition** | État résultant après l'exécution d'un cas d'utilisation |
| **Produit** | Service numérique proposé à la vente sur le site |
| **Scénario alternatif** | Chemin d'exécution différent du scénario nominal |
| **Scénario nominal** | Déroulement idéal d'un processus sans erreur |
| **Session** | Période d'activité d'un utilisateur authentifié sur le site |
| **Statut** | État actuel d'une entité (commande, ticket, etc.) |
| **Support** | Service d'assistance aux utilisateurs du site |
| **Ticket** | Demande d'assistance créée par un client |
| **UML** | Unified Modeling Language - langage de modélisation standardisé |

### 8.3 Conventions de notation UML utilisées

#### **Diagrammes de cas d'utilisation**
- **Acteur** : représenté par un pictogramme en forme de bonhomme
- **Cas d'utilisation** : représenté par une ellipse contenant le nom du cas
- **Relation `<<include>>`** : indique qu'un cas d'utilisation en inclut un autre de manière obligatoire
- **Relation `<<extend>>`** : indique qu'un cas d'utilisation peut en étendre un autre de manière optionnelle

#### **Diagrammes d'activités**
- **Nœud initial** : cercle plein noir marquant le début du processus
- **Nœud final** : cercle avec un cercle plein à l'intérieur, marquant la fin du processus
- **Action** : rectangle arrondi contenant la description de l'action
- **Décision** : losange avec une condition et plusieurs branches de sortie
- **Fusion** : losange regroupant plusieurs flux en un seul
- **Barre de synchronisation** : barre horizontale pour les activités parallèles

#### **Diagrammes de classes**
- **Classe** : rectangle divisé en trois sections (nom, attributs, méthodes)
- **Classe abstraite** : nom de classe en italique
- **Attribut** : notation `nomAttribut : type`
- **Méthode** : notation `nomMethode(paramètres) : typeRetour`
- **Héritage** : flèche avec triangle vide pointant vers la classe parente
- **Association** : ligne reliant deux classes avec cardinalités
- **Cardinalités** : `0..1` (zéro ou un), `1` (exactement un), `0..*` (zéro ou plusieurs), `1..*` (un ou plusieurs)

### 8.4 Outils et technologies utilisés

#### **Outils de modélisation**
- **PlantUML** : génération de diagrammes UML à partir de code textuel
- **Draw.io** : création de diagrammes visuels interactifs
- **Visual Studio Code** : éditeur pour la rédaction du rapport en Markdown

#### **Outils collaboratifs**
- **Git / GitHub** : versionnement du rapport et des diagrammes
- **Discord** : communication en temps réel entre les membres de l'équipe
- **Markdown** : format de documentation léger et versionnable

#### **Technologies du projet**
- **Frontend** : Vite.js, HTML5, CSS3 (Tailwind CSS), JavaScript
- **Backend** : PHP (architecture custom), API REST
- **Base de données** : MySQL (à confirmer en phase de conception)
- **Serveur web** : Apache ou Nginx (à définir)

### 8.5 Références et ressources

#### **Documentation UML**
- OMG (Object Management Group). "Unified Modeling Language Specification", version 2.5.1
- Booch, G., Rumbaugh, J., Jacobson, I. "The Unified Modeling Language User Guide", 2nd Edition
- Fowler, M. "UML Distilled: A Brief Guide to the Standard Object Modeling Language", 3rd Edition

#### **Méthodologie**
- Larman, C. "Applying UML and Patterns: An Introduction to Object-Oriented Analysis and Design"
- Jacobson, I. "Object-Oriented Software Engineering: A Use Case Driven Approach"

#### **Développement web**
- Mozilla Developer Network (MDN) - Documentation HTML, CSS, JavaScript
- PHP Official Documentation - https://www.php.net/docs.php
- Vite.js Documentation - https://vitejs.dev/

### 8.6 Hypothèses et points à clarifier

#### **Hypothèses formulées**

Les hypothèses suivantes ont été retenues pour permettre la progression de l'analyse. Elles devront être validées avec les parties prenantes avant la phase de conception.

**Gestion des adresses**
- Hypothèse : chaque client dispose d'une seule adresse de facturation
- Alternative possible : permettre plusieurs adresses (livraison/facturation multiples)

**Calcul des statistiques**
- Hypothèse : les statistiques sont calculées en temps réel à chaque consultation
- Alternative possible : pré-calcul périodique avec système de cache

**Gestion du stock**
- Hypothèse : dans le contexte de services numériques, le stock est considéré comme illimité
- À clarifier : pertinence de la notion de stock pour des services numériques

**Système de paiement**
- Hypothèse : intégration d'une API de paiement tierce (Stripe, PayPal)
- À définir : modes de paiement acceptés, gestion des remboursements

**Suppression de produits**
- Hypothèse : les produits ne sont jamais réellement supprimés mais marqués comme "inactifs"
- Raison : préservation de l'intégrité des commandes historiques

#### **Points nécessitant clarification**

Les points suivants nécessitent des informations complémentaires :

1. **Exigences non fonctionnelles**
   - Nombre d'utilisateurs simultanés attendus
   - Temps de réponse maximal acceptable
   - Taux de disponibilité requis (SLA)

2. **Règles métier**
   - Politique de remboursement et d'annulation de commande
   - Durée de conservation des paniers abandonnés
   - Durée de validité des sessions utilisateur

3. **Aspects légaux**
   - Conformité RGPD pour la gestion des données personnelles
   - Mentions légales et CGV/CGU à intégrer
   - Conservation des données de commande (obligations comptables)

4. **Fonctionnalités optionnelles**
   - Système de parrainage ou programme de fidélité
   - Avis et notations des services
   - Newsletter et notifications par email

---

**Fin du rapport d'analyse et conception**

*Document rédigé dans le cadre du projet SAE de S3*  
*IUT - Département Informatique - 2e Année (2026)*  
