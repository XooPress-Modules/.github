# XooPress Modules

Welcome to the module repository for **XooPress** – a collection of plug-and-play extensions following the XOOPS-style module architecture.

## What are XooPress Modules?

Modules are self-contained packages that add specific functionality to your XooPress site. They can be installed, activated, deactivated, and uninstalled via the admin panel without affecting the core system.

## Module Structure
```text
modules/ModuleName/
├── module.php # Definition: name, version, routes, callbacks
├── bootstrap.php # Runs on every request
├── routes.php # Additional routes
├── Controllers/ # MVC controllers
├── Models/ # Database models
├── views/ # Templates
└── locales/ # Translations (.mo files)
```


## Available Modules

| Module | Description | Status |
|--------|-------------|--------|
| [System](https://github.com/XooPress-Modules/System) | Core: auth, admin, users, settings | ✅ Stable |
| [Content](https://github.com/XooPress-Modules/Content) | Posts, pages, categories, custom types | ✅ Stable |
| [Wiki](https://github.com/XooPress-Modules/Wiki) | Collaborative wiki with Markdown support | ✅ Stable |
| [Gallery](https://github.com/XooPress-Modules/Gallery) | Image galleries and albums | 🚧 Beta |
| [Forms](https://github.com/XooPress-Modules/Forms) | Drag-and-drop form builder | 🚧 Beta |
| [SEO](https://github.com/XooPress-Modules/SEO) | Meta tags, sitemaps, redirects | 📝 Planned |
| [E-commerce](https://github.com/XooPress-Modules/Ecommerce) | Online store functionality | 📝 Planned |

## Module States

| State | Description |
|-------|-------------|
| **Not Installed** | Files exist but not registered in DB |
| **Installed (Active)** | DB record exists, routes/services/translations loaded |
| **Installed (Inactive)** | DB record exists, data preserved but not loaded |
| **Uninstalled** | Tables dropped, DB record removed |

## Creating a Module

See the [Module Development Guide](https://docs.xoopress.org/modules/development) for complete documentation.

### Basic `module.php` template:

```php
return [
    'name'        => 'MyModule',
    'version'     => '1.0.0',
    'description' => 'Module description',
    'dependencies' => ['System'],
    'services' => [
        'mymodule.service' => fn($c) => new MyService($c->get('database')),
    ],
    'routes' => [
        ['method' => 'GET', 'pattern' => '/mymodule', 'handler' => [Controller::class, 'index']],
    ],
    'install' => function($c) { /* create tables */ },
    'uninstall' => function($c) { /* drop tables */ },
];
```
## Contributing
- Fork the module repository

- Create a feature branch

- Submit a pull request

- Follow coding standards (PSR-12)

## Reporting Issues
Please use the issue tracker of the specific module repository.

## License
All modules are licensed under GPL-3.0-or-later unless specified otherwise.

_**Extend XooPress with powerful modules.**_

