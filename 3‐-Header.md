# WordPress Theme Header Documentation

file path: [wp-content/themes/noorlms-portal-theme/header.php](wp-content/themes/noorlms-portal-theme/header.php)

## Overview
The header file is a critical component of a WordPress theme. It handles the rendering of the `<head>` section and everything up to the start of the main content. This file is included using `get_header()` in template files and defines the initial structure and functionality of the theme.

---

## File Name
`header.php`

---

## Purpose
1. Displays the metadata for the website, including character set and WordPress-specific hooks.
2. Sets up the main structure of the page.
3. Handles user-specific elements such as notifications and logout functionality.
4. Provides a responsive and dynamic sidebar menu.

---

## File Structure

### 1. Doctype and HTML Declaration
The file begins with the declaration of the document type and sets language attributes dynamically:
```php
<!doctype html>
<html <?php language_attributes(); ?>>
```

### 2. Head Section
The `<head>` section includes:
- Character set declaration.
- A profile link for backward compatibility.
- WordPress hooks for adding scripts, styles, and metadata:
```php
<head>
    <meta charset="<?php bloginfo( 'charset' ); ?>">
    <link rel="profile" href="http://gmpg.org/xfn/11">
    <?php wp_head(); ?>
</head>
```

### 3. Body Tag and Initialization
The `<body>` tag includes dynamic class attributes for better styling and WordPress hooks for custom content:
```php
<body <?php body_class(); ?>>
<?php wp_body_open(); ?>
```

### 4. Page Wrapper
A wrapper div encapsulates the page content:
```php
<div id="page" class="site">
```

### 5. Ajax Loader
An AJAX loader element is defined for asynchronous content loading:
```php
<div class="ajax-loader-wrapper">
    <div id="ajax-loader"><div class="spinner"></div></div>
</div>
```

### 6. Header Section
The header includes:
- A hamburger menu toggle.
- A search input field.
- User-specific elements such as notifications and a logout button:
```php
<header class="l-header">
    <div class="l-header__inner clearfix">
        <div class="c-header-icon js-hamburger">
            <div class="hamburger-toggle">
                <span class="bar-top"></span>
                <span class="bar-mid"></span>
                <span class="bar-bot"></span>
            </div>
        </div>
        <div class="c-search">
            <input class="c-search__input u-input" placeholder="Search..." type="text"/>
        </div>
        <div class="header-icons-group">
            <!-- Notifications and Logout Button -->
        </div>
    </div>
</header>
```

### 7. Sidebar Menu
The sidebar provides navigation links with user-specific options:
```php
<div class="l-sidebar">
    <div class="logo">
        <a href="<?= site_url() ?>" class="logo__txt">
            <img alt="" src="<?= get_stylesheet_directory_uri() ?>/assets/images/logo.png">
        </a>
    </div>
    <div class="l-sidebar__content">
        <nav class="c-menu js-menu">
            <ul class="u-list">
                <li class="c-menu__item is-active">
                    <a href="#dashboard" class="c-menu__item__inner">
                        <i class="fa fa-home"></i>
                        <span class="c-menu-item__title">Dashboard</span>
                    </a>
                </li>
                <!-- Other menu items -->
            </ul>
        </nav>
    </div>
</div>
```

### 8. Content Area
The main content container is defined:
```php
<div id="content" class="site-content template-container">
```

---

## Key Features

### WordPress Hooks
- `wp_head`: Allows themes and plugins to add elements like styles and scripts to the `<head>` section.
- `wp_body_open`: Adds custom elements immediately after the opening `<body>` tag.

### User-Specific Elements
- Notifications are fetched dynamically using `bp_notifications_get_notifications_for_user()`.
- Logout functionality is handled using a custom shortcode: `[ajax_logout_button]`.

### Responsive Navigation
- The sidebar menu dynamically adjusts based on user roles and includes tooltips for better usability.

---

## Customization Tips
1. **Metadata**: Add custom `<meta>` tags in the `<head>` section if needed.
2. **Notifications**: Modify the notification logic based on additional user requirements.
3. **Sidebar Menu**: Extend the navigation to include more features or custom links.

---

## Related Links
- [WordPress Theme Handbook](https://developer.wordpress.org/themes/)
- [BuddyPress Documentation](https://buddypress.org/documentation/)

