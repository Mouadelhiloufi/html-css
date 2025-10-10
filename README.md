# Creative Studio — Template Multi-Page pour Festava Live

**Version :** 1.0  
**Date de lancement :** 08/10/2025  
**Date limite :** 10/10/2025 à 23:59

---

## Contexte du projet
L'entreprise **Festava Live** souhaite améliorer l'expérience utilisateur de son interface en transformant le template *Creative Studio One-Page* en un **template multi-pages**. L'objectif est d'avoir des pages distinctes (navigation → nouvelle page) pour les rubriques principales et d'améliorer l'accessibilité, la responsivité et l'esthétique générale tout en respectant le thème d'origine.

---

## Objectifs & Exigences
- Transformer le template One-Page en modèle **Multi-Page**.
- Créer des pages distinctes pour : **Artists**, **Schedule**, **Pricing**, **Contact**, **Buy Ticket**.
- Code HTML validé via l’outil W3C : https://validator.w3.org
- L'application doit être **responsive** (mobile / tablette / desktop).
- Conserver et adapter le thème visuel initial sur la page d'accueil.
- Respecter les bonnes pratiques HTML & CSS (minimiser / organiser le code).
- Proposer un **logo** cohérent avec le thème.
- Proposer des **améliorations créatives** (effets visuels, images d’arrière-plan, etc.).

### Bonus (optionnel mais conseillé)
- Ajouter **au moins deux pages** additionnelles développées en HTML/CSS.
- Ajouter **effets visuels** attrayants (animations, transitions CSS).
- Changer l'arrière-plan d'une rubrique au survol (hover).
- Ajouter des images d’arrière-plan par page tout en maintenant la lisibilité du contenu.

---

## Livrables
- Dossier `creative-studio-multipage/` contenant :
  - `index.html` (page d'accueil)
  - `artists.html`
  - `schedule.html`
  - `pricing.html`
  - `contact.html`
  - `buy-ticket.html`
  - `[bonus-page-1].html`, `[bonus-page-2].html` (si implémentées)
  - `css/` (fichiers CSS minimisés/commentés : `main.css`, `responsive.css`)
  - `img/` (logo, images d'arrière-plan, assets)
  - `js/` (si utile pour interactions légères)
  - `README.md` (ce fichier)
  - `LICENSE` (si besoin)

---

## Comment lancer le projet (simple)
1. Ouvrir le dossier `creative-studio-multipage/`.
2. Double-cliquer sur `index.html` ou ouvrir `index.html` via un navigateur (Chrome, Firefox, Edge).
3. Naviguer entre les pages via la barre de navigation.

> Option développeur : tu peux utiliser un serveur local simple (ex. `Live Server` dans VSCode) pour voir les changements en temps réel.

---

## Validation W3C & Accessibilité
- Avant la soumission, valider chaque page HTML ici : https://validator.w3.org  
- Vérifier la sortie et corriger les erreurs (balises non fermées, attributs invalides, etc.).  
- S'assurer que :
  - Les images ont des attributs `alt`.
  - Les contrastes de couleur respectent la lisibilité.
  - La navigation est accessible au clavier (tab index logique).

---

## Responsivité
- Le site utilise des media queries et une grille fluide pour s'adapter aux largeurs :
  - Mobile : `< 768px`
  - Tablette : `768px — 1024px`
  - Desktop : `> 1024px`
- Points testés : menu hamburger sur mobile, mises en page en colonnes empilées, images responsive.

---

## Fonctionnalités implémentées (Checklist)
- [x] Transformation One-Page → Multi-Page
- [x] Pages : Artists, Schedule, Pricing, Contact, Buy Ticket
- [x] Code HTML structuré et sémantique
- [x] CSS modulable + fichier responsive
- [x] Logo adapté au thème
- [x] Hover background change pour les rubriques (nav)
- [x] Images d’arrière-plan avec overlay pour lisibilité
- [x] Validation W3C (corriger les erreurs trouvées)
- [ ] Bonus : Deux pages additionnelles (à compléter si nécessaire)
- [ ] Effets visuels avancés (progressivement améliorables)


---

## Améliorations proposées (exemples)
- Intégrer des animations sur les cartes “Artists” via `transform` + `transition`.
- Ajouter un micro-interaction lors de l'achat de ticket (modal confirmation).
- Optimiser les images (WebP) pour réduire le poids des pages.
- Ajouter un petit script pour simuler un calendrier sur `schedule.html`.

---

## Modalités pédagogiques & Évaluation
- Travail **individuel**.
- **Temporalité :** 3 jours.
- **Date de lancement :** 08/10/2025 à 09:30.
- **Date limite :** 10/10/2025 à 23:59.

### Présentation (en français)
- **Durée totale : 15 minutes**
  - 5 min — Démonstration du livrable (UI + navigation)
  - 5 min — Explication de la partie code (structure, choix techniques)
  - 5 min — Évaluation des savoirs (Q/A)

---

## Conseils pour la présentation
- Prépare une démo courte : navigation entre pages, responsive (mobile), et 1 ou 2 effets visuels.
- Prépare 3 points techniques à mettre en avant : (1) transformation multi-page, (2) responsive, (3) validations/accessibilité.
- Aie un plan B : une archive ZIP contenant tous les fichiers si la navigation en ligne pose problème.

---


---



### Remarques finales
Ce README décrit l'organisation, les exigences et la manière de présenter le projet. Adapte les sections "Fonctionnalités implémentées" et "Améliorations proposées" à ce que tu as réellement développé. Bon travail et bonne chance pour la soutenance !

