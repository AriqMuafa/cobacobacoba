<!-- .github/copilot-instructions.md -->
# Copilot instructions — test-app (Laravel 12)

Purpose
- Help AI agents be immediately productive in this Laravel application skeleton.

Quick setup (exact commands)
- Install PHP deps: `composer install`
- Install JS deps: `npm install`
- Bring full dev environment up (runs server, queue listener, logs, Vite): `composer run dev`
- One-time project bootstrap (env, keys, migrate, build): `composer run setup`
- Run tests: `composer test` (shortcut for `php artisan test`). Alternates: `./vendor/bin/pest` or `./vendor/bin/phpunit`.

Big picture architecture (what to read first)
- Framework: Laravel (see `composer.json`). Entry is `public/index.php`.
- Routing: `routes/web.php` (HTTP routes). Example: root route returns the `welcome` view.
- Controllers: `app/Http/Controllers` (base `Controller.php`). Follow MVC: controllers -> views.
- Models: `app/Models` (domain objects; `User.php` exists).
- Views: `resources/views` (Blade templates, e.g. `resources/views/welcome.blade.php`).
- Database: `database/migrations` (schema), `database/factories` (test fixtures), `database/seeders`.
- Assets/build: `vite.config.js` + `package.json` (`npm run dev` / `npm run build`) with `laravel-vite-plugin`.

Project-specific workflows & patterns
- Full dev environment: use `composer run dev` (Composer script runs several processes using `concurrently`: `php artisan serve`, `php artisan queue:listen`, `php artisan pail`, and Vite). Prefer this over starting pieces manually.
- Local DB bootstrap: composer post-create hooks create `database/database.sqlite` if missing; the `setup` script runs migrations. Agents modifying migrations should consider the sqlite dev convenience.
- Tests: project includes Pest + PHPUnit. Use `composer test` during CI and local quick runs. Use `php artisan test` when you need Laravel's test runner environment.
- Formatting & tooling: `laravel/pint` exists in dev deps — run `./vendor/bin/pint` if formatting is required.

Integration points & external dependencies
- Queue: `php artisan queue:listen` is used in the dev flow — changes to queued jobs affect local dev processes.
- Background helpers: `laravel/pail` appears in dev deps and is invoked by dev script; investigate `php artisan pail` if logs/streams are relevant.
- Docker: `laravel/sail` present; CI or contributor who prefers containers may use Sail commands (not enforced by scripts here).
- JS toolchain: Vite + Tailwind + Alpine (see `package.json` and `tailwind.config.js`). Frontend assets are built with `npm run build`.

Conventions to follow
- PSR-4 namespacing: `App\\` => `app/` (see `composer.json` autoload). Keep controllers in `App\\Http\\Controllers`, models in `App\\Models`.
- Tests live under `tests/` and use the `Tests\\` namespace (autoload-dev configured).
- Blade templates: use `resources/views` and `@extends` / `@section` patterns. Example: `routes/web.php` returns `view('welcome')`.

Where to look for changes and examples
- Public entry: public/index.php
- Routes: routes/web.php
- Controllers: app/Http/Controllers/Controller.php
- Models: app/Models/User.php
- Views: resources/views/welcome.blade.php
- Migrations: database/migrations/*
- Composer scripts: composer.json (see `setup`, `dev`, `test`)
- JS build: package.json, vite.config.js, tailwind.config.js

Tasks AI agents should attempt first
1. Run `composer install` and `npm install` locally to ensure dependencies resolve.
2. Run `composer run setup` to create `.env`, key, migrations and a dev sqlite if needed.
3. Start the dev environment with `composer run dev` to reproduce local processes.
4. Run `composer test` and inspect failing tests before changing code.

Notes / caveats
- The repo is a Laravel skeleton; some default files are present (README, default migrations). Confirm intended environment (sqlite vs MySQL) before changing DB configs.
- Composer scripts run multiple system processes; if modifying `composer.json` scripts, ensure `concurrently` usage and quoting remain valid.

If anything here is unclear or you want the agent to prefer a different workflow (Docker/Sail, MySQL, or remote services), tell me which and I will update these instructions.
