# Laravel 12 Simple REST API Book - AI Agent Instructions

## Project Overview
This is a **Laravel 12** application (PHP 8.2+) configured for building REST APIs. The project is named "simple-rest-api-book" suggesting it's designed for a book-related REST API service. Currently in skeleton/starter state with no custom controllers or API routes implemented yet.

## Architecture & Structure

### Core Framework Setup
- **Laravel 12** with modern PHP 8.2+ features (property hooks, typed properties)
- **Database**: SQLite (default) with support for MySQL/PostgreSQL configured
- **Frontend**: Vite + Tailwind CSS v4 for asset compilation
- **Testing**: PHPUnit 11.5+ with Feature and Unit test suites
- **Development Server**: Laragon on Windows (check environment)

### Key Directories
- `app/Http/Controllers/` - Only base `Controller.php` exists; API controllers need to be created here
- `app/Models/` - Eloquent models (only `User.php` currently)
- `routes/` - `web.php` exists but NO `api.php` yet (must be created for REST APIs)
- `database/migrations/` - Standard Laravel auth/cache/jobs migrations
- `tests/Feature/` and `tests/Unit/` - PHPUnit test structure

### Missing Critical Files (Likely Needed for REST API)
- **`routes/api.php`** - Not created yet; needed for API routing
- API Controllers in `app/Http/Controllers/`
- API Resources/Requests for structured JSON responses
- API authentication setup (Sanctum/Passport not installed)

## Development Workflows

### Initial Setup (Automated)
```bash
composer setup
```
This runs: `composer install` → `.env` setup → key generation → migrations → `npm install` → `npm run build`

### Development Server (Multi-Process)
```bash
composer dev
```
Runs concurrently: Laravel server (port 8000) + queue worker + Pail logs + Vite dev server

### Testing
```bash
composer test
# Or directly: php artisan test
```
- Uses in-memory SQLite (`:memory:`) for tests
- Feature tests in `tests/Feature/`, Unit tests in `tests/Unit/`
- Test database automatically uses `DB_CONNECTION=sqlite` and `DB_DATABASE=:memory:`

### Code Quality
```bash
vendor/bin/pint        # Laravel Pint (PHP CS Fixer)
```

## Project-Specific Conventions

### Database Configuration
- **Default**: SQLite (`database/database.sqlite`)
- Connection defined in `config/database.php` with `DB_CONNECTION=sqlite`
- Foreign key constraints enabled by default
- For MySQL: uncomment `DB_HOST`, `DB_PORT`, `DB_DATABASE`, `DB_USERNAME`, `DB_PASSWORD` in `.env`

### Routing Pattern
- **Web routes**: `routes/web.php` (currently only welcome page)
- **API routes**: Need to create `routes/api.php` and register in `bootstrap/app.php`:
  ```php
  ->withRouting(
      web: __DIR__.'/../routes/web.php',
      api: __DIR__.'/../routes/api.php',  // Add this
      commands: __DIR__.'/../routes/console.php',
      health: '/up',
  )
  ```

### Model Conventions
- Uses modern `casts()` method instead of `$casts` property (Laravel 12 feature)
- `protected $fillable` for mass assignment
- `protected $hidden` for JSON serialization exclusions
- See `User.php` for reference pattern

### Frontend Asset Handling
- Vite config in `vite.config.js` with Tailwind CSS v4 plugin
- Assets: `resources/css/app.css` and `resources/js/app.js`
- Run `npm run dev` for hot-reload or `npm run build` for production

### Environment Variables
- Session and cache default to `database` driver (not file)
- Queue connection: `database` (requires `jobs` table migration)
- Logging: `stack` channel with `single` stack
- Mail: `log` driver (check `storage/logs/laravel.log` for emails)

## Integration Points

### Authentication (Not Yet Configured)
- Standard User model exists with password hashing
- No API authentication (Sanctum/Passport) installed yet
- For REST APIs, install: `composer require laravel/sanctum`

### Queue System
- Uses database driver by default
- Worker started by `composer dev` script
- Jobs table migration already exists (`0001_01_01_000002_create_jobs_table.php`)

### Artisan Commands
Key commands for development:
```bash
php artisan make:controller BookController --api     # Create API controller
php artisan make:model Book -mf                       # Model + migration + factory
php artisan make:resource BookResource                # API resource
php artisan make:request StoreBookRequest             # Form request
php artisan migrate                                   # Run migrations
php artisan db:seed                                   # Seed database
php artisan route:list                                # List all routes
php artisan tinker                                    # REPL for testing
```

## Common Patterns for REST API Development

### Creating API Endpoints
1. Create route file: `routes/api.php` (prefix `/api` automatic)
2. Register in `bootstrap/app.php` using `->withRouting(api: ...)`
3. Create controller: `php artisan make:controller BookController --api`
4. Create resource: `php artisan make:resource BookResource`
5. Example route:
   ```php
   Route::apiResource('books', BookController::class);
   ```

### Response Format
Use API Resources for consistent JSON responses:
```php
return BookResource::collection($books);
return new BookResource($book);
```

### Validation
Create Form Requests for validation:
```php
php artisan make:request StoreBookRequest
```

### Testing APIs
Use `$this->postJson()`, `$this->getJson()` in Feature tests:
```php
$response = $this->getJson('/api/books');
$response->assertStatus(200)->assertJsonStructure(['data']);
```

## Important Notes
- No custom business logic implemented yet - this is a fresh Laravel install
- Project runs on **Windows/Laragon** - use forward slashes in paths, `bash.exe` for commands
- Health check endpoint available at `/up` (Laravel 12 feature)
- Composer scripts handle most common workflows - prefer `composer test` over direct PHPUnit
