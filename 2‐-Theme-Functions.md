# BuddyBoss Child Theme Documentation

file path: [wp-content/themes/noorlms-portal-theme/functions.php](wp-content/themes/noorlms-portal-theme/functions.php)

This document provides detailed explanations and usage guidelines for the customizations and functionalities added to the BuddyBoss Child Theme.

---

## Table of Contents
1. [Introduction](#introduction)
2. [Theme Setup](#theme-setup)
   - [Translation Setup](#translation-setup)
   - [Enqueuing Scripts and Styles](#enqueuing-scripts-and-styles)
3. [Custom Functions](#custom-functions)
   - [Bulk Insert Records](#bulk-insert-records)
   - [Custom Log Functionality](#custom-log-functionality)
   - [Body Class Customization](#body-class-customization)
   - [Login Template Override](#login-template-override)
   - [Redirect Non-Logged-In Users](#redirect-non-logged-in-users)
4. [File Inclusions](#file-inclusions)

---

## Introduction
The BuddyBoss Child Theme extends the parent BuddyBoss theme with custom features and scripts. This child theme includes functionality for translation, script/style management, custom logging, and user redirection logic.

---

## Theme Setup

### Translation Setup
**File:**
```php
function buddyboss_theme_child_languages() {
    load_theme_textdomain('buddyboss-theme', get_stylesheet_directory() . '/languages');
}
add_action('after_setup_theme', 'buddyboss_theme_child_languages');
```

**Description:**
- Enables translation for the child theme.
- To add translations, place `.mo` files in the `/languages/` directory.

**Note:**
If you prefer to translate only the child theme, update the text domain to `buddyboss-theme-child` in all files.

### Enqueuing Scripts and Styles
**File:**
```php
function buddyboss_theme_child_scripts_styles() {
    wp_enqueue_style('animate-css', get_stylesheet_directory_uri() . '/assets/css/animate.min.css');
    wp_enqueue_style('buddyboss-child-css', get_stylesheet_directory_uri() . '/assets/css/custom.css');

    wp_enqueue_script('buddyboss-child-js', get_stylesheet_directory_uri() . '/assets/js/custom.js', [], rand(1,100), true);

    wp_localize_script('buddyboss-child-js', 'ajax_object', [
        'ajax_url' => admin_url('admin-ajax.php'),
        'nonce'    => wp_create_nonce('ajax_nonce')
    ]);
}
add_action('wp_enqueue_scripts', 'buddyboss_theme_child_scripts_styles', 9999);
```

**Description:**
- Enqueues custom styles and scripts.
- Uses `wp_localize_script` to pass AJAX parameters.
- For deregistering scripts/styles from the parent theme, use `wp_deregister_script` or `wp_deregister_style`.

---

## Custom Functions

### Bulk Insert Records
**File:**
```php
function wpdb_bulk_insert($table, $rows) {
    global $wpdb;
    $columns = array_keys($rows[0]);
    $sql = "INSERT INTO `$table` (`" . implode('`, `', $columns) . "`) VALUES\n";
    $placeholders = [];
    $data = [];

    foreach ($rows as $row) {
        $rowPlaceholders = [];
        foreach ($row as $value) {
            $data[] = $value;
            $rowPlaceholders[] = is_numeric($value) ? '%d' : '%s';
        }
        $placeholders[] = '(' . implode(', ', $rowPlaceholders) . ')';
    }

    $sql .= implode(",\n", $placeholders);
    return $wpdb->query($wpdb->prepare($sql, $data));
}
```

**Description:**
- Inserts multiple rows into a database table.
- Ensures consistent column ordering and placeholders.
- Returns the number of rows affected.

### Custom Log Functionality
**File:**
```php
function addLog($table_name, $log_data) {
    global $wpdb;
    $log_table = $wpdb->prefix . $table_name;
    wpdb_bulk_insert($log_table, [$log_data]);
}
```

**Description:**
- Logs data into a custom database table.
- Uses the `wpdb_bulk_insert` function for efficient data insertion.

### Body Class Customization
**File:**
```php
function add_body_class_for_student($classes) {
    $classes[] = 'sidebar-is-reduced';
    if (current_user_can('administrator')) $classes[] = 'is-admin';
    if (is_user_logged_in() && !is_admin()) $classes[] = 'hide-admin-bar';
    if (is_login_page()) $classes[] = 'is-login-page';
    return $classes;
}
add_filter('body_class', 'add_body_class_for_student');
```

**Description:**
- Adds custom classes to the `<body>` tag based on user roles or page types.

### Login Template Override
**File:**
```php
function override_login_template() {
    if (!is_admin()) {
        $login_template = locate_template('template-login-register.php');
        if ($login_template) load_template($login_template);
    }
}
add_action('login_init', 'override_login_template');
```

**Description:**
- Overrides the default login page template with a custom template.
- Applies only on non-admin pages.

### Redirect Non-Logged-In Users
**File:**
```php
function redirect_non_logged_in_users() {
    if (!is_user_logged_in() && !is_page('login') && !is_admin()) {
        wp_redirect(wp_login_url());
        exit;
    }
}
add_action('template_redirect', 'redirect_non_logged_in_users');
```

**Description:**
- Redirects non-logged-in users to the login page.
- Appends subscription plan details to the URL if provided.

---

## File Inclusions
**Included Files:**
```php
require_once get_stylesheet_directory() . '/inc/custom-functions.php';
require_once get_stylesheet_directory() . '/inc/ajax-calls.php';
require_once get_stylesheet_directory() . '/inc/shortcodes.php';
```

**Description:**
- Includes additional PHP files for custom functions, AJAX calls, and shortcodes.

---


## . Disable Dashboard Access for Non-Admin Users
### Description
Prevents non-admin users from accessing the WordPress dashboard. Redirects them to the homepage.

### Code
```php
function disable_dashboard_access() {
    if (!is_admin() && !current_user_can('administrator') && !(defined('DOING_AJAX') && DOING_AJAX)) {
        wp_redirect(home_url());
        exit;
    }
}
add_action('admin_init', 'disable_dashboard_access');
```

### Notes
- Ensures only administrators can access the dashboard.
- AJAX requests are excluded from redirection.

---

## . Custom Database Tables Creation
### LMS Practice Module Table
Creates a table to store practice-related data.

### Code
```php
function lms_practice_module_create_table() {
    global $wpdb;
    $table_name = $wpdb->prefix . 'lms_practices';
    $charset_collate = $wpdb->get_charset_collate();

    $sql = "CREATE TABLE $table_name (
        id mediumint(9) NOT NULL AUTO_INCREMENT,
        user_id bigint(20) NOT NULL,
        practice_date datetime NOT NULL,
        practice_minutes int NOT NULL,
        PRIMARY KEY (id)
    ) $charset_collate;";

    require_once(ABSPATH . 'wp-admin/includes/upgrade.php');
    dbDelta($sql);
}
```

### PMS Cancel Subscription Table
Creates a table to log canceled subscriptions.

### Code
```php
function pms_cancel_subscription_create_table() {
    global $wpdb;
    $table_name = $wpdb->prefix . 'pms_cancel_subscription_log';
    $charset_collate = $wpdb->get_charset_collate();

    $sql = "CREATE TABLE $table_name (
        id mediumint(9) NOT NULL AUTO_INCREMENT,
        user_id bigint(20) NOT NULL,
        cancel_datetime datetime NOT NULL DEFAULT CURRENT_TIMESTAMP,
        cancel_reason TEXT NOT NULL DEFAULT '',
        cancel_comment TEXT NOT NULL DEFAULT '',
        PRIMARY KEY (id)
    ) $charset_collate;";

    require_once(ABSPATH . 'wp-admin/includes/upgrade.php');
    dbDelta($sql);
}
```

---

## . Add Custom Roles
### Description
Adds a custom user role "Student" with specific capabilities.

### Code
```php
function add_custom_roles(){
    $capabilities = [
        'read' => true,
        'edit_posts' => true,
        'delete_posts' => false,
        'publish_posts' => false,
        'upload_files' => true,
    ];
    add_role('student', 'Student', $capabilities);
}
```

### Notes
- Useful for setting up user-specific permissions.

---

## . Custom Theme Initialization
### Description
Combines database table creation and role addition during WordPress initialization.

### Code
```php
function custom_theme_initialization() {
    add_custom_roles();
    lms_practice_module_create_table();
    pms_cancel_subscription_create_table();
}
add_action('init', 'custom_theme_initialization');
```

---

## . Custom Login Handling
### Description
Handles login form submissions and redirects users after a successful login.

### Code
```php
function custom_login_handler() {
    if (isset($_POST['submit_login'])) {
        $username = sanitize_user($_POST['username']);
        $password = $_POST['password'];

        $creds = [
            'user_login' => $username,
            'user_password' => $password,
            'remember' => true
        ];

        $user = wp_signon($creds, false);
        if (is_wp_error($user)) {
            echo '<p class="error">Invalid username or password.</p>';
        } else {
            $success_login_template = locate_template('template-success-login.php');
            if ($success_login_template) {
                load_template($success_login_template);
            }
            exit;
        }
    }
}
add_action('init', 'custom_login_handler');
```

---

## . Auto-Redirect After Logout
### Description
Redirects users to the homepage after logout.

### Code
```php
function auto_redirect_after_logout(){
    wp_safe_redirect(home_url());
    exit;
}
add_action('wp_logout','auto_redirect_after_logout');
```

---

## . Add Custom Shortcode Button
### Description
Adds a custom button to the WordPress editor for inserting shortcodes.

### Code
```php
function add_custom_shortcode_button() {
    if (!current_user_can('edit_posts') && !current_user_can('edit_pages')) {
        return;
    }

    if (get_user_option('rich_editing') === 'true') {
        add_filter('mce_external_plugins', 'register_custom_button_script');
        add_filter('mce_buttons', 'register_custom_button');
    }
}
add_action('admin_head', 'add_custom_shortcode_button');

function register_custom_button_script($plugin_array) {
    $plugin_array['custom_shortcode_button'] = get_stylesheet_directory_uri() . '/assets/js/custom-shortcode-button.js';
    return $plugin_array;
}

function register_custom_button($buttons) {
    array_push($buttons, 'custom_shortcode_button');
    return $buttons;
}
```

---

## . Cancel User Subscriptions
### Description
Cancels active user subscriptions and logs the action.

### Code
```php
function cancel_user_subscriptions($user_id) {
    $member_subscriptions = pms_get_member_subscriptions(['user_id' => (int)$user_id]);

    if (empty($member_subscriptions)) return;

    foreach ($member_subscriptions as $member_subscription) {
        if ($member_subscription->status == 'active') {
            $member_subscription->update(['status' => 'canceled']);
            do_action('pms_api_cancel_paypal_subscription', $member_subscription->payment_profile_id, $member_subscription->subscription_plan_id);
            apply_filters('pms_confirm_cancel_subscription', true, $user_id, $member_subscription->subscription_plan_id);
            pms_add_member_subscription_log($member_subscription->id, 'subscription_canceled_user_deletion', ['who' => get_current_user_id()]);
        }
    }
    return true;
}
```

---

## . LearnPress Template Override
### Description
Enables overriding LearnPress plugin templates to accommodate version changes.

### Code
```php
add_filter('learn-press/override-templates', function() { return true; });
```

### Notes
- Provides flexibility in customizing LearnPress templates.


---

## Conclusion
This documentation outlines the functionalities and customizations implemented in the BuddyBoss Child Theme. For further assistance or modifications, refer to the WordPress Codex or consult a developer.

