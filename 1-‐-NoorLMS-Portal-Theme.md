# Wiki Documentation for NoorLMS Portal Theme

## Overview
**NoorLMS Portal** is a custom child theme based on the **BuddyBoss Theme**, designed to extend and customize the functionality and appearance of BuddyBoss specifically for the NoorLMS platform. This theme inherits all the core features of BuddyBoss while introducing unique styles and functionalities tailored to NoorLMS requirements.

## Installation

### Prerequisites
- A WordPress installation with the **BuddyBoss Theme** installed and activated.
- NoorLMS Portal theme files.

### Steps
1. Download the NoorLMS Portal theme package.
2. Navigate to your WordPress Admin Dashboard.
3. Go to **Appearance > Themes**.
4. Click on **Add New** and then **Upload Theme**.
5. Select the NoorLMS Portal ZIP file and click **Install Now**.
6. Once installed, click **Activate**.

The NoorLMS Portal theme is now active and inherits styles and functionality from the BuddyBoss theme.

---

## Customization

### File Structure
The NoorLMS Portal theme follows the standard WordPress child theme structure:
```
noorlms-portal/
|-- style.css
|-- functions.php
|-- assets/
|   |-- css/
|   |-- js/
|   |-- images/
|-- templates/
|-- inc/
```

### Key Files
- **style.css**: Defines the theme's metadata and custom styles.
- **functions.php**: Used to enqueue styles, scripts, and register custom functionality.
- **assets/**: Contains static resources like CSS, JavaScript, and images.
- **templates/**: Custom template files that override BuddyBoss templates.
- **inc/**: Includes PHP files for modular custom functionality.

### Overriding BuddyBoss Templates
1. Copy the template file you want to override from the BuddyBoss theme (located in `/buddyboss-theme/templates/`) to the NoorLMS Portal theme's `/templates/` directory.
2. Modify the copied template file as needed.

### Adding Custom Styles and Scripts
1. Add custom styles to `style.css` or create a new CSS file in `/assets/css/`.
2. Add custom scripts to `/assets/js/`.
3. Enqueue your styles and scripts in `functions.php`:
   ```php
   function noorlms_enqueue_scripts() {
       wp_enqueue_style('noorlms-custom-styles', get_stylesheet_directory_uri() . '/assets/css/custom.css', array(), '1.0');
       wp_enqueue_script('noorlms-custom-scripts', get_stylesheet_directory_uri() . '/assets/js/custom.js', array('jquery'), '1.0', true);
   }
   add_action('wp_enqueue_scripts', 'noorlms_enqueue_scripts');
   ```

---

## Features

### Custom Styling
The NoorLMS Portal theme provides unique styling to match the NoorLMS brand identity, including:
- Custom color palette.
- Redesigned header and footer.
- Tailored typography.

### Enhanced Functionality
- **Custom Widgets**: New widgets for dashboard and user engagement.
- **Learning Tools Integration**: Features tailored for LMS platforms.

---

## Troubleshooting

### Common Issues
1. **Styles not loading**:
   - Ensure the BuddyBoss theme is installed and activated.
   - Check if the `functions.php` file correctly enqueues the styles.

2. **Broken Templates**:
   - Verify that overridden templates are placed in the `/templates/` directory.
   - Check for syntax errors in the modified templates.

### Debugging
Enable debugging in WordPress by adding the following to `wp-config.php`:
```php
define('WP_DEBUG', true);
define('WP_DEBUG_LOG', true);
```
Check the debug log in `wp-content/debug.log` for errors.

---

## Updates
To update the NoorLMS Portal theme:
1. Backup your existing theme files.
2. Download the latest version of the NoorLMS Portal theme.
3. Replace the old theme files with the new ones.
4. Test the updated theme on a staging site before deploying to production.

---

## Support
For further assistance, contact the NoorLMS development team or refer to the [BuddyBoss documentation](https://www.buddyboss.com/resources/).

