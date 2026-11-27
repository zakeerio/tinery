<div align="center" id="top">

# 🧭 Tinery

### Travel Itinerary Sharing Platform & CMS

**Discover, create, and share day-by-day travel itineraries with a community of travelers.**

A production-ready **Laravel 8** application that combines a public travel community with a full-featured admin CMS — itinerary planning, favorites, comments, reactions, profiles, media management, SEO, and role-based administration.

<br />

[![Laravel](https://img.shields.io/badge/Laravel-8.x-FF2D20?style=for-the-badge&logo=laravel&logoColor=white)](https://laravel.com)
[![PHP](https://img.shields.io/badge/PHP-7.3%20%7C%208.x-777BB4?style=for-the-badge&logo=php&logoColor=white)](https://www.php.net)
[![MySQL](https://img.shields.io/badge/MySQL-5.7%2B-4479A1?style=for-the-badge&logo=mysql&logoColor=white)](https://www.mysql.com)
[![Bootstrap](https://img.shields.io/badge/Bootstrap-5-7952B3?style=for-the-badge&logo=bootstrap&logoColor=white)](https://getbootstrap.com)
[![AdminLTE](https://img.shields.io/badge/AdminLTE-3-1E88E5?style=for-the-badge&logo=adminlte&logoColor=white)](https://adminlte.io)

[![License: MIT](https://img.shields.io/badge/License-MIT-22C55E?style=for-the-badge)](LICENSE)
[![PRs Welcome](https://img.shields.io/badge/PRs-Welcome-0EA5E9?style=for-the-badge)](https://github.com/zakeerio/tinery/pulls)
[![Made by Zahid Ali Keerio](https://img.shields.io/badge/Made%20by-Zahid%20Ali%20Keerio-111827?style=for-the-badge&logo=github)](https://github.com/zakeerio)

[![GitHub stars](https://img.shields.io/github/stars/zakeerio/tinery?style=flat-square&logo=github&label=Stars)](https://github.com/zakeerio/tinery/stargazers)
[![GitHub forks](https://img.shields.io/github/forks/zakeerio/tinery?style=flat-square&logo=github&label=Forks)](https://github.com/zakeerio/tinery/forks)
[![GitHub issues](https://img.shields.io/github/issues/zakeerio/tinery?style=flat-square&logo=github&label=Issues)](https://github.com/zakeerio/tinery/issues)
[![Last commit](https://img.shields.io/github/last-commit/zakeerio/tinery?style=flat-square&logo=git&label=Last%20Commit)](https://github.com/zakeerio/tinery/commits)

<br />

[Features](#features) · [Tech Stack](#tech-stack) · [Installation](#getting-started) · [Routes](#route-reference) · [Database](#database-schema) · [Author](#author)

</div>

---

<details>
<summary><strong>📚 Table of Contents</strong> — click to expand</summary>

- [Overview](#overview)
- [Features](#features)
  - [Public Website](#public-website)
  - [Itinerary Builder](#itinerary-builder)
  - [Community & Engagement](#community)
  - [Admin Panel & CMS](#admin-panel)
  - [Security & Access Control](#security-access)
  - [SEO & Performance](#seo-performance)
- [Tech Stack](#tech-stack)
- [Architecture](#architecture)
- [Project Structure](#project-structure)
- [Getting Started](#getting-started)
  - [Requirements](#requirements)
  - [Installation](#installation)
  - [Database Setup](#database-setup)
  - [Admin Access](#admin-access)
- [Environment Variables](#environment-variables)
- [Route Reference](#route-reference)
- [Database Schema](#database-schema)
- [Media & File Storage](#media-storage)
- [Notes & Considerations](#notes)
- [Testing](#testing)
- [Contributing](#contributing)
- [Security](#security)
- [License](#license)
- [Author](#author)

</details>

---

<a id="overview"></a>

## 🌍 Overview

**Tinery** is a travel itinerary platform where members publish detailed trip plans, discover itineraries from other travelers, save favorites, and interact through comments and reactions. A separate, permission-driven admin panel gives editors and administrators complete control over content, users, locations, media, and site settings.

The codebase follows a clean Laravel structure with **dual authentication guards**, **repository interfaces**, **service providers**, **traits**, and **AJAX-driven workflows** — making it a solid reference for a real-world Laravel CMS.

| 🗺️ Plan | 🔍 Discover | ❤️ Connect | 🛡️ Manage |
| :--- | :--- | :--- | :--- |
| Build multi-day itineraries with activities, galleries, and maps. | Filter by tags, authors, locations, and trip duration. | Favorites, comments, likes/dislikes, and public profiles. | AdminLTE CMS with roles, permissions, media, and SEO. |

---

<a id="features"></a>

## ✨ Features

<a id="public-website"></a>

### 🌐 Public Website

- **Home page** — hero banner, featured itineraries, member spotlight, explore-the-world map section, social feed block, and about section.
- **Itinerary discovery** — `/itineraries` listing with AJAX filtering by **tag**, **author**, **location**, and **duration range**, plus pagination.
- **Single itinerary page** — cover image, full description, day-by-day timeline, activities, photo gallery, Google Map, related itineraries, and comments.
- **Tag archives** — browse all itineraries attached to a tag via `/tags/{slug}`.
- **Author profiles** — public profile at `/user/{username}` with bio, social links, member stats, tags, published itineraries, and favorites.
- **Static & CMS pages** — About, Terms of Use, Privacy Policy, plus dynamic pages managed from the admin panel.
- **Responsive UI** — mobile-first layouts powered by Bootstrap 5, Slick carousel, and custom frontend assets.
- **Newsletter subscription** — email capture with a dedicated Mailable and email template.
- **Sitemap** — auto-generated `sitemap.xml` from published itineraries and CMS pages.

<a id="itinerary-builder"></a>

### ✍️ Itinerary Builder

- **Draft-first workflow** — a new draft itinerary is created automatically and resumed on return.
- **Cover image upload** — drag-and-drop via Dropzone.
- **Gallery uploads** — multi-image Dropzone upload with per-image deletion.
- **Day-by-day planning** — add/remove days and attach activities to each day.
- **Activity editor** — title, start time, end time, description, and location per activity.
- **Trip metadata** — duration, tags, address, website, and location assignment.
- **SEO fields** — SEO title, description, and social share image per itinerary.
- **Publish controls** — draft/published status, public/private visibility, and featured flag.
- **Ownership & safety** — users can only edit and delete their own itineraries.

<a id="community"></a>

### ❤️ Community & Engagement

- **Favorites / wishlist** — AJAX add/remove with a login-aware heart button on every card.
- **Comments** — authenticated users can post and delete comments on itineraries.
- **Lazy comment loading** — comments are fetched in pages via AJAX with a "load more" flow.
- **Like / dislike reactions** — toggle reactions on comments, with live status updates.
- **Public member profiles** — avatars, bio, website, Facebook, Twitter, Instagram, and TikTok links.
- **Profile management** — update username, email, password, bio, avatar, and social links.
- **Featured members** — highlighted travelers on the home page, controlled by admins.

<a id="admin-panel"></a>

### 🛠️ Admin Panel & CMS

- **Separate admin guard** — dedicated `/admin` login, completely isolated from member authentication.
- **AdminLTE 3 dashboard** — responsive dashboard shell with sidebar, navbar, flash messages, and widgets.
- **Itinerary management** — full CRUD, AJAX day/activity editor, cover/gallery handling, author assignment, location, tags, featured flag, visibility, and publish status.
- **User management** — create, edit, view, and delete members; toggle featured status; manage avatars, bios, social links, and associated itineraries.
- **Categories & tags** — CRUD management for both taxonomies.
- **Locations manager** — CRUD for reusable itinerary locations with latitude/longitude.
- **Excel bulk import** — import locations from `.xlsx` / `.xls` with duplicate detection (`Maatwebsite\Excel`).
- **Pages CMS** — create, edit, and delete SEO-aware dynamic pages with featured images.
- **Home settings** — site title, banner title/description, about content, logo, and favicon.
- **Global settings** — site name, contact details, address, SEO defaults, social profiles, logos, and AdminLTE theme controls.
- **Media library** — integrated `alexusmai/laravel-file-manager` with automatic image thumbnail generation.
- **Roles, permissions & admins** — Spatie-based ACL with a custom controller-action permission middleware.
- **Cache management** — one-click application cache clear via `/optimizeclear`.

<a id="security-access"></a>

### 🔐 Security & Access Control

- **Dual authentication** — separate `web` / `user` and `admin` guards backed by `users` and `admins` tables.
- **Role-based permissions** — Spatie Laravel Permission with roles, permissions, and admin assignments.
- **Automatic permission mapping** — `EnsureHasPermission` middleware derives permission names from `controller@action` (e.g. `itineraries-index`).
- **Email verification** — token-based account activation route.
- **Secure password reset** — emailed one-time code flow with a dedicated `forgot_password_codes` table.
- **Soft deletes** — member records are soft-deleted while their itineraries are cleaned up.
- **CSRF protection** — Laravel's standard CSRF middleware across all state-changing forms.
- **Validation everywhere** — request validation on auth, profile, itinerary, location, page, and admin forms.

<a id="seo-performance"></a>

### 🔎 SEO & Performance

- **Per-page SEO** — meta title, description, keywords, canonical URL, and Open Graph tags.
- **Per-itinerary SEO** — dedicated SEO title, description, and share image fields.
- **XML sitemap** — dynamically generated from published content.
- **Friendly URLs** — unique, collision-safe itinerary slugs generated from titles.
- **Image optimization** — Intervention Image thumbnails for the media library.
- **AJAX filtering & pagination** — reduces full-page reloads on listing pages.
- **Settings caching** — site settings loaded into Laravel config at boot via `SettingServiceProvider`.

---

<a id="tech-stack"></a>

## 🧰 Tech Stack

| Layer | Technologies |
| :--- | :--- |
| **Backend** | PHP 7.3 – 8.x, Laravel 8.83, MVC, Repository Pattern, Service Providers, Traits |
| **Database** | MySQL / MariaDB, Eloquent ORM, query builder, JSON columns |
| **Authentication** | Laravel multi-guard auth (`web`, `user`, `admin`), email verification, password reset codes |
| **Authorization** | `spatie/laravel-permission` v4, custom permission middleware |
| **Admin UI** | AdminLTE 3, Bootstrap 4, jQuery, Select2, Summernote, SweetAlert, Chart.js, DataTables-ready plugins |
| **Public UI** | Bootstrap 5, custom CSS, Slick carousel, Dropzone, Google Maps JavaScript API |
| **Media** | `alexusmai/laravel-file-manager`, `intervention/image`, local storage |
| **Data Import** | `maatwebsite/excel` (XLSX/XLS location import) |
| **SEO** | `spatie/laravel-sitemap`, meta/OG tags, canonical URLs |
| **Frontend Build** | Laravel Mix 6, npm, Sass |
| **Email** | Laravel Mailables, SMTP |
| **Tooling** | Composer, npm, PHPUnit, Git, Laravel Tinker |

### Core Composer Packages

```text
laravel/framework           ^8.40      Application framework
spatie/laravel-permission   ^4.2       Roles & permissions
spatie/laravel-sitemap      ^5.9       XML sitemap generation
alexusmai/laravel-file-manager ^2.5    Media library
intervention/image          ^2.7       Image processing & thumbnails
maatwebsite/excel           ^3.1       Excel import
laravelcollective/html      ^6.2       Form & HTML helpers
laravel/ui                  ^3.3       Auth scaffolding
laravel/tinker              ^2.5       REPL
boolfalse/clearcaches       ^1.1       Cache clearing
```

---

<a id="architecture"></a>

## 🏗️ Architecture

```mermaid
flowchart LR
    subgraph Clients
        V[👤 Visitors]
        M[🧑‍💻 Members]
        A[🛡️ Admins]
    end

    subgraph Laravel["Laravel 8 Application"]
        WEB[Public Web Routes]
        USER[Member Routes / Auth]
        ADMIN[Admin Routes / Auth]
        MW[Middleware<br/>auth:user · auth:admin<br/>ensure_has_permission]
        CTRL[Controllers]
        REPO[Repositories & Interfaces]
        MODELS[Eloquent Models]
        SETTINGS[SettingServiceProvider]
    end

    DB[(MySQL)]
    MEDIA[(Local Media Storage)]
    MAIL[SMTP Mail]
    MAPS[Google Maps API]

    V --> WEB
    M --> USER
    A --> ADMIN
    WEB --> MW
    USER --> MW
    ADMIN --> MW
    MW --> CTRL
    CTRL --> REPO
    CTRL --> MODELS
    REPO --> MODELS
    MODELS --> DB
    CTRL --> MEDIA
    CTRL --> MAIL
    WEB --> MAPS
    SETTINGS --> DB
```

**Design highlights**

- **Dual guards** keep the public member area and the admin panel fully separated.
- **Repository pattern** is used for roles, permissions, admins, categories, and ACL user lookups.
- **Custom middleware** resolves permissions from controller/action names, removing repetitive authorization code.
- **Settings service provider** injects database-driven settings into `config('settings.*')` for use across views.
- **AJAX endpoints** power itinerary filtering, favorites, comments, reactions, and the day/activity editor.

---

<a id="project-structure"></a>

## 📂 Project Structure

```text
tinery/
├── app/
│   ├── Console/
│   ├── Exceptions/
│   ├── Http/
│   │   ├── Controllers/
│   │   │   ├── Admin/              # Admin CMS controllers
│   │   │   ├── User/               # Member area + auth controllers
│   │   │   ├── HomeController.php  # Public site controller
│   │   │   ├── CommentController.php
│   │   │   ├── LikeDislikeController.php
│   │   │   └── SitemapController.php
│   │   ├── Middleware/             # EnsureHasPermission, auth, CSRF, etc.
│   │   └── Kernel.php
│   ├── Imports/                    # Excel location importer
│   ├── Interfaces/                 # Repository contracts
│   ├── Mail/                       # Newsletter & password reset mailables
│   ├── Models/                     # Eloquent models
│   ├── Providers/                  # Route, settings, repository bindings
│   ├── Repositories/               # Repository implementations
│   ├── Traits/                     # FlashMessages, UploadAble
│   └── Helpers.php                 # Global helper functions
├── database/
│   ├── migrations/                 # Core schema
│   └── seeders/                    # Settings, permissions, admin seeder
├── public/
│   ├── frontend/                   # Public CSS, JS, images, uploads
│   ├── plugins/                    # AdminLTE & UI plugins
│   ├── storage/media/              # Media library files & thumbnails
│   └── vendor/file-manager/        # File manager assets
├── resources/
│   ├── views/
│   │   ├── admin/                  # Admin panel views
│   │   ├── frontend/               # Public site views
│   │   └── user/                   # Member views
│   ├── js/
│   └── sass/
├── routes/
│   ├── web.php                     # Public + member routes
│   ├── admin.php                   # Admin routes (/admin)
│   └── api.php
├── *.sql                           # Demo / production database dumps
├── composer.json
├── package.json
└── webpack.mix.js
```

---

<a id="getting-started"></a>

## 🚀 Getting Started

<a id="requirements"></a>

### Requirements

| Requirement | Version / Notes |
| :--- | :--- |
| **PHP** | 7.3 – 8.1 (8.0/8.1 recommended for Laravel 8) |
| **PHP extensions** | BCMath, Ctype, Fileinfo, JSON, Mbstring, OpenSSL, PDO, Tokenizer, XML, GD or Imagick |
| **Composer** | 2.x |
| **Node.js / npm** | Node 14+ (for asset compilation) |
| **Database** | MySQL 5.7+ / MariaDB |
| **Web server** | Apache, Nginx, Laragon, XAMPP, or `php artisan serve` |
| **Google Maps API key** | Required for maps and places autocomplete |
| **SMTP credentials** | Required for verification, reset, and newsletter emails |

<a id="installation"></a>

### Installation

```bash
# 1. Clone the repository
git clone https://github.com/zakeerio/tinery.git
cd tinery

# 2. Install PHP dependencies
composer install

# 3. Create the environment file
cp .env.example .env

# 4. Generate the application key
php artisan key:generate

# 5. Configure your database in .env
#    DB_DATABASE=tinery
#    DB_USERNAME=root
#    DB_PASSWORD=

# 6. Create the database, then choose a setup option below
```

<a id="database-setup"></a>

### Database Setup

#### ✅ Recommended — Import the full database

`mytinerycms.sql` is the **canonical schema** and includes demo content plus columns that are not all present in the migrations (for example `users.bio`, social profile fields, `tags.slug`, and `itineraries.excerpt`).

```bash
# Create the database (optional if it already exists)
mysql -u root -p -e "CREATE DATABASE IF NOT EXISTS tinery CHARACTER SET utf8mb4 COLLATE utf8mb4_unicode_ci;"

# Import the dump
mysql -u root -p tinery < mytinerycms.sql
```

> [!TIP]
> Additional focused dumps are included for specific data sets:
> `permissions.sql`, `home_settings.sql`, `crud_pages.sql`, `itinerary_locations.sql`, and `sitemaps.sql`.

#### ⚠️ Migrations (advanced)

The repository also includes Laravel migrations and seeders. They are **not fully in sync** with the production dump (for example, `user_id` is defined twice and `location_id` is referenced before being added), so a fresh `php artisan migrate` may require manual reconciliation. Prefer the SQL dump above, or treat the migrations as a starting point if you plan to rebuild the schema.

Once your schema is in place, the seeders can create the default settings, permissions, and admin account:

```bash
php artisan db:seed
```

#### Finish the setup

```bash
# Create the public storage symlink
php artisan storage:link

# Install and build frontend assets
npm install
npm run dev        # development
# npm run production  # production build

# Start the development server
php artisan serve
```

Open **http://localhost:8000** for the public site and **http://localhost:8000/admin/login** for the admin panel.

<a id="admin-access"></a>

### Admin Access

If you ran `php artisan migrate --seed`, the seeder creates:

| Field | Value |
| :--- | :--- |
| **URL** | `/admin/login` |
| **Email** | `admin@sms.com` |
| **Password** | `password` |

> [!WARNING]
> Change the default credentials immediately after your first login.

If you imported `mytinerycms.sql` and cannot sign in, create or reset an admin account with Tinker:

```bash
php artisan tinker
```

```php
// Reset the first admin's password
$a = App\Models\Admin::first();
$a->password = bcrypt('password');
$a->save();

// — or — create a new super admin
$admin = App\Models\Admin::create([
    'name'     => 'Administrator',
    'email'    => 'admin@example.com',
    'password' => bcrypt('password'),
]);
$admin->assignRole('Super Admin');
```

---

<a id="environment-variables"></a>

## ⚙️ Environment Variables

| Variable | Purpose | Example |
| :--- | :--- | :--- |
| `APP_NAME` | Application name | `Tinery` |
| `APP_ENV` | Environment | `local` / `production` |
| `APP_KEY` | Encryption key | generated by `artisan key:generate` |
| `APP_DEBUG` | Debug mode | `true` locally, `false` in production |
| `APP_URL` | Base application URL | `http://localhost:8000` |
| `DB_CONNECTION` | Database driver | `mysql` |
| `DB_HOST` | Database host | `127.0.0.1` |
| `DB_PORT` | Database port | `3306` |
| `DB_DATABASE` | Database name | `tinery` |
| `DB_USERNAME` | Database user | `root` |
| `DB_PASSWORD` | Database password | *(your password)* |
| `MAIL_MAILER` | Mail transport | `smtp` |
| `MAIL_HOST` | SMTP host | `smtp.mailtrap.io` |
| `MAIL_PORT` | SMTP port | `2525` |
| `MAIL_USERNAME` | SMTP username | *(your username)* |
| `MAIL_PASSWORD` | SMTP password | *(your password)* |
| `MAIL_FROM_ADDRESS` | Sender address | `hello@example.com` |
| `GOOGLE_MAP_API_KEY` | Google Maps JS + Places key | *(add manually)* |

> [!NOTE]
> `GOOGLE_MAP_API_KEY` is read directly in the frontend scripts and is not present in `.env.example`. Add it to your `.env` to enable maps and location autocomplete.

---

<a id="route-reference"></a>

## 🗺️ Route Reference

### Public & Member Routes

| Method | URI | Description |
| :--- | :--- | :--- |
| `GET` | `/` | Home page |
| `GET` | `/itineraries` | Itinerary listing |
| `POST` | `/itineraries` | AJAX itinerary filtering |
| `GET` | `/itineraries/{slug}` | Single itinerary |
| `GET` | `/tags/{slug}` | Itineraries by tag |
| `GET` | `/user/{username}` | Public member profile |
| `GET` | `/discover` | Discover page |
| `GET` | `/about` | About page |
| `GET` | `/term-of-use` | Terms of use |
| `GET` | `/privacy-policy` | Privacy policy |
| `GET` | `/sitemap.xml` | XML sitemap |
| `POST` | `/subscription` | Newsletter subscription |
| `POST` | `/favourites` | Add to favorites |
| `POST` | `/removefavourites` | Remove from favorites |
| `POST` | `/forgotpasswordcode` | Send password reset code |
| `POST` | `/forgotpassworddb` | Reset password with code |
| `GET` | `/login` · `/register` | Member authentication |
| `GET` | `/dashboard` | Member dashboard |
| `GET` | `/profile` | Member profile |
| `GET` | `/create-itinerary` | Start / resume an itinerary draft |
| `GET` | `/edit-itinerary/{id}` | Edit an itinerary |
| `GET` | `/create-itinerary-day/{id}` | Add a day |
| `POST` | `/itineraries_store` | Save itinerary |
| `POST` | `/single_itinerary_cover_upload` | Upload cover image |
| `POST` | `/single_itinerary_gallery_upload` | Upload gallery images |
| `POST` | `/itinerary/{itinerary}/comments` | Add comment |
| `DELETE` | `/comments/{comment}` | Delete comment |
| `POST` | `/comments/{comment}/like-dislikes` | React to comment |

### Admin Routes (`/admin` prefix)

| Method | URI | Description |
| :--- | :--- | :--- |
| `GET/POST` | `/admin/login` | Admin authentication |
| `GET` | `/admin/dashboard` | Admin dashboard |
| `RESOURCE` | `/admin/itineraries` | Itinerary CRUD + day/activity AJAX |
| `RESOURCE` | `/admin/users` | Member management |
| `RESOURCE` | `/admin/categories` | Category management |
| `RESOURCE` | `/admin/tags` | Tag management |
| `RESOURCE` | `/admin/itinerarylocation` | Location management |
| `GET/POST` | `/admin/itinerarylocation/uploadexcel` | Excel location import |
| `RESOURCE` | `/admin/crudpages` | Dynamic pages CMS |
| `RESOURCE` | `/admin/homesettings` | Home page settings |
| `GET/POST` | `/admin/settings` | Global site settings |
| `GET` | `/admin/media-libarary` | Media library |
| `RESOURCE` | `/admin/roles` | Roles |
| `RESOURCE` | `/admin/permissions` | Permissions |
| `RESOURCE` | `/admin/admins` | Admin users |

> [!NOTE]
> Admin routes are protected by the `auth:admin` guard and the custom `ensure_has_permission` middleware.

---

<a id="database-schema"></a>

## 🗄️ Database Schema

```mermaid
erDiagram
    USERS ||--o{ ITINERARIES : creates
    USERS ||--o{ FAVORITES : saves
    USERS ||--o{ COMMENTS : writes
    ITINERARIES ||--o{ ITINERARY_DAYS : has
    ITINERARIES ||--o{ COMMENTS : receives
    ITINERARIES ||--o{ FAVORITES : bookmarked_in
    ITINERARIES ||--o{ ITINERARY_GALLERIES : contains
    ITINERARIES }o--|| ITINERARY_LOCATIONS : located_at
    ITINERARY_DAYS ||--o{ ITINERARY_ACTIVITIES : contains
    COMMENTS ||--o{ LIKE_DISLIKES : reactions
    USERS ||--o{ LIKE_DISLIKES : reacts
```

### Main Tables

| Table | Purpose |
| :--- | :--- |
| `users` | Member accounts, profiles, social links, avatars, featured flag |
| `admins` | Admin accounts (separate guard) |
| `itineraries` | Trips with SEO, location, tags, visibility, status, duration |
| `itinerary_days` | Day-by-day structure for each itinerary |
| `itinerary_activities` | Activities within a day (time, title, description, location) |
| `itinerary_galleries` | Gallery images per itinerary |
| `itinerary_locations` | Reusable locations with address and coordinates |
| `categories` / `tags` | Content taxonomies |
| `itineraries_tags` / `itineraries_categories` | Taxonomy associations |
| `favorites` | Member wishlists |
| `comments` | Itinerary comments |
| `like_dislikes` | Comment reactions |
| `subscriptions` | Newsletter subscribers |
| `forgot_password_codes` | One-time password reset codes |
| `crud_pages` | Dynamic CMS pages with SEO fields |
| `home_settings` | Home page banner, about, logo, and icon |
| `settings` | Global key/value site settings |
| `sitemaps` | Sitemap generation support |
| `roles`, `permissions`, `model_has_roles`, `model_has_permissions`, `role_has_permissions` | Spatie ACL tables |

---

<a id="media-storage"></a>

## 🖼️ Media & File Storage

| Asset | Location |
| :--- | :--- |
| Itinerary cover images | `public/frontend/itineraries/` |
| Member avatars | `public/frontend/profile_pictures/` |
| Site logo / favicon / CMS images | `public/frontend/img/` |
| Media library files | `public/storage/media/` |
| Generated thumbnails | `public/storage/media/thumbs/` |

The media library uses a **public disk symlink**:

```bash
php artisan storage:link
```

Ensure the following directories are writable by the web server:

```text
storage/
bootstrap/cache/
public/frontend/itineraries/
public/frontend/profile_pictures/
public/frontend/img/
public/storage/
```

---

<a id="notes"></a>

## 📝 Notes & Considerations

> [!IMPORTANT]
> The `mytinerycms.sql` dump is the most complete schema. The base migrations do not include every column used by the application (for example `users.bio`, `users.facebook`, `tags.slug`, and `itineraries.excerpt`). Import the SQL dump for a fully functional installation.

> [!TIP]
> Set `APP_DEBUG=false` and `APP_ENV=production` before deploying, then run:
> ```bash
> php artisan config:cache
> php artisan route:cache
> php artisan view:cache
> npm run production
> ```

> [!NOTE]
> The bundled SQL dump uses the MyISAM engine and contains demo records. Review and sanitize the data before using it in production.

- **Queues:** `QUEUE_CONNECTION=sync` by default. Configure Redis/database queues for background mail in production.
- **Cache:** `CACHE_DRIVER=file` by default; Redis is recommended for larger deployments.
- **Uploads:** Local disk is used; adapt the storage configuration if moving to S3 or another driver.
- **Maps:** Without a valid `GOOGLE_MAP_API_KEY`, map sections and places autocomplete will not load.
- **Mail:** Password reset and newsletter features require working SMTP credentials.

---

<a id="testing"></a>

## 🧪 Testing

The project includes Laravel's PHPUnit setup with example Feature and Unit tests.

```bash
# Run the full test suite
php artisan test

# Or use PHPUnit directly
vendor/bin/phpunit
```

Test configuration is defined in `phpunit.xml`.

---

<a id="contributing"></a>

## 🤝 Contributing

Contributions, issues, and feature requests are welcome.

1. Fork the repository
2. Create a feature branch
   ```bash
   git checkout -b feature/amazing-feature
   ```
3. Commit your changes
   ```bash
   git commit -m "feat: add amazing feature"
   ```
4. Push the branch
   ```bash
   git push origin feature/amazing-feature
   ```
5. Open a Pull Request

Please keep changes consistent with the existing Laravel conventions and include tests where appropriate.

---

<a id="security"></a>

## 🔒 Security

If you discover a security vulnerability, please **do not** open a public issue. Instead, report it privately to the maintainer:

- **GitHub:** [@zakeerio](https://github.com/zakeerio)
- **LinkedIn:** [in/zakeerio](https://www.linkedin.com/in/zakeerio/)

All security reports will be reviewed and addressed promptly.

---

<a id="license"></a>

## 📄 License

This project is open-sourced software licensed under the **MIT License**.

```text
MIT License

Copyright (c) 2023 Zahid Ali Keerio
```

See the [LICENSE](LICENSE) file for full details.

---

<a id="author"></a>

## 👨‍💻 Author

<div align="center">

### Zahid Ali Keerio

**Senior Laravel & PHP Backend Engineer · SaaS & eCommerce Developer**

*10+ years building scalable web applications, REST APIs, backend systems, and Shopify integrations.*

📍 Pakistan · 🌍 Available for remote & international opportunities

[![GitHub](https://img.shields.io/badge/GitHub-zakeerio-181717?style=for-the-badge&logo=github&logoColor=white)](https://github.com/zakeerio)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-Connect-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/zakeerio/)
[![Portfolio](https://img.shields.io/badge/Portfolio-DevNuro-00B8D9?style=for-the-badge&logo=googlechrome&logoColor=white)](https://devnuro.pixeltechnosol.com/)
[![Agency](https://img.shields.io/badge/Pixel_TechnoSol-Website-2563EB?style=for-the-badge&logo=googlechrome&logoColor=white)](https://pixeltechnosol.com/)

</div>

### Core Expertise

| Area | Technologies |
| :--- | :--- |
| **Backend** | PHP 8+, Laravel, CodeIgniter, REST APIs, authentication & authorization |
| **Architecture** | MVC, services, actions, repository pattern, multi-tenant SaaS backends |
| **Databases** | MySQL, MongoDB, schema design, indexing, query optimization |
| **Performance** | Redis, caching, queues, background jobs, N+1 elimination |
| **eCommerce** | Shopify, Shopify Liquid, Shopify Admin API, WooCommerce |
| **Frontend** | JavaScript, Node.js, React, Next.js, HTML5, CSS3, Tailwind CSS |
| **Infrastructure** | Git, GitHub, Docker, Linux, Ubuntu, Nginx, Postman |
| **AI Integrations** | OpenAI APIs, AI-powered features, workflow automation |

### Connect

- **GitHub:** [github.com/zakeerio](https://github.com/zakeerio)
- **LinkedIn:** [linkedin.com/in/zakeerio](https://www.linkedin.com/in/zakeerio/)
- **Portfolio:** [devnuro.pixeltechnosol.com](https://devnuro.pixeltechnosol.com/)
- **Agency:** [pixeltechnosol.com](https://pixeltechnosol.com/)

---

<div align="center">

### ⭐ If you find this project useful, consider giving it a star!

**Built with ❤️ using Laravel**

[⬆ Back to Top](#top)

</div>
