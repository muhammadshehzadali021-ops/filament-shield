# Filament Shield

A Laravel Filament plugin that adds **roles and permissions (RBAC)** support to your Filament admin panel using Spatie’s permissions system, enabling fine-grained access control for resources, pages, widgets, and custom actions.

## 🚀 Features

- Role-based access control (RBAC) for Filament
- Manage roles and permissions from the admin panel
- Control access to resources, pages, and widgets
- Easy integration with Spatie Permissions
- Clean UI inside Filament admin

## 🛠️ Tech Stack

- PHP (Laravel)
- Filament Admin Panel (v2+)
- Spatie Laravel Permission package
- Livewire & Blade UI

## 📦 Installation

1. Clone the repository:
   ```bash
   git clone https://github.com/muhammadshehzadali021-ops/filament-shield.git
````

2. Navigate to the project:

   ```bash
   cd filament-shield
   ```
3. Install dependencies:

   ```bash
   composer install
   ```
4. Copy environment file:

   ```bash
   cp .env.example .env
   ```
5. Generate app key:

   ```bash
   php artisan key:generate
   ```
6. Configure database in `.env`
7. Run migrations:

   ```bash
   php artisan migrate
   ```

## 🛡️ Setup & Usage

* Make sure you have Spatie Permissions installed:

  ```bash
  composer require spatie/laravel-permission
  ```
* Publish and migrate permissions:

  ```bash
  php artisan vendor:publish --tag=permission-migrations
  php artisan migrate
  ```
* Use Shield inside Filament to manage roles & permissions via UI.

## 📌 Example

Create a role and assign permissions:

```php
use Spatie\Permission\Models\Role;
use Spatie\Permission\Models\Permission;

$role = Role::create(['name' => 'editor']);
$permission = Permission::create(['name' => 'edit posts']);
$role->givePermissionTo($permission);
```

## 🤝 Contributing

Contributions, bug reports, and feature requests are welcome!
Please open an issue or submit a pull request.

## 📄 License

This project is licensed under the **MIT License**.

```
::contentReference[oaicite:0]{index=0}
```
