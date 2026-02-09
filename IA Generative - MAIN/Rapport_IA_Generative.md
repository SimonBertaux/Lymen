# Rapport SAÉ 301 - Exploitation d'un outil d'IA générative

**Groupe de TD :** G2 eq01   
**Membres du groupe :** Swann Patissier, Titouan Jego, Simon Bertaux, Loucas Lebeaupin, Max Poëdras   
**Date :** 13 janvier 2026

---

## 1. Description de la tâche sélectionnée

### 1.1 Ressource concernée

**Ressource :** R3.10 - Initiation à l'IA générative

### 1.2 Description de la tâche

La tâche consiste à implémenter un système de dark mode (mode sombre) pour l'ensemble du site web du projet SAÉ. Cette fonctionnalité permet aux utilisateurs de basculer entre un thème clair et un thème sombre, améliorant ainsi l'expérience utilisateur et réduisant la fatigue oculaire lors d'une utilisation prolongée.

### 1.3 Objectifs de la tâche

- Étendre le dark mode initialement créé sur la page "Mon profil" à l'ensemble des pages du site web
- Développer des scripts JavaScript permettant de basculer dynamiquement entre le mode sombre et le mode clair
- Assurer la cohérence visuelle du dark mode sur toutes les pages du site
- Persister le choix de l'utilisateur (sauvegarde de la préférence du thème)

---

## 2. Niveau d'avancement avant l'exercice

Avant l'utilisation de l'IA, nous avions implémenté le dark mode uniquement sur la page "Mon profil" avec les styles CSS et la logique JavaScript de base. Il restait à étendre cette fonctionnalité aux autres pages, créer un système centralisé réutilisable et gérer la persistance du choix utilisateur.

**Difficultés identifiées :** Hétérogénéité des pages, gestion de la persistance (localStorage), création de scripts modulaires, adaptation des composants spécifiques et cohérence visuelle globale.

---

## 3. Outil IA utilisé

**Outil :** GitHub Copilot

Copilot est l'IA intégrée de VSCode, ainsi que celle principalement utilisée dans le module R3.10.

**Justification du choix :** Intégration native dans notre environnement de développement (VSCode), accès au contexte du projet, et spécialisation web (HTML/CSS/JavaScript).

---

## 4. Exploitation de l'IA pour la tâche

### 4.1 Méthodologie

Notre approche s'est articulée en 5 phases : (1) Présentation du contexte et du code existant, (2) Dialogue itératif via le mode chat, (3) Génération de code guidée avec contraintes précises, (4) Tests et ajustements, (5) Documentation du code généré.

### 4.2 Tâches réalisées avec l'IA

#### 4.2.1 Service JavaScript de gestion du thème

**Objectif :** Créer un service centralisé pour gérer le basculement entre thèmes, détecter la préférence système, sauvegarder dans le localStorage, et mettre à jour automatiquement les éléments UI.

**Prompts clés :**
- "Créer un service JavaScript pour gérer le dark mode avec détection préférence système, localStorage et gestion des toggles/logos"
- "Créer une classe singleton qui s'initialise automatiquement"
- "Ajouter une méthode pour mettre à jour les logos selon le thème actif"

**Résultat :** Classe `ThemeService` complète avec architecture singleton, méthodes `init()`, `getTheme()`, `applyTheme()`, `toggle()`, gestion localStorage, détection via `matchMedia`, système d'événements custom, documentation JSDoc.

#### 4.2.2 Extension CSS avec dark mode

**Objectif :** Créer une palette de couleurs cohérente pour le dark mode avec variables CSS personnalisées et classe `.dark`.

**Prompts clés :**
- "Étendre global.css pour supporter le dark mode avec Tailwind CSS et variables personnalisées"
- "Organiser les variables CSS pour basculement automatique avec classe 'dark'"

**Résultat :** Palette complète avec backgrounds et textes pour le mode sombre, couleurs d'accent légèrement ajustées, basculement automatique via classe `.dark` sur `<html>`.

### 4.3 Itérations

4 itérations majeures : (1) Auto-initialisation pour synchronisation entre pages, (2) Méthode `updateLogos()` pour changement automatique, (3) Ajustement des contrastes (WCAG AA), (4) Méthode `updateThemeUI()` pour synchroniser les toggles.

---

## 5. Retour d'expérience et analyse critique

### 5.1 Résultats

**Positifs :** Gain de temps d'environ 3-4h, code de qualité professionnelle (ES6+, singleton, JSDoc), architecture cohérente, gestion robuste (préférence système, persistance), apprentissage accéléré (matchMedia API, custom events), code maintenable.

**Négatifs :** Adaptation nécessaire aux spécificités, premières propositions trop génériques, validation systématique requise, compréhension incomplète du contexte global, itérations multiples.

**Comparaison :** 

| Critère | Sans IA | Avec IA |
| ------- | ------- | ------- |
| Temps | 5-6h | ~2h  |
| Qualité | Variable | Satisfaisante |
| Compréhension | Approfondie | Peu profonde |

### 5.2 Approche critique

**Points forts :** Contextualisation progressive, approche itérative, division en sous-tâches, dialogue constructif, validation systématique.

**Points faibles :** Documentation initiale insuffisante, absence de tests automatisés, exploration limitée des alternatives, accessibilité à améliorer, performance non mesurée.

**Difficultés :** Prompts imprécis au début, contexte limité, quelques suggestions obsolètes, manque de vision d'ensemble.

### 5.3 Démarche CRISTAL

**Critique :** Adoption progressive d'une posture critique après les premiers problèmes. Validation systématique, analyse des choix techniques, revue de code en équipe.

**Responsable :** Conscience du risque de dépendance, pas de divulgation à l'IA de données provenant de notre base de données.

**Intègre :** Respect des consignes, documentation du code et description des actions dans ce rapport.

**Sobre :** Utilisation de Copilot (outil le plus adapté dans notre contexte), réflexion prolongée avant d'écrire un prompt.

**Transparent :** Commentaires dans le code, conservation des prompts, description des actions précises de l'IA dans ce rapport.

**Autonome :** Confiance partielle accordée à l'IA, pas d'utilisation pour d'autres tâches que celles prévues.

**Libre (et Créatif) :** Ajustements effectués derrière le travail de l'IA, vérification du travail par plusieurs membres du groupe.

### 5.4 Recommandations

**Générales :** Planification claire, contexte riche, division en étapes, itération, combinaison avec documentation officielle, posture critique systématique.

**Bonnes pratiques :** Prompts structurés, exemples concrets, questions de compréhension, validation incrémentale, documentation synchrone, apprentissage actif.

**Erreurs à éviter :** Confiance aveugle, prompts vagues, copier-coller systématique, ignorer les erreurs, négliger tests/accessibilité/sécurité, sur-dépendance, divulgation de données privées/confidentielles.

**Améliorations futures :** Génération systématique de tests, revue de code assistée, documentation automatique, analyse de performance, accessibilité proactive, exploration d'architectures alternatives.

---

## 6. Conclusion

L'utilisation de GitHub Copilot pour implémenter le dark mode a été très positive. **Résultats :** implémentation complète en ~2h (vs 5-6h), code professionnel, découverte d'API modernes. L'IA s'est révélée être un **partenaire de développement** qui accélère la production, facilite l'apprentissage, mais nécessite validation et posture critique.

**Apports au projet :** Sur le plan technique (qualité, robustesse, standards modernes, maintenabilité), pédagogique (patterns de conception, compréhension, confiance) et organisationnel (respect des délais, ressources libérées, collaboration facilitée).

**Perspectives :** Intégration continue de l'IA pour tâches répétitives, développement d'une méthodologie adaptée. Applications futures : tests automatisés, refactoring, documentation, accessibilité, performance. Cette SAÉ confirme que l'IA est un outil puissant qui, utilisé avec discernement, améliore productivité et apprentissage, tout en nécessitant de nouvelles compétences : conception d'architectures, prompt engineering, esprit critique, et compréhension des concepts fondamentaux.

---

## Annexes

### Annexe A : Exemples de prompts

- "Créer un service JavaScript pour gérer le dark mode avec détection préférence système, localStorage et gestion des toggles/logos"
- "Créer une classe singleton qui s'initialise automatiquement"
- "Étendre global.css pour supporter le dark mode avec Tailwind CSS et variables personnalisées"
- "Organiser les variables CSS pour basculement automatique avec classe 'dark'"

### Annexe B : Extraits de code généré

```javascript
// ThemeService - Application du thème
applyTheme(theme) {
    this.currentTheme = theme;
    if (theme === this.THEME_DARK) {
        document.documentElement.classList.add('dark');
    } else {
        document.documentElement.classList.remove('dark');
    }
    this.updateThemeUI();
}
```

```css
/* Variables dark mode */
.dark {
  --color-background-50: #040c24;
  --color-text-50: #e4e6e8;
}
```

---
