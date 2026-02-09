# R3.07 — SQL dans un langage de programmation *(Nassim Hadj-Rabia)*

---

## Objectif

Dans cette partie du projet, vous devez **mettre en place la base de données**, comprenant :

- la **description des tables**,  
- les **contraintes statiques**,  
- les **contraintes dynamiques (triggers)**.

Vous devrez également **développer les services sous forme de procédures stockées**, avec :

- Oracle  
- ou un autre SGBD relationnel.

---

## Accès aux données

L’accès à la base de données depuis la couche supérieure se fera :

- par **appel aux procédures stockées**.

Vous devrez aussi exploiter **les métadonnées du SGBD** afin de réaliser les opérations **CRUD standard**, ce qui implique :

- **une seule fonction PHP par opération CRUD**,  
  basée sur les métadonnées de la base.

---

## Résumé

- Mise en place du schéma BD  
- Ajout de contraintes (statiques + triggers)  
- Développement des procédures stockées  
- Couche applicative en PHP qui appelle ces procédures  
- Utilisation des métadonnées pour générer les opérations CRUD
