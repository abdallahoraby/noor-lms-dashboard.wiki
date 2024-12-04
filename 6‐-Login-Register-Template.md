# WordPress Login Register Template Documentation

file path: [wp-content/themes/noorlms-portal-theme/template-login-register.php](wp-content/themes/noorlms-portal-theme/template-login-register.php)

## Overview
The `Login Register` template is a custom WordPress page template designed to provide a combined login and registration interface. It utilizes a modular approach by including a separate template part for the login and registration functionality.

---

## File Name
`template-login-register.php`

---

## Purpose
1. Displays a login and registration form for users.
2. Separates functionality into reusable template parts for better organization.

---

## File Structure

### 1. Template Name Declaration
The file begins with a comment block that declares its name:
```php
/**
 * Template Name: Login Register
 */
```
This ensures that the template appears as an option in the WordPress page editor.

### 2. Include Header
The template includes the site’s header to maintain consistency:
```php
<?php get_header(); ?>
```

### 3. Include Template Part
The `template-login-register` template part is included to handle the login and registration functionality:
```php
<?php get_template_part('template-parts/template-login-register'); ?>
```
This approach ensures the code remains modular and maintainable.

### 4. Include Footer
The template concludes by including the site’s footer:
```php
<?php get_footer(); ?>
```
This ensures a consistent footer across all pages.

---

## Key Features

### Modular Design
- The use of `get_template_part()` allows for better code organization and reusability.

### Simplicity
- The file focuses solely on structuring the page, delegating functional aspects to the included template part.

### Compatibility
- By including the header and footer, the template integrates seamlessly with the overall theme design.

---

## Customization Tips
1. **Extend Functionality**:
   - Modify the `template-login-register` file to add custom fields or features for the login/register forms.
2. **Styling**:
   - Apply specific CSS styles to the login/register form to match the theme’s design.
3. **Validation and Security**:
   - Ensure proper validation and security checks are implemented in the `template-login-register` file.

---

## Related Links
- [WordPress Template Hierarchy](https://developer.wordpress.org/themes/basics/template-hierarchy/)
- [get_template_part() Function](https://developer.wordpress.org/reference/functions/get_template_part/)