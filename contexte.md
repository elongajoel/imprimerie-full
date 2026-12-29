# CONTEXTE & SPÉCIFICATION ARCHITECTURALE — GESTION FINANCIÈRE IMPRIMERIE (GOMA, RDC)

## 1. Mission du projet
Développer une application interne de gestion financière pour une imprimerie située à Goma (RDC), remplaçant un cahier physique de dettes et paiements.
Ce n'est **pas** un logiciel de comptabilité générale complète (pas de plan comptable OHADA complet ni de TVA en V1), mais un outil de caisse, facturation simple, suivi des crédits/avances, dépenses, clôtures et rapports fiables, fonctionnant **hors ligne** et en **multi-appareils**.

## 2. Environnement technique & Contraintes d'hébergement
- **OS de développement :** Windows (`windows/amd64`) — **AUCUN Docker utilisé**.
- **Base de données :** PostgreSQL 18.4 installé localement (`imprimerie_dev`), configuré sur le fuseau horaire métier **`Africa/Lubumbashi`**.
- **Architecture découplée :** Le backend et le frontend sont **deux projets totalement séparés**, hébergés et testés indépendamment :
  1. `imprimerie-api/` : Backend Go 1.25.1 (monolithe modulaire, API REST JSON).
  2. `imprimerie-web/` : Frontend PWA offline-first (Preact + TypeScript + Vite + Tailwind CSS + Zustand + Dexie.js / IndexedDB + Service Worker).
- Conséquence obligatoire : Le backend Go doit gérer explicitement le **CORS** et une authentification par **Bearer Token** (adaptée au multi-origine et au stockage client PWA).

## 3. État actuel de la base de données (DÉJÀ EN PLACE — NE PAS RECRÉER)
Les 4 fichiers de migrations SQL `goose` existent déjà dans `imprimerie-api/migrations/` et ont déjà été appliqués jusqu'à la **version 4** sur `imprimerie_dev`. Tout le code Go doit s'appuyer exactement sur ce schéma existant :

1. `00001_init_core.sql` :
   - `users` (`id UUID PK DEFAULT uuidv7()`, `full_name`, `username UNIQUE`, `email UNIQUE` nullable avec `CHECK (role <> 'ADMIN' OR email IS NOT NULL)`, `password_hash`, `role IN ('ADMIN','ACCOUNTANT')`, `is_active`).
   - `devices` (`id`, `name`, `user_id`, `is_authorized`, `last_sync_at`).
   - `exchange_rates` (append-only : `cdf_per_usd INTEGER > 0`, `effective_date`, `created_by`, `created_at` + index `idx_exchange_rates_latest (effective_date DESC, created_at DESC)`).
   - `business_settings` (singleton `id = 1` : `regular_due_days = 4`, `business_due_days = 10`, `business_credit_limit_usd_cents = 20000`).
2. `00002_commercial.sql` :
   - `clients` (`category IN ('REGULAR','BUSINESS')`, `full_name`, `phone_normalized UNIQUE` nullable, `contact_details`, `notes`).
   - `invoice_number_seq` (séquence PostgreSQL pour numérotation atomique serveur ex: `FAC-2026-0001`).
   - `invoices` (`invoice_number UNIQUE` nullable hors ligne, `client_id` nullable, `client_name_snapshot`, `currency IN ('USD','CDF')`, `notes`, `issued_at`).
   - `service_records` (`reference UNIQUE`, `client_id` nullable uniquement si `PAID`/`CANCELLED`, `invoice_id` nullable, `quantity > 0`, `unit_price > 0`, `total_amount = quantity * unit_price`, `paid_amount` entre `0` et `total_amount`, `currency`, `status IN ('UNPAID','PARTIAL','PAID','CANCELLED')`, `delivered_at`, `due_date`, `sync_status IN ('PROVISIONAL','CONFIRMED')`).
3. `00003_treasury.sql` :
   - `cash_accounts` (`name UNIQUE`, `account_type IN ('CASH','MOBILE_MONEY','BANK')`, `currency`, `balance_cached BIGINT`, `is_active` — volontairement sans `CHECK (balance_cached >= 0)` pour ne pas bloquer la synchro hors-ligne désordonnée).
   - `payments` (`client_id` nullable, `cash_account_id`, `received_amount > 0`, `received_currency`, `exchange_rate_applied`, `status IN ('VALID','REVERSED')`, `reversed_at`, `reversed_by`, `reversal_reason`, `sync_status`, `paid_at`).
   - `payment_allocations` (lien N-à-N `payment_id` <-> `service_record_id`, `debt_settled_amount`, `debt_currency`, `received_portion_amount`, `UNIQUE(payment_id, service_record_id)`).
   - `advances` (`client_id`, `source_payment_id UNIQUE`, `initial_amount`, `remaining_amount`, `currency`).
   - `advance_movements` (`advance_id`, `movement_type IN ('USE_ON_SERVICE','REFUND','REVERSAL')`, `advance_amount_used`, `service_record_id`, `debt_settled_amount`, `debt_currency`, `exchange_rate_applied`, `cash_account_id`, `approval_request_id` FK vers `approval_requests`).
   - `expenses` (`category IN ('PAPER_CONSUMABLES','ELECTRICITY','TRANSPORT','MAINTENANCE','SALARIES','OTHER')`, `description`, `amount`, `currency`, `cash_account_id`, `receipt_reference`, `status`, `sync_status`, `spent_at`).
   - `cash_transfers` (`from_account_id <> to_account_id`, `amount_out`, `amount_in`, `exchange_rate_applied`, `note`, `transferred_at`).
   - `cash_transactions` (journal polymorphique immuable : `cash_account_id`, `direction IN ('IN','OUT')`, `amount`, `source_type IN ('PAYMENT','EXPENSE','TRANSFER_IN','TRANSFER_OUT','ADVANCE_REFUND','REVERSAL')`, `source_id UUID`, `reverses_transaction_id`, `occurred_at`).
4. `00004_governance.sql` :
   - `approval_requests` (`request_type IN ('REGULAR_CREDIT_OVERRIDE','BUSINESS_LIMIT_OVERRIDE','ADVANCE_REFUND')`, `client_id`, `service_record_id`, `advance_id`, `requested_amount`, `currency`, `reason`, `status IN ('PENDING','APPROVED','REJECTED')`, `requested_by`, `reviewed_by`, `review_note`, `reviewed_at`).
   - `credit_exceptions` (`approval_request_id UNIQUE`, `client_id`, `service_record_id`, `existing_debt_usd_cents`, `overflow_amount_usd_cents`, `exchange_rate_used`, `approved_by`, `approved_at`).
   - `daily_closings` (`closing_date`, `cash_account_id`, `opening_balance`, `total_in`, `total_out`, `theoretical_balance`, `actual_counted_balance`, `discrepancy`, `discrepancy_note`, `status IN ('PROVISIONAL','FINALIZED','SUPERSEDED')`, `corrects_closing_id` + index unique partiel hors `SUPERSEDED`).
   - `notifications` (`recipient_user_id`, `notification_type`, `title`, `body`, `reference_type`, `reference_id`, `status IN ('UNREAD','READ','PROCESSED')`).
   - `reminders` (`client_id`, `total_due_amount`, `currency`, `service_references TEXT[]`, `message_text`, `confirmed_sent`, `sent_by`).
   - `audit_logs` (`user_id`, `device_id`, `action`, `entity_type`, `entity_id`, `before_data JSONB`, `after_data JSONB`, `reason`, `approval_request_id`, `created_at`).
   - `sync_operations` (`operation_id UUID PK` généré côté client pour idempotence, `device_id`, `user_id`, `operation_type`, `payload JSONB`, `status IN ('APPLIED','CONFLICT','REJECTED')`, `server_error`).
   - `sync_conflicts` (`sync_operation_id`, `entity_type`, `entity_id`, `conflict_reason`, `client_snapshot JSONB`, `server_snapshot JSONB`, `status IN ('OPEN','RESOLVED','DISMISSED')`, `resolved_by`, `resolution_note`).

## 4. Règles Métier Strictes (Invariants non négociables)

### A. Devises & Calculs financiers
- **ZÉRO nombre flottant (`float32`/`float64`)** sur les montants.
- **USD stocké en centimes entiers (`BIGINT`)** : `1,00 USD = 100`.
- **CDF stocké en francs entiers (`BIGINT`)** : `1 CDF = 1`.
- **Séparation stricte :** Ne jamais additionner directement des USD et des CDF dans les soldes ou rapports. Toujours afficher séparément (avec une conversion indicative optionnelle clairement libellée).
- **Taux de change (politique hybride) :**
  - Le taux quotidien officiel (`ORDER BY effective_date DESC, created_at DESC LIMIT 1`) est défini par l'ADMIN.
  - La vérification du plafond de crédit utilise **exclusivement** ce taux officiel du jour.
  - Lors d'un paiement ou d'une utilisation d'avance multidevise, la comptable utilise le taux officiel par défaut ou peut le surcharger ponctuellement ; le taux réel appliqué est figé à jamais sur l'opération (`exchange_rate_applied`).
- **Fuseau horaire :** Tous les calculs de date du jour (`CURRENT_DATE`, clôtures, rapports journaliers/hebdo/mensuels) doivent être effectués dans **`Africa/Lubumbashi`** (en Go, toujours importer `_ "time/tzdata"` pour compatibilité Windows).

### B. Clients & Factures
- **Normalisation téléphone :** Normaliser les numéros RDC avant stockage/recherche (ex: `099...` / `24399...` -> `+24399...`) pour limiter les doublons.
- **REGULAR (Petit client) :** Pas de profil permanent obligatoire si la prestation est payée à 100 % à la création (`PAID`). Dès qu'il reste un solde à payer (`UNPAID` / `PARTIAL`), un profil client est obligatoire.
- **BUSINESS (Grand client) :** Profil permanent obligatoire.
- **Factures (`invoices`) :** Niveau 2 (1 facture peut regrouper 1 à N `service_records` avec `quantity * unit_price`), sans TVA en V1, disponible pour `BUSINESS` et `REGULAR`. Toutes les prestations d'une facture doivent avoir la même devise. Le numéro officiel (`FAC-YYYY-NNNN`) est attribué atomiquement côté serveur via `invoice_number_seq`.

### C. Politique de Crédit & Retards
- **Calcul des échéances :** **Jours calendaires** à compter de `delivered_at` (`+ 4` jours pour `REGULAR`, `+ 10` jours pour `BUSINESS`, lus depuis `business_settings`). Tant que `delivered_at IS NULL`, `due_date` reste `NULL` et le retard ne démarre pas.
- **Statut EN_RETARD :** Jamais stocké en dur dans `service_records.status`. Calculé dynamiquement : `due_date IS NOT NULL AND due_date < today_lubumbashi AND status IN ('UNPAID', 'PARTIAL')`. Un paiement partiel réduit `total_amount - paid_amount` mais ne lève pas le retard tant que le solde n'est pas à `0`.
- **Blocage REGULAR :** Un petit client qui a déjà une dette non soldée ne peut pas obtenir de nouvelle prestation à crédit sans `approval_request` (`REGULAR_CREDIT_OVERRIDE`) approuvée par l'ADMIN.
- **Blocage BUSINESS :** Plafond global cumulé (dettes USD + dettes CDF converties au taux officiel du jour) = `business_credit_limit_usd_cents` (`20000` = 200 USD par défaut). Tout nouveau crédit est bloqué si :
  1. la dette cumulée après prestation dépasse le plafond, **OU**
  2. le client a au moins une prestation actuellement en retard.
  Exception possible uniquement via `approval_request` (`BUSINESS_LIMIT_OVERRIDE`) approuvée par l'ADMIN, générant une ligne `credit_exceptions`.

### D. Paiements, Avances, Caisse & Contre-passations
- **Paiements multidevises :** `payments` = argent reçu dans la devise du `cash_account`. `payment_allocations` lie manuellement ce paiement aux prestations choisies par la comptable.
  - Chaque allocation enregistre `debt_settled_amount` (devise de la prestation) et `received_portion_amount` (part équivalente dans la devise reçue).
  - Excédent = `received_amount - SUM(received_portion_amount)`. Si `> 0`, création automatique d'une ligne `advances` pour ce client.
- **Atomicité :** Toute création financière (paiement, dépense, transfert, utilisation/remboursement d'avance) écrit dans la table métier + `cash_transactions` (sauf utilisation d'avance) + `cash_accounts.balance_cached` + `audit_logs` dans **une seule transaction SQL (`pgx.Tx`)**.
- **Avances (`advances`) :**
  - L'utilisation sur une future prestation (`USE_ON_SERVICE`) est **STRICTEMENT EN LIGNE** (verrou SQL `SELECT ... FOR UPDATE` sur la ligne `advances`). Autorisée en cross-devise USD <-> CDF avec `exchange_rate_applied`. Ne crée **aucun** `cash_transaction` (l'argent est déjà en caisse).
  - Le remboursement (`REFUND`) est **STRICTEMENT EN LIGNE**, bloqué tant qu'il n'existe pas une `approval_request` (`ADVANCE_REFUND`) au statut `APPROVED`, et crée un `OUT` dans `cash_transactions`.
- **Transferts internes (`cash_transfers`) :** Génèrent 1 `TRANSFER_OUT` et 1 `TRANSFER_IN` dans `cash_transactions`. Jamais comptés comme revenus ni dépenses.
- **Immutabilité & Audit :** Aucune suppression physique d'opération financière validée. Les corrections passent par une contre-passation (`REVERSAL` dans `cash_transactions`, statut `REVERSED`) traçable dans `audit_logs` avec motif, utilisateur et appareil.

### E. Rôles, Permissions (RBAC) & Sécurité
- Les permissions doivent **impérativement** être vérifiées côté backend Go (middleware auth + vérifications métier), jamais uniquement côté UI.
- **ADMIN :** Accès complet ; gère utilisateurs, appareils, comptes de caisse, taux de change, `business_settings` ; approuve/refuse `approval_requests` ; résout `sync_conflicts` ; effectue contre-passations/corrections ; consulte `audit_logs` ; déclenche/télécharge sauvegardes `pg_dump` et restaurations avec contrôle d'intégrité.
- **ACCOUNTANT (Comptable) :** Enregistre prestations, clients, factures, paiements, dépenses, transferts internes, clôtures journalières, rappels WhatsApp manuels (`wa.me` + table `reminders`), demandes de dérogation/remboursement ; utilise une avance en ligne ; consulte tableaux de bord et rapports. Ne peut **pas** modifier les paramètres/taux/caisses/users, approuver ses propres demandes, rembourser une avance sans approbation, ni modifier/supprimer `audit_logs` ou une opération validée.
- Mots de passe hashés avec **Argon2id**.

### F. Tableau de bord, Rapports & Clôture
- **Distinction sémantique obligatoire :**
  - Chiffre d'affaires = somme des prestations réalisées (`service_records` non annulées).
  - Encaissements = entrées réelles reçues (`PAYMENT` dans `cash_transactions`).
  - Dépenses = sorties pour charges (`EXPENSE`).
  - Flux net de trésorerie = Encaissements - Dépenses (+ remboursements avances). Ne **jamais** appeler le flux net « bénéfice ».
- Rapports journaliers, hebdomadaires, mensuels filtrés selon `Africa/Lubumbashi`.
- Clôture journalière par caisse : calcule `theoretical_balance = opening + in - out` et compare avec `actual_counted_balance`. Si des opérations offline sont en attente, la clôture prend le statut `PROVISIONAL`.

### G. Fonctionnement Hors-ligne & Synchronisation
- **Opérations autorisées hors ligne (`PENDING_SYNC` dans Dexie) :** consultation des données synchronisées, création de client, prestation (contrôle de crédit sur le solde local connu), paiement, dépense, demande d'approbation (mise en file d'attente), brouillon de clôture.
- **Opérations STRICTEMENT EN LIGNE :** utilisation d'avance (`USE_ON_SERVICE`), remboursement d'avance (`REFUND`), approbations/refus admin, résolution de conflits, contre-passations, gestion admin (users, taux, caisses, paramètres, sauvegardes).
- **Protocole de Sync :**
  - Chaque mutation hors ligne porte un `operation_id` (UUID généré par le client).
  - Endpoint `POST /api/v1/sync/push` : traite chaque opération de manière **idempotente** via `sync_operations`. Si `operation_id` existe déjà, renvoyer son résultat précédent sans ré-appliquer.
  - **JAMAIS de « last-write-wins » sur les données financières.** Si une opération offline entre en collision avec l'état serveur (ex : paiement concurrent dépassant le reste dû d'une prestation déjà soldée par un autre appareil, ou crédit accordé localement alors qu'un autre appareil a créé un retard), marquer l'opération `CONFLICT`, créer une entrée `sync_conflicts` (`OPEN`) avec snapshots client/serveur, et notifier l'ADMIN.
  - Endpoint `GET /api/v1/sync/pull?since=...` : renvoie les deltas serveur depuis le dernier curseur pour mettre à jour IndexedDB (Dexie).

## 5. Conventions d'architecture attendues

### Backend Go (`imprimerie-api/`)
- **Pas d'ORM** : utiliser `github.com/jackc/pgx/v5/pgxpool` avec SQL explicite et `pgx.Tx`.
- **Router standard** : `net/http` (`http.ServeMux` Go 1.22+ avec `"METHOD /path/{param}"`).
- Structure modulaire recommandée :
  - `cmd/api/main.go`
  - `internal/config/` (env + `Africa/Lubumbashi` avec `_ "time/tzdata"`)
  - `internal/database/` (`pgxpool` + helper transactionnel)
  - `internal/httpx/` (réponses JSON standardisées, CORS, logging, récupération panic)
  - `internal/auth/` (Argon2id, tokens, RBAC middleware, gestion users & devices)
  - `internal/settings/` (taux de change, paramètres métier, comptes de caisse)
  - `internal/clients/` (normalisation téléphone, fiche, calcul dette & solde avances)
  - `internal/services/` (prestations, factures, échéances, moteur de règles crédit)
  - `internal/treasury/` (paiements multidevises + allocations, avances, dépenses, transferts, contre-passations)
  - `internal/governance/` (approvals, notifications, reminders WhatsApp, daily closings, audit_logs)
  - `internal/reports/` (dashboard, rapports journaliers/hebdo/mensuels)
  - `internal/sync/` (push idempotent, détection conflits, pull delta)
  - `internal/backup/` (export/restore PostgreSQL `pg_dump` sécurisé + journalisation)

### Frontend PWA (`imprimerie-web/`)
- Preact + TypeScript strict + Vite + Tailwind CSS + Zustand + Dexie + `vite-plugin-pwa`.
- Couche d'abstraction locale :
  - Toutes les écritures éligibles passent par une `outbox` Dexie générant un `operation_id` UUID avant même l'envoi réseau.
  - Indicateur clair d'état réseau (`En ligne` / `Hors ligne` / `N opérations en attente`) et désactivation explicite des boutons strictement en ligne (utilisation/remboursement d'avance, validation admin) lorsque le navigateur est hors ligne.
  - Moteur de calcul monétaire côté TS utilisant exclusivement des **entiers (`number` entier / `BigInt`)** pour correspondre exactement aux règles Go/PostgreSQL.

## 6. Ordre de développement recommandé (procéder étape par étape avec tests)
1. **Socle Go & Auth :** `config`, `pgxpool`, `/health`, CORS, `auth` (seed 1er ADMIN, login, middleware RBAC, gestion `users` & `devices`).
2. **Paramètres & Caisse :** `exchange_rates`, `business_settings`, `cash_accounts`.
3. **Domaine Commercial :** `clients` (normalisation tél), `service_records` (moteur crédit REGULAR/BUSINESS + échéances), `invoices` (numérotation serveur).
4. **Cœur Financier :** `payments` + `payment_allocations` + `advances` auto, utilisation d'avance en ligne, `expenses`, `cash_transfers`, contre-passations atomiques + `audit_logs`.
5. **Gouvernance & Rapports :** `approval_requests`, `notifications`, `daily_closings`, `reminders`, tableau de bord & rapports séparés USD/CDF.
6. **Moteur Sync & Sauvegardes :** `sync/push` idempotent + détection `sync_conflicts`, `sync/pull`, backup `pg_dump`.
7. **Frontend PWA (`imprimerie-web`) :** Auth, Dexie schema + Outbox sync, écrans comptoir (prestations, paiements multidevises, dépenses, avances, clôture, rappels WhatsApp, console admin).

## 7. Règles de collaboration pour OpenCode
- Ne jamais modifier les 4 fichiers de migration existants (`00001` à `00004`). Si une table/colonne supplémentaire est indispensable (ex. `backup_logs` ou table de sessions), créer `00005_...sql` proprement avec `goose`.
- Toujours écrire des tests unitaires et d'intégration (`go test ./...`) sur la logique critique : conversion multidevise en entiers, calcul de plafond 200 USD, allocation multi-prestations + création d'avance, utilisation d'avance en ligne, détection de conflits et idempotence de synchro.
- Rester simple, lisible et sécurisé (requêtes SQL paramétrées `$1, $2` uniquement, zéro concaténation SQL).