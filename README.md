# Pixel Aura — Frontend POS (Caisse) — Guide du projet (à lire en entier)

Message rapide avant de plonger (*Ibrahim*):
- On va vite. On reste simples, concrets. Vous devez comprendre le fonctionnement actuel (store ↔ device ↔ member) pour décider intelligemment côté UI/UX.
- On démarre par le POS Web (React). Le POS est l’app centrale: il récupère le menu (catalog) depuis l’API, permet de composer un panier, puis crée une commande, et on avance (tout ça depuis l'API).
- Kiosk/app packagée: on fera ça plus tard avec Youssef en Electron + Dotend et on le linkera vers api host sur un serveur et local (pour le offline). Pour vous: web only (React).

1) Concepts et relations
- Store (magasin): Restau/café/boutique. Pour faire bref, et être concorde avec le contexte actuel, Un store a un menu (catalog), des commandes, des membres d’équipe et va gérer tout l'eco système et ce qui va avec (planning, caisse, ventes, fermeture, etc...).
- Device (appareil): le pos/caisse/borne. Le device s’authentifie via un token (QR possible plus tard), pour le moment, on part sur un token statique (DEVICE_TOKEN dans .env). Chaque device est lié à un store.
- Store Member (membre d’équipe): caissier/manager/cuisiner/owner (pour une v1). Une fois le device reconnu, on sélectionne un member + PIN/code pour débloquer les modules (Menu, Orders, etc.).
- POS: l’app web sur l’appareil. Le POS est lié à un store (via le device) et un store member (via la sélection + PIN). Le POS permet de naviguer dans le menu (catalog), composer des paniers, créer des commandes, voir l’historique, etc.

2) Phase 0 (setup + accès)
- Créer le projet React (TS, Vite) + routing + état global. Web uniquement.
- Auth du device: deux modes UI (Scan QR / Entrer le token). Pour V1, commencer par “Entrer le token” c’est suffisant; QR peut venir plus tard.
*Vous pouvez passer cette étape carrément*
- Après auth device: accéder au Hub.
- Sur le Hub: sélectionner un store member (dropdown) + PIN/code. À vous d’estimer si c’est un modal obligatoire juste après l’auth device, ou un module “Team” sur le Hub. Choix libre, mais expliquez votre décision et restez cohérents fonctionnellement.
*Et vous pouvez passer cette étape aussi, mais idéalement, on la fait pour de vrai, vu que la priorité est au hub, gestion des menus et commandes.*

3) Hub (écran d’accueil)
- On parle de “modules”.
- Modules de base à afficher:
    - Menu (catalog): navigateur de catalogue pour créer des paniers.
    - Orders: nouvelles commandes, commandes en cours, historique.
    - Team: choix du store member (et plus tard petites gestions).
    - Settings: paramètres device (langue, etc.).
- Allez plus loin (inspiration POS de référence):
    - Planning/Emploi du temps (plus tard)
    - Service Mode (Sur place / À emporter / Livraison)
    - Drafts/Brouillons
    - Refund/Annulations (plus tard)
    - Discounts/Remises (plus tard)
    - Customers/Fidélité (plus tard)
    - Reports (plus tard)
    - Cash Drawer / Shift / Z/X reports (plus tard)
    - KDS/Imprimantes (plus tard)
    - Sync Status / Support
- Je compte sur vous pour consulter les références (HubRise, Clyo Systems, Splash360, IOUWON) et proposer la liste de modules initiale la plus pertinente. Documentez votre proposition.
*jvous conseille clyo systems qui ont mis leur pos en ligne et hubrise qui propose une api similaire à la notre, et splash360 ou iouwon pour leur menu front end.*

4) Catalogue et panier
- Catalogue (lecture): Catégories → Produits → Variantes/Options/Ingredients.
- OptionsList/Options/Ingredients sont des entités indépendantes pouvant être attachées aux produits ou variantes. Comprenez et respectez ce modèle.
- Panier: dynamique (add/remove/update) + persistant (localStorage). Pas de statique.
*(sinon ça me coutera beaucoup en perf si je dois tout recalculer à chaque fois en backend)*
- Calculs: le backend est source de vérité pour les totaux. Côté front, vous pouvez afficher une estimation, mais l’ordre final et ses montants viennent de l’API.
*(Le backend gère les taxes, remises, prx total, ex: commande terminée, vous envoyez le panier avec une requête POST /orders, et l’API vous répond avec l’ordre complet, incluant les montants finaux.)*

5) Commandes et paiements *Risque d'être update, j'ai pas encore terminé, je vous tiens au courant*
- Création de commande: on envoie le panier → API crée l’order.
- Statuts: pending → confirmed (paiement). On intègre PayPart la semaine prochaine. Pour l’instant, pas d’intégration paiement côté front.
- Gestion : historique commandes (filtres date/statut), ainsi que les commandes pending, confirmed, preparing, ready, completed, cancelled.
*Je laisse votre inspiration pour le moment vu que j'ai pas terminé mais ça va pas tarder, j'essaye de bien faire les choses vu que les commandes c'est le coeur du système.*

6) Variables d’environnement (Frontend)
   Dans votre .env à la racine du projet frontend, mettez:
- STORE_SKU=
- DEVICE_TOKEN=
- DEVICE_FINGERPRINT=
- API_URL=http://127.0.0.1/api/v1

Avec Vite, exposez-les en VITE_* (voir .env.example fourni). Utilisez VITE_API_URL comme base d’URL.

7) Travailler sans installer l’API (Mock)
- Vous n’avez pas besoin de docker/l’API locale pour commencer.
- Importez openapi/openapi.yaml dans un Mock Server (Postman/Stoplight/Prism).
- Pointez VITE_API_URL vers le mock (ex: http://localhost:4010/api/v1).
- Si vous avez besoin de données: utilisez le prompt “DevData” (voir docs/frontend/DEVDATA_PROMPT.md) pour générer des JSON cohérents (menus, catégories, items, variants, options, ingredients, cart, orders).
- Sinon, vous pouvez check tout les fichiers open api swagger dans le repo de l'api, fournir ça à des IA pour générer des données en JSON que vous pourrez utiliser dans votre mock, plus simple.

8) Nommage et langage commun
- “Hub” = écran d’accueil modules.
- “Menu” = navigation catalogue.
- “Orders” = nouvelles commandes, en cours, historique.
- “Team” = sélection du store member (+ PIN).
- “Settings” = paramètres device.

9) Appels API — moments clés
- [API](./docs/FRONT-API-GUIDE.md)

10) Collaboration
- Branches: main (stable), feature/pos-<feature>.
- Commits courts, descriptifs.
- Je vais review/merge. On fait des points réguliers. Proposez, argumentez, livrez petit et souvent ça va nous aider à mieux avancer ensemble et s'entendre.

11) Références (à étudier vraiment)
- HubRise (catalogue, intégrations)
- Clyo Systems (POS)
- Splash360
- IOUWON: https://www.iouwon.fr/
  Prenez des captures, listez les modules, croisez avec nos besoins, proposez une v1 intelligente.
  [REFERENCES](./docs/REFERENCES.md)

Livrables immédiats
- Phase 0 complète: projet React prêt, Auth Device (token d’abord), Hub, sélection store member (modal ou module), Mock branché, navigation jusqu’au module Menu.
- Proposition écrite des modules du Hub (avec inspirations).
- Démo: navigation fluide + sélection member + affichage menu mock (catégories -> produits).

ça va le faire inshallah.