# Présentation orale — Implémentation de design patterns (Lymen Studio)

Introduction 
Lymen Studio est une application web de services créatifs (backend PHP + frontend Vite). Pour améliorer la qualité, la maintenabilité et la testabilité, nous avons appliqué quatre design patterns : Repository, Factory, Strategy et Observer.

Qu'est‑ce que Lymen Studio ?  
- Plateforme de services créatifs (utilisateurs, catalogue, commandes, profils, paiements).  
- Architecture modulaire par feature (ex. `Features/Auth`, `Features/Orders`, `Core`).  
- Tech stack : PHP 8+, PDO pour la DB, frontend Vite/JS.

Design patterns utilisés (liste)  
- Repository  
- Factory  
- Strategy  
- Observer

1) Repository Pattern
- Type : pattern d'accès aux données / pattern structurel (touche aussi à l'architecture de la couche persistence).
- Intent : séparer la logique métier de la persistance en fournissant une interface stable pour CRUD et requêtes métiers.
- Participants : interface Repository, implémentation concrète (ex. `UserRepository`), entité / modèle (`Features/Auth/Models/User`), couche DB (`Core/Database`).
- Où implémenté : `Features/Auth/Repositories/UserRepository` (exemples similaires pour d'autres entités).
- Avantages : découplage de la couche DB, facilité de tests (mocks/fakes), centralisation des requêtes SQL, possibilité de remplacer la source de données sans modifier la logique métier.
- Inconvénients : sur-abstraction si la couche est triviale ; coût de maintenance si les repositories deviennent trop nombreux.
- Quand l'utiliser : si l'application manipule des entités persistées, que l'on veut tester la logique métier sans accès à la DB, ou quand plusieurs sources de données doivent coexister.

2) Factory Pattern (ServiceFactory)
- Type : pattern de création (creational).
- Intent : centraliser la création d'objets complexes et gérer le cycle de vie (ex. singletons internes, injection de dépendances simples).
- Participants : factory / service locator (`Core/ServiceFactory`), produits (services comme `AuthService`, `ProfileService`).
- Où implémenté : `Core/ServiceFactory` (méthodes `createAuthService()`, `createProfileService()`, méthode générique `create()`), utilisé dans les endpoints (`api/...`).
- Avantages : simplifie la gestion des dépendances, évite l'instanciation dispersée, facilite le partage d'instances et le mocking en tests (réinitialiser la factory ou vérifier `hasInstance`).
- Inconvénients : peut devenir un service locator si surutilisé (masque les vraies dépendances), rend l'injection explicite moins claire.
- Quand l'utiliser : pour centraliser la création de services réutilisés, surtout dans une application sans conteneur d'injection de dépendances complet.

3) Strategy Pattern (paiements)
- Type : pattern comportemental (behavioral).
- Intent : définir une famille d'algorithmes interchangeables encapsulés dans des classes distinctes et utilisables via une interface commune.
- Participants : interface `PaymentStrategy`, implémentations concrètes (`PayPalPaymentStrategy`, `CreditCardPaymentStrategy`, `ApplePayPaymentStrategy`), contexte (`PaymentContext`).
- Où implémenté : `Core/Strategy/PaymentStrategy` + `Core/Strategy/Strategies/*`, utilisé par `Features/Orders/Services/OrderService`.
- Avantages : supprime les if/switch, respecte Open/Closed (ajout d'une stratégie = nouvelle classe), facilite les tests unitaires isolés.
- Inconvénients : multiplication des classes si trop de variantes très proches ; complexité structurelle supplémentaire.
- Quand l'utiliser : lorsque plusieurs variantes d'un même comportement existent et doivent être sélectionnables à l'exécution ou testables individuellement.

4) Observer Pattern (événements)
- Type : pattern comportemental (behavioral).
- Intent : permettre à des objets (observateurs) de s'abonner à des événements émis par un sujet sans coupler l'émetteur aux récepteurs.
- Participants : gestionnaire d'événements / subject (`Core/Observer/EventManager`), observateurs (`LogObserver`, `NotificationObserver`), émetteurs (services comme `AuthService`, `OrderService`).
- Où implémenté : `Core/Observer/EventManager` (singleton) + observateurs dans `Core/Observer/Observers`.
- Avantages : découplage fort entre logique principale et actions secondaires (logs, notifications, analytics), extensibilité facile (ajout d'observateurs sans modifier l'émetteur), bonne testabilité des réactions.
- Inconvénients : flux d'exécution moins explicite, difficulté de traçabilité si beaucoup d'observateurs, risques de dépendances implicites entre observateurs.
- Quand l'utiliser : pour notifications cross-cutting (log, email, statistiques) où on veut éviter d'alourdir le service métier avec des responsabilités secondaires.

Conclusion 
Ces quatre patterns combinés rendent l’application plus modulaire, testable et maintenable : le Repository isole la persistence, la Factory centralise et réutilise les services, la Strategy rend les algorithmes interchangeables, et l’Observer découple la réaction aux événements. Ensemble, ils améliorent la lisibilité du code et facilitent l’évolution du projet.

