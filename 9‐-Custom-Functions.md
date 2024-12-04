### WordPress Custom Functions Documentation

file path: [wp-content/themes/noorlms-portal-theme/inc/custom-functions.php](wp-content/themes/noorlms-portal-theme/inc/custom-functions.php)

---

### **1. Get User Enrolled Courses**

**Function Name:** `get_user_enrolled_courses`

**Description:**  
Retrieves the list of courses a specific user is enrolled in, optionally filtering by their course status.

**Parameters:**
- `$user_id` *(int)*: The ID of the user whose courses are being retrieved.

**Returns:**  
- An array of course IDs the user is enrolled in.
- `false` if the user is not logged in or no courses are found.

**Key Features:**
- **Database Query:** Uses the `wpdb` class to query the `learnpress_user_items` table.
- **Filters:** Supports filtering by course status:
  - **In-progress:** Retrieves courses that the user is currently enrolled in and marked as in-progress.
  - **Passed/Failed:** Retrieves courses marked as passed or failed.

**Example Usage:**  
```php
$user_courses = get_user_enrolled_courses(123);
if ($user_courses) {
    foreach ($user_courses as $course_id) {
        // Process each course ID
    }
}
```

---

### **2. Get Courses by Category Slug**

**Function Name:** `get_courses_by_category_slug`

**Description:**  
Fetches all courses belonging to a specific category based on the provided category slug.

**Parameters:**
- `$category_slug` *(string)*: The slug of the course category to filter by.

**Returns:**  
- An array of courses, each containing:
  - `id`: The course ID.
  - `title`: The course title.
  - `link`: The course permalink.
- An empty array if no courses are found.

**Key Features:**
- **WP_Query:** Uses WordPress's `WP_Query` class to fetch courses.
- **Taxonomy Query:** Filters results by the `course_category` taxonomy.

**Example Usage:**  
```php
$courses = get_courses_by_category_slug('web-development');
foreach ($courses as $course) {
    echo '<a href="' . esc_url($course['link']) . '">' . esc_html($course['title']) . '</a>';
}
```

---

### **3. Push BuddyBoss Notification**

**Function Name:** `push_buddyboss_notification`

**Description:**  
Sends a custom notification to a BuddyBoss user.

**Parameters:**
- `$user_id` *(int)*: The ID of the user receiving the notification.
- `$item_id` *(string)*: A unique identifier related to the notification (e.g., post or comment ID).
- `$component_name` *(string)*: The component triggering the notification (e.g., "messages", "groups").
- `$component_action` *(string)*: The specific action within the component (e.g., "new_message").
- `$notification_content` *(string)*: The content or message of the notification.

**Returns:**  
- `true` if the notification is successfully added.
- `false` if the user does not exist.

**Key Features:**
- **BuddyPress Notifications API:** Utilizes the `bp_notifications_add_notification()` function to create a notification.
- **Validation:** Checks if the user ID is valid before sending the notification.
- **Customization:** Allows specifying custom component names, actions, and notification content.

**Example Usage:**  
```php
push_buddyboss_notification(
    45,                     // User ID
    123,                    // Item ID (e.g., post or comment)
    'messages',             // Component name
    'new_message',          // Component action
    'You have a new message!' // Notification content
);
```

---

### **General Notes:**
- **Security Best Practices:**  
  Ensure all user inputs are properly sanitized and validated.
  
- **Extensibility:**  
  These functions can be modified or extended to include additional data or handle more complex scenarios, such as role-based access control or error logging.