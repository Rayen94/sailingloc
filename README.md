# SailingLoc

Plateforme full-stack de location de bateaux entre particuliers, avec espaces visiteur, locataire, propriétaire et administrateur.

## Fonctionnalités

- Catalogue public avec filtres, fiches bateaux et avis.
- Optimisations SEO MVP : titres/metas dynamiques, fiches bateaux avec slugs, robots.txt, sitemap.xml et pages privées en noindex.
- Mot de passe oublié avec jeton haché en base et envoi Brevo configurable.
- Authentification JWT avec rôles `tenant`, `owner`, `admin`.
- Réservations, acceptation propriétaire, paiement simulé et intégration Stripe Checkout optionnelle.
- Back-office admin : utilisateurs, bateaux, réservations, avis, documents, paiements, signalements, journal d'actions.
- Upload local réel pour images de bateaux et documents propriétaire.
- Swagger/OpenAPI, tests API, E2E Playwright, Docker, CI GitHub Actions.

## Équipe

Projet de l'École DSP (2024-2026), réalisé par l'agence fictive Pandawan :

- Jean Christophe AROUNASSALAM : responsable analyse et stratégie ;
- Rayen SAAD : responsable conception et gestion de projet ;
- Jylane ABDESSEMED : développeur full stack.

Site en ligne : [https://dsp-dev-o24a-g6-fr.onrender.com](https://dsp-dev-o24a-g6-fr.onrender.com)

## Prérequis

- Node.js 24 (version indiquée dans `.nvmrc` ; Node 22 accepté, Node 20 n'est plus maintenu) ;
- MongoDB local, MongoDB Atlas ou Docker ;
- k6 pour les tests de charge (facultatif).

## Branches Git

| Branche | Rôle | Mise en ligne |
| --- | --- | --- |
| `prod` | Version en production, protégée : on n'y fusionne que depuis `preprod` | Site Render de production |
| `preprod` | Version de recette, vérifiée par le client avant la production | Service Render de préproduction |
| `dev` | Intégration des fonctionnalités et corrections en cours | Aucune |
| `feature/...`, `fix/...` | Une branche par fonctionnalité ou correction, créée depuis `dev` | Aucune |
| `hotfix/...` | Correction urgente, créée depuis `prod`, puis reportée dans `dev` | - |

## Quick Start

Terminal backend :

```bash
cd server
npm install
npm run seed
npm run dev
```

Terminal frontend :

```bash
cd client
npm install
npm run dev
```

Ouvrir [http://localhost:5173](http://localhost:5173).

## Variables d'environnement

Créer `server/.env` :

```env
NODE_ENV=development
PORT=5000
MONGO_URI=mongodb://127.0.0.1:27017/sailingloc
JWT_SECRET=change_this_secret
JWT_EXPIRES_IN=7d
CLIENT_URL=http://localhost:5173
VITE_TURNSTILE_SITE_KEY=your_cloudflare_turnstile_site_key
TURNSTILE_SECRET_KEY=your_cloudflare_turnstile_secret_key
FRONTEND_URL=http://localhost:5173
SERVER_URL=http://localhost:5000
EMAIL_PROVIDER=brevo
EMAIL_MODE=api
EMAIL_ENABLED=false
EMAIL_LOG_ONLY=true
BREVO_API_KEY=your_brevo_api_key
BREVO_API_URL=https://api.brevo.com/v3/smtp/email
EMAIL_API_TIMEOUT_MS=15000
BREVO_SMTP_HOST=smtp-relay.brevo.com
BREVO_SMTP_PORT=587
BREVO_SMTP_SECURE=false
BREVO_SMTP_USER=your_brevo_smtp_login
BREVO_SMTP_PASS=your_brevo_smtp_key
EMAIL_FROM_NAME=SailingLoc
EMAIL_FROM_ADDRESS=contact@sailingloc.fr
EMAIL_REPLY_TO=contact@sailingloc.fr
UPLOAD_DIR=uploads
MAX_FILE_SIZE_MB=5
RATE_LIMIT_WINDOW_MS=900000
RATE_LIMIT_MAX=200
LOG_LEVEL=debug
```

Pour la production, voir `.env.production.example` et [docs/PRODUCTION.md](docs/PRODUCTION.md).

## SEO / SSR

SailingLoc est une SPA React/Vite rendue côté client. Le projet ne met pas en place un vrai SSR : le HTML source initial contient principalement le conteneur React, puis le contenu est rendu par JavaScript.

Des mitigations SEO ont été mises en place pour le MVP : `react-helmet-async`, titles/metas par page, fiches bateaux avec slugs, JSON-LD, `robots.txt`, `sitemap.xml` et `noindex` sur les zones privées. Voir [docs/SEO.md](docs/SEO.md) et [docs/SEO_SSR_AUDIT.md](docs/SEO_SSR_AUDIT.md).

Les fiches bateaux publiques utilisent des URLs lisibles :

```text
/boats/hanse-455-marseille
```

Les anciennes URLs par identifiant MongoDB restent acceptées par l'API et redirigent côté frontend vers le slug quand il existe.

Commandes utiles après import ou correction de données :

```powershell
cd server
npm run backfill:slugs
npm run generate:sitemap
```

## Brevo API sur Render

Les e-mails transactionnels de SailingLoc utilisent l'API Brevo par défaut sur Render, car l'API HTTPS passe par le port 443 et évite les timeouts SMTP possibles sur certains hébergements. SMTP reste disponible en fallback avec `EMAIL_MODE=smtp`. Les identifiants ne doivent jamais être écrits dans le code ni envoyés au frontend.

Variables à ajouter dans Render :

```env
EMAIL_PROVIDER=brevo
EMAIL_MODE=api
BREVO_API_KEY=your_brevo_api_key
BREVO_API_URL=https://api.brevo.com/v3/smtp/email
EMAIL_API_TIMEOUT_MS=15000
BREVO_SMTP_HOST=smtp-relay.brevo.com
BREVO_SMTP_PORT=587
BREVO_SMTP_SECURE=false
BREVO_SMTP_USER=your_brevo_smtp_login
BREVO_SMTP_PASS=your_brevo_smtp_key
EMAIL_FROM_NAME=SailingLoc
EMAIL_FROM_ADDRESS=contact@sailingloc.fr
EMAIL_REPLY_TO=contact@sailingloc.fr
CLIENT_URL=https://dsp-dev-o24a-g6-fr.onrender.com
SERVER_URL=https://dsp-dev-o24a-g6-fr.onrender.com
EMAIL_ENABLED=true
EMAIL_LOG_ONLY=false
```

En local, garder `EMAIL_ENABLED=false` ou `EMAIL_LOG_ONLY=true` pour tester sans envoyer de vrais e-mails.

Note sur l'adresse IP et l'expéditeur autorisé (Brevo) : l'application ne peut pas valider automatiquement un domaine, un expéditeur ou une IP dans Brevo. Ces réglages se font manuellement dans le dashboard Brevo. En mode API, la connexion sortante utilise HTTPS 443, mais l'expéditeur/domaine doit quand même être vérifié dans Brevo.

## Intégration du paiement Stripe

SailingLoc conserve le paiement simulé pour la démonstration, et peut utiliser Stripe Checkout pour un paiement réel de réservation. La version Render peut fonctionner sans webhook : après le retour Stripe sur `/payment/success`, le frontend appelle le backend, et le backend vérifie la session avec la clé privée Stripe avant de confirmer la réservation.

Variables à configurer :

```env
PAYMENT_MODE=simulated
STRIPE_ENABLED=false
STRIPE_SECRET_KEY=sk_test_xxx
STRIPE_PUBLISHABLE_KEY=pk_test_xxx
VITE_STRIPE_PUBLISHABLE_KEY=pk_test_xxx
STRIPE_CURRENCY=eur
CLIENT_URL=http://localhost:5173
SERVER_URL=http://localhost:5000
```

## Corrections de qualité pour la soutenance

- SEO dynamique via `react-helmet-async`.
- Titres, descriptions, Open Graph, Twitter Cards et canoniques par page.
- Fiches bateaux avec SEO dynamique, H1 spécifique et JSON-LD.
- URLs bateaux par slug sans accents ni caractères spéciaux, avec fallback ID.
- Pages admin/propriétaire/légales en `noindex`.
- Suppression de compte implémentée en soft delete/anonymisation.
- Calendrier de réservation clarifié : disponible, indisponible, sélectionné, aujourd'hui.
- Scripts de tests API, couverture, validation DB, validation déploiement et k6.

## Corrections du rattrapage (octobre 2026)

- RGPD : Google Tag Manager n'est chargé qu'après l'accord cookies (avant : chargé pour tout le monde).
- Paiement : bascule vers le paiement simulé quand Stripe n'est pas configuré.
- Droits : l'administrateur peut accepter ou refuser une réservation.
- Sécurité : Node 24, Multer 2, Morgan 1.12, Nodemailer 10, `npm audit fix` (0 faille en production côté serveur) ;
  réglage `TRUST_PROXY` pour le limiteur de requêtes ; données de démonstration désactivées par défaut en production.
- Accessibilité et SEO : contrastes, lien d'évitement, titres, textes alternatifs, une seule meta description
  (Lighthouse : 100/100 en accessibilité et en SEO sur l'accueil et la page Bateaux, rapports dans `docs/reports/lighthouse`).
- Performance : compression gzip, cache de la liste des bateaux limité, index MongoDB.
- Tests (relancés le 14/10/2026 avec Node 24) : 60 tests serveur (couverture 80 % des lignes), 19 tests
  unitaires du site avec Vitest, 13 tests E2E réussis sur Chromium (Firefox et WebKit configurés, lancés par
  la CI dès que les branches sont sur GitHub), campagne de tests de charge k6
  (`load-tests/results/2026-10-08-local`). Rapports dans `docs/reports`.
- SEO : une adresse inconnue renvoie un vrai code 404 (avant : 200).
- Accueil et connexion : chiffres clés calculés depuis la base (`GET /api/boats/stats`), seuls les vrais avis
  publiés sont affichés, accroche vérifiable (avant : chiffres, avis et « n°1 en France » écrits dans le code).
- Paiement : paramètre Stripe `payment_method_types` retiré (supprimé par l'API Stripe du 2026-09-30).
- Textes : accents corrigés dans les messages du site, des e-mails et de la facture PDF.
- Maintenance : Dependabot, audit de sécurité dans l'intégration continue, modèles de tickets GitHub.

## Mise à jour de sécurité (décembre 2026)

- Le 01/12/2026, l'audit de sécurité de l'intégration continue bloquait sur de nouvelles failles de gravité haute ou critique.
- Serveur : Mongoose 8.24.12 et cross-spawn 7.1.2.
- Site : React Router 7.18.7 (ses failles n'étaient corrigées que dans la version 7), cross-spawn 7.1.2.
- Résultat : `npm audit --omit=dev --audit-level=high` ne trouve plus aucune faille haute ou critique,
  côté serveur comme côté site. Restent quelques failles « modérées » sans correctif compatible (glob,
  minimatch, i18next), qui ne bloquent pas l'intégration continue.
- Tests relancés après la mise à jour : 60 tests serveur, 19 tests Vitest, 13 tests E2E sur Chromium,
  lint, vérification du format et construction du site, tous réussis.
- Le 14/12/2026, l'audit a signalé des failles critiques dans le pilote MongoDB utilisé par Mongoose 8.
  Elles ne sont corrigées que dans le pilote 7.9, donc dans Mongoose 9 : passage à Mongoose 9.13.4.
  Seul changement dans le code : le hook qui chiffre le mot de passe (`User.js`) n'utilise plus `next()`,
  que Mongoose 9 ne permet plus. Les 60 tests serveur réussissent.

## Commandes de validation

```powershell
npm run build
npm run test
npm run test:coverage
npm run test:e2e
npm run validate:db
npm run validate:deploy
```

## Tests de charge k6

```powershell
npm run load:constant
npm run load:spike
npm run load:stress
npm run load:bookings
npm run load:payments
```

Les scénarios lourds (10 000 utilisateurs pendant 24 h, puis de 1 000 à 50 000 utilisateurs) sont documentés dans `load-tests/README.md`. Ils ne doivent pas être lancés sur un poste local ou un hébergement gratuit.

## Limite SEO MVP

SailingLoc reste une SPA React. Les métadonnées dynamiques améliorent le rendu navigateur, mais le HTML source initial ne sera pas équivalent à du SSR. Pour une vraie production SEO, prévoir Next.js/SSR ou prerendering des pages publiques.

Pour tester le parcours :

1. Créer une réservation avec un compte locataire.
2. Accepter la réservation avec un compte propriétaire.
3. Cliquer sur `Payer` dans `/my-bookings`.
4. Finaliser le paiement dans Stripe Checkout avec les cartes de test officielles Stripe.
5. Vérifier que la page `/payment/success` confirme la réservation, crée la facture PDF et met à jour l'admin après validation serveur de la session Stripe.

Sur Render, ajouter les variables dans `Environment`. Pour ce mode simplifié, `STRIPE_WEBHOOK_SECRET` peut rester vide. Notes de sécurité : ne jamais exposer `STRIPE_SECRET_KEY`, ne pas stocker de données carte, et garder `PAYMENT_MODE=simulated` tant que le projet reste en démo fictive.

## Docker

```bash
docker compose up --build
docker compose logs -f
docker compose down
```

Services inclus : `mongodb`, `server`, `client`. Le client est exposé sur [http://localhost:8080](http://localhost:8080).

## API Swagger

Une fois le serveur lancé :

[http://localhost:5000/api-docs](http://localhost:5000/api-docs)

Healthcheck :

[http://localhost:5000/api/health](http://localhost:5000/api/health)

## Tests

Backend complet (60 tests) et couverture :

```bash
cd server
npm test
npm run test:coverage
```

Tests admin critiques :

```bash
cd server
npm run test:admin
```

Tests unitaires du site (19 tests, Vitest et Testing Library) et couverture :

```bash
cd client
npm test
npm run test:coverage
```

E2E Playwright (13 tests, configurés pour Chromium, Firefox et WebKit) :

```bash
cd client
npx playwright install
npm run test:e2e
```

Lint et format :

```bash
cd server
npm run lint
npm run format:check

cd ../client
npm run lint
npm run format:check
```

## CI/CD

Le pipeline `.github/workflows/ci.yml` s'exécute sur `push` et `pull_request`, avec la version de Node de `.nvmrc` :

- installation serveur et client ;
- audit de sécurité des dépendances de production (échec si faille haute ou critique) ;
- lint et contrôle de la mise en forme ;
- tests serveur avec couverture ;
- tests unitaires du site avec couverture (Vitest) ;
- construction du client ;
- tests E2E Playwright sur Chromium, Firefox et WebKit.

Dependabot (`.github/dependabot.yml`) propose chaque lundi les mises à jour mineures sur la branche `dev`.

## Uploads

Endpoints :

- `POST /api/uploads/boat-images`
- `POST /api/uploads/documents`

Les fichiers sont servis depuis `/uploads`. Pour une vraie production, remplacer le stockage local par un stockage objet cloud.

## Documentation

- [Architecture](docs/ARCHITECTURE.md)
- [Production](docs/PRODUCTION.md)
- [Logging et monitoring](docs/LOGGING_MONITORING.md)
- [Backup MongoDB](docs/BACKUP_STRATEGY.md)
- [Audit final soutenance](docs/AUDIT_FINAL_SOUTENANCE.md)
- [Identifiants de recette](docs/IDENTIFIANTS_RECETTE.md)
- [SMTP Render](docs/SMTP_RENDER.md)
- [Lighthouse et accessibilité](docs/LIGHTHOUSE_ACCESSIBILITY.md)
- [Tests de montée en charge](docs/TEST_CHARGE.md)
- [Tests](TESTS.md)

## Comptes de démonstration

Après `npm run seed`, en local uniquement :

| Rôle | Email | Mot de passe |
| --- | --- | --- |
| Admin | `admin@sailingloc.fr` | `Admin123!` |
| Propriétaire | `owner1@sailingloc.fr` à `owner20@sailingloc.fr` | `Owner123!` |
| Locataire | `tenant1@sailingloc.fr` à `tenant30@sailingloc.fr` | `Tenant123!` |

En production, ces données de démonstration sont désactivées par défaut : le serveur ne remet plus le mot de passe
administrateur à `Admin123!` et le seed refuse d'effacer la base. Pour une démonstration, définir explicitement
`DEMO_SEED_IF_EMPTY=true` ou `DEMO_REPAIR_ADMIN=true`, puis changer les mots de passe ensuite.

## Limites MVP

La page `/mvp-limitations` clarifie les limites pour la soutenance :

- paiement simulé ;
- envoi d'e-mails actif uniquement si les variables Brevo sont configurées ;
- upload local à remplacer par du cloud en production ;
- vérification documentaire manuelle ;
- pas encore de messagerie temps réel, application mobile, assurance partenaire ni arbitrage complet.

## Captures d'écran pour la soutenance

Installer les dépendances Playwright du client puis lancer :

```bash
cd client
npx playwright install chromium
cd ..
npm run screenshots
```

Les captures sont générées dans `docs/reports/screenshots`.

## Test de charge

Installer k6 puis lancer :

```bash
k6 run load-tests/k6/sailingloc-smoke.js
```

Voir [docs/TEST_CHARGE.md](docs/TEST_CHARGE.md).

## Backup MongoDB

Documentation : [docs/BACKUP_STRATEGY.md](docs/BACKUP_STRATEGY.md)

Scripts :

```bash
scripts/backup-mongo.sh
scripts/restore-mongo.sh backups/sailingloc-YYYYMMDD/sailingloc
```
