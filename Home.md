# Welcome to the H-Blog-Manager-Script Wiki!

## Introduction

H-Blog-Manager-Script is a powerful and flexible blog management script designed to cater to developers and administrators. This Wiki serves as a comprehensive guide to help you understand, install, and customize the application.

## Table of Contents

1. [Getting Started](https://github.com/HenenTheProgrammer/H-Blog-Manager-Script/README.md)
   - [System Requirements](https://github.com/HenenTheProgrammer/H-Blog-Manager-Script/README.md)
   - [Installation](https://github.com/HenenTheProgrammer/H-Blog-Manager-Script/README.md)

2. [Configuration](#configuration)
   - [Database Configuration](https://github.com/HenenTheProgrammer/H-Blog-Manager-Script/README.md)
   - [Encryption Key](https://github.com/HenenTheProgrammer/H-Blog-Manager-Script/README.md)
   - [No-Reply Email Address](https://github.com/HenenTheProgrammer/H-Blog-Manager-Script/README.md)

3. [Admin Management](https://github.com/HenenTheProgrammer/H-Blog-Manager-Script/README.md)
   - [Default Admin Login](https://github.com/HenenTheProgrammer/H-Blog-Manager-Script/README.md)
   - [Custom Templates](https://github.com/HenenTheProgrammer/)

4. [Developers](#developers)
   - [Template Creation Guidelines](https://github.com/HenenTheProgrammer/H-Blog-Manager-Script/wiki/Template-Creation-Guidelines)
   - [Additional Templates](https://github.com/HenenTheProgrammer/)

5. [Sitemaps and RSS Feed](#sitemaps-and-rss-feed)

6. [License](https://github.com/HenenTheProgrammer/H-Blog-Manager-Script/blob/main/LICENSE)

7. [Contact](https://github.com/HenenTheProgrammer/)

## 1. Getting Started

### System Requirements

H-Blog-Manager-Script requires PHP 7 and above. Additionally, it utilizes a MySQL database (compatible version required).

### Installation

To install the application, follow the steps outlined in the [Installation Guide](https://github.com/HenenTheProgrammer/H-Blog-Manager-Script/wiki/Installation).

## 2. Configuration

### Database Configuration

In the `index.php` file, set up the database connection:

```php
$database = new Database\Connection('database_host', 'database_user', 'database_password', 'database_name');
```

### Encryption Key

Set a strong encryption key in the `index.php` file:

```php
$GLOBALS['encryption_key'] = 'your_strong_key';
```

### No-Reply Email Address

Set the no-reply email address for sending emails:

```php
$GLOBALS['webmaster'] = 'webmaster@email.com';
```

## 3. Admin Management

### Default Admin Login

- Email: `admin@webmaster.com`
- Password: `password`

Upon initial login, change the default password for security reasons.

### Custom Templates

Developers can build custom website and email templates. Learn more about customizing templates [here](https://github.com/HenenTheProgrammer/H-Blog-Manager-Script/wiki/Template-Creation-Guidelines).

## 4. Developers

### Template Creation Guidelines

When creating templates for the application, developers should follow the [Template Creation Guidelines](https://github.com/HenenTheProgrammer/H-Blog-Manager-Script/README.md).

### Additional Templates

Explore additional templates on [HenenTheProgrammer Templates](https://github.com/HenenTheProgrammer).

## 5. Sitemaps and RSS Feed

The application automatically generates sitemaps and an RSS feed. Learn more [here](https://github.com/HenenTheProgrammer/H-Blog-Manager-Script).

## 6. License

The application is licensed under the [H-Blog-Manager-Script License](https://github.com/HenenTheProgrammer/H-Blog-Manager-Script/LICENSE). Review the license terms before using the application.

## 7. Contact

For support, suggestions, or inquiries, feel free to reach out:

- [Facebook](https://facebook.com/HenenTheProgrammer)
- [GitHub](https://github.com/HenenTheProgrammer)
- [LinkedIn](https://linkedin.com/in/HenenTheProgrammer)
- [Instagram](https://instagram.com/henentheprogrammer)
- Email: [henen.programmer@proton.me](mailto:henen.programmer@proton.me)

Thank you for using H-Blog-Manager-Script!