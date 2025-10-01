# Roadmap Frontend POS (Web React)

Contexte
- Web only (React) pour démarrer. Le kiosque/app packagée viendra plus tard (Electron/Tauri) avec un autre dev.
- On doit avancer vite: priorité au Hub, Catalogue (Menu) et Orders.

Phase 0 — Setup + Accès (auth optionnelle pour aller plus vite)
- Init React (TS, Vite), routing, state global.
- .env: renseigner STORE_SKU, DEVICE_TOKEN, DEVICE_FINGERPRINT, API_URL. Exposer en VITE_* (voir .env.example).
- Auth Device:
    - V1 “Entrer le token” (QR plus tard).
    - OPTIONNEL: vous pouvez bypass l’écran et lire directement VITE_DEVICE_TOKEN pour avancer.
    - Vérifier device avec GET /v1/me (mock).
- Hub (modules):
    - Modules visibles: Menu, Orders, Team, Settings, Planning (placeholder).
    - Allez voir les références (HubRise, Clyo, Splash360, IOUWON) et proposez d’autres modules pertinents.
- Sélection Store Member:
    - Dropdown + PIN.
    - OPTIONNEL: vous pouvez bypass au début (membre fictif), mais idéalement on l’implémente.

Phase 1 — Catalogue (lecture)
- Catégories → Produits → Variantes/Options/Ingredients (options/ingredients sont indépendants et attachables).
- Détail produit: variants + groups d’options (min/max) + ingredients → ajouter au panier.

Phase 2 — Panier (localStorage)
- Cart dynamique: add/remove/update.
- Persistance localStorage.
- Totaux front = estimation d’affichage; le backend reste source de vérité (taxes/remises/total).

Phase 3 — Commande (Checkout)
- POST /v1/orders depuis le panier.
- Réponse: order avec montants officiels et statut initial pending (paiement plus tard → confirmed).

Phase 4 — Orders (en cours & historique)
- Liste et détail.
- Statuts cibles: pending, confirmed, preparing, ready, completed, cancelled (à brancher quand l’API est prête).

Transverses
- Media: imageUrl sur catégories/produits (thumbnails en liste, lazy-load sûr).
- Résilience: erreurs réseau claires; retry au checkout.
- Logs dev: propres pour debug API.

# Phase 0 — Tâches immédiates

- Init React (TS, Vite), routing: /auth, /hub, /menu, /orders, /team, /settings.
- Intégrer .env (voir frontend/.env.example) et lecture VITE_API_URL, VITE_DEVICE_TOKEN, etc.
- Écran Auth Device (Token d’abord):
  - UI “Entrer le token”.
  - Appel GET /v1/me (mock) → si OK, stocker contexte device et aller /hub.
- Hub:
  - Afficher modules: Menu, Orders, Team, Settings, Planning (placeholder).
  - Lien vers /team.
- Team (Store Member):
  - Liste members (mock) → dropdown.
  - PIN → vérification → session membre (front) → modules actifs.
  - Décider: modal au démarrage ou module séparé.
- Menu (Catalogue - lecture):
  - /v1/menus/active → /v1/categories → liste.
  - Sélection catégorie → /v1/items?category_id=…
  - Détail produit (variants, options min/max, ingredients).
- Panier (localStorage):
  - Ajouter ligne (qty, variant, options, ingredients).
  - Update qty / remove.
  - Estimation totaux front (backend = source de vérité).
  - Préparer “Checkout” (appel /v1/orders).

et bien sûr je vais update ça au fur et à mesure que j'avance dans le dev de l'api, et que je finisse les orders, et bien sûr votre travail aussi.