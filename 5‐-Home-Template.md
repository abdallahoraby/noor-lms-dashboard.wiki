# WordPress Home Template Documentation

file path: [wp-content/themes/noorlms-portal-theme/template-home.php](wp-content/themes/noorlms-portal-theme/template-home.php)

## Overview
The `Home` template is a custom page template designed to serve as the homepage of a WordPress site. It is built to handle specific user roles (like `student`) and dynamically load content using AJAX for better performance and user experience.

---

## File Name
`template-home.php`

---

## Purpose
1. Provides a structured layout for the homepage.
2. Dynamically loads content for logged-in users based on their roles.
3. Redirects non-logged-in users to the login page.

---

## File Structure

### 1. Template Name Declaration
The template begins with the declaration of its name:
```php
/**
 * Template Name: Home
 */
```
This allows the template to appear as a selectable option in the WordPress admin when creating or editing pages.

### 2. Include Header
The template includes the header of the theme:
```php
<?php get_header(); ?>
```
This ensures consistency with the overall site design.

### 3. Check for Logged-In Users
The code verifies if a user is logged in:
```php
if (is_user_logged_in()):
```

#### - Fetching User Information
If logged in, it retrieves the current user object:
```php
$user = wp_get_current_user();
```

#### - Role-Based Content
For users with the `student` role, content is dynamically loaded using AJAX:
```php
if ( in_array('student', (array) $user->roles) ):
    // AJAX template loading logic
```

### 4. AJAX Content Loading
The `student-dashboard` template part is loaded via an AJAX request. The script:
- Displays a loader while the request is processed.
- Sends a POST request to the server to load the desired template part.
- Handles the response to dynamically update the content container.

#### Key Script Code
```php
<script>
    jQuery(document).ready(function($) {
        $('.ajax-loader-wrapper').show();
        $.ajax({
            url: ajax_object.ajax_url,
            type: 'POST',
            data: {
                action: 'load_template_part',
                template_name: 'student-dashboard',
                security: ajax_object.nonce
            },
            success: function(response) {
                if (response.success) {
                    $('.template-container').html(response.data);
                } else {
                    $('.template-container').html('Try reloading the page.');
                    console.log('[Error loading template part]');
                }
            },
            error: function() {
                console.log('[Error loading template part]');
            },
            complete: function() {
                $('.ajax-loader-wrapper').hide();
            }
        });
    });
</script>
```

### 5. Redirect Non-Logged-In Users
If the user is not logged in, they are redirected to the login page:
```php
wp_redirect(wp_login_url());
exit;
```

### 6. Include Footer
The template ends with the inclusion of the footer:
```php
<?php get_footer(); ?>
```

---

## Key Features

### AJAX-Based Template Loading
- Ensures a smoother user experience by loading specific content dynamically without refreshing the page.

### Role-Based Logic
- Customizes the homepage content based on user roles, providing relevant data for specific users (e.g., `student` role).

### Security
- Uses a security nonce (`ajax_object.nonce`) to protect the AJAX request from malicious attacks.

### User Redirect
- Ensures non-logged-in users are redirected to the login page for proper access control.

---

## Customization Tips
1. **Modify AJAX Behavior**:
   - Update the `template_name` parameter to load different templates based on your requirements.
2. **Add More Roles**:
   - Extend the role-checking logic to handle additional user roles and display appropriate content.
3. **Styling**:
   - Style the loader and content container for a more polished look.

---

## Related Links
- [WordPress Template Hierarchy](https://developer.wordpress.org/themes/basics/template-hierarchy/)
- [wp_get_current_user() Function](https://developer.wordpress.org/reference/functions/wp_get_current_user/)
- [Using AJAX in WordPress](https://developer.wordpress.org/plugins/javascript/ajax/)

