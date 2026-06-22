# Kursverwaltung — Kurs-Marketplace

Rails-App: ein **lernenden-zugewandter Kurs-Marketplace mit echtem E-Commerce** (browsen,
kaufen, „Meine Kurse") **plus** ein **Admin-Bereich** zum Verwalten von Kursen, Terminen und
Anmeldungen.

## Stack

- Rails 8.1, Ruby 3.4, SQLite (Datei-DB)
- Minitest + Fixtures (kein RSpec, kein FactoryBot)
- Tailwind CSS, Akzent **`violet-600`** (runde Karten, Pill-Badges, kein Blau)
- Auth: **`has_secure_password`** (kein Devise). Zahlung: **Stripe Checkout** über den `PaymentGateway`-Wrapper
- Deutsche UI-Texte; englische Modell-/Methoden-/Variablennamen

## Domäne

| Modell | Kern-Felder | Beziehungen |
|--------|-------------|-------------|
| `User` | `name`, `email`, `password_digest`, `role` (`ROLES = %w[learner admin]`) | `has_many :orders`, `has_many :participants` |
| `Category` | `name`, `slug` | `has_many :courses` |
| `Course` | `title`, `status` (draft/active/done), `description`, `instructor`, `capacity`, `price_cents` | `belongs_to :category` (optional); `has_many :sessions/:enrollments/:participants` |
| `Session` | `title`, `starts_at` | `belongs_to :course` |
| `Participant` | `name`, `email` | `belongs_to :user` (optional); `has_many :enrollments/:courses` |
| `Enrollment` | `status` (confirmed/waitlisted/cancelled) | `belongs_to :course/:participant` |
| `Order` | `status` (pending/paid/failed), `total_cents`, `stripe_session_id`, `paid_at` | `belongs_to :user`; `has_many :order_items/:courses` |
| `OrderItem` | `price_cents` (Snapshot) | `belongs_to :order/:course` |

Geld immer als Integer-`*_cents` (Helper `price_display`; `price_cents = 0` → „Gratis").

## Zwei Bereiche

- **Lernende / öffentlich:** `CatalogController` (Übersicht `/`, Detail `/kurse/:id`),
  `CartsController` (Session-Warenkorb), `CheckoutsController` (Stripe), `WebhooksController#stripe`,
  `MyCoursesController`, `RegistrationsController` + `UserSessionsController` (Login/Logout).
- **Admin (hinter `require_admin`):** `CoursesController` mit verschachtelten `SessionsController`
  (Termine) / `EnrollmentsController` (CRUD), `Admin::DashboardController` (KPIs).
- Buchung passiert **nach** bestätigter Zahlung über die vorhandene `Course#enroll`-Logik
  (voller Kurs → Warteliste, kein Auto-Refund); Webhook idempotent über `stripe_session_id`.

## Konventionen (verbindlich — vanilla Rails / 37signals)

- **Schlanke Controller**, Standard-Actions, **keine** Service-Objekte/Abstraktions-Gems. Logik in Modellen.
- **Status/Rollen über das `STATUSES`/`ROLES`-Konstanten-Muster** (+ `inclusion`), **nicht** `enum`.
- **Strong Params mit `params.expect(...)`**, nicht `require.permit`. `role` nie massenzuweisbar.
- **Deutsche** Labels/Notices; **englische** Bezeichner im Code.
- **Minitest + Fixtures**; neue Logik/Actions bekommen Tests mit präzisen Assertions.
- **Seeds idempotent** (`destroy_all` vorab, Kinder vor Eltern).
- **Views** folgen dem violet-Akzent: runde Karten, Pill-Badges, kein Blau.

## Ausführen & prüfen

- Tests: `bin/rails test` (grün). DB: `bin/rails db:reset` (idempotent).
- Server: `bin/dev` → `http://localhost:3000`. Demo-Logins (Passwort `geheim123`):
  `admin@example.com` (Admin), `lena@example.com` (Lernende).
- **Docker:** alternativ `docker compose up` — siehe `SETUP-WORKSHOP.md`.
- **Stripe:** ohne Keys läuft alles (Gateway gestubbt, Suite grün). Für echten Checkout
  `stripe.secret_key` / `stripe.webhook_secret` in Credentials/ENV setzen.

## Feature-Abschluss

Bevor ein Feature als fertig gilt: **`bin/rails test` muss grün sein** (neue Logik/Actions
haben Tests).
