### WordPress AJAX Handlers Documentation


file path: [wp-content/themes/noorlms-portal-theme/inc/ajax-calls.php](wp-content/themes/noorlms-portal-theme/inc/ajax-calls.php)

---

#### **1. Dynamic Template Part Loading via AJAX**

**Function Name:** `load_template_part_via_ajax`

**Description:**  
Loads a WordPress template part dynamically through an AJAX request, passing arguments to customize the output.

**Usage:**  
This function handles AJAX requests for loading specific template parts and returning the output.

**AJAX Hook Registration:**
- `wp_ajax_load_template_part`
- `wp_ajax_nopriv_load_template_part`

**Key Steps:**
1. Checks for a `template_name` in the request.
2. Locates the template part and captures its output.
3. Returns the generated HTML using `wp_send_json_success()`.


---

#### **2. User Registration via AJAX**

**Function Name:** `handle_registration`

**Description:**  
Processes user registration through an AJAX request, including input validation, user creation, and automatic login.

**AJAX Hook Registration:**
- `wp_ajax_handle_registration`
- `wp_ajax_nopriv_handle_registration`

**Key Steps:**
1. Validates the security nonce (`ajax-register-nonce`).
2. Sanitizes user inputs:
   - First Name
   - Last Name
   - Gender
   - Username
   - Email
   - Passwords
3. Checks for existing users with the same email or username.
4. Registers a new user and assigns a "student" role.
5. Attempts to log the user in after registration.
6. Sends a JSON response indicating success or failure.

---

#### **3. User Login via AJAX**

**Function Name:** `handle_login`

**Description:**  
Handles user login through AJAX, including input validation and session management.

**AJAX Hook Registration:**
- `wp_ajax_handle_login`
- `wp_ajax_nopriv_handle_login`

**Key Steps:**
1. Validates the security nonce (`ajax-login-nonce`).
2. Sanitizes the username and password.
3. Attempts to log the user in using `wp_signon()`.
4. Returns a JSON response indicating success or failure.

---

#### **4. User Logout via AJAX**

**Function Name:** `ajax_logout`

**Description:**  
Logs the user out through an AJAX request.

**AJAX Hook Registration:**
- `wp_ajax_ajaxlogout`

**Key Steps:**
1. Validates the security nonce (`ajax-logout-nonce`).
2. Logs the user out using `wp_logout()`.
3. Returns a JSON success response.

---

#### **5. Practice Data Saving Module**

**Function Name:** `lms_practice_module_save_practice`

**Description:**  
Saves practice session data (date and duration) to the database.

**AJAX Hook Registration:**
- `wp_ajax_save_practice`
- `wp_ajax_nopriv_save_practice`

**Key Steps:**
1. Retrieves the current user ID.
2. Sanitizes input data (`practice_date` and `practice_minutes`).
3. Inserts the data into the custom database table (`lms_practices`).
4. Returns a JSON success message.

---

#### **6. Logging Cancelation Reasons**

**Function Name:** `add_log`

**Description:**  
Adds a log entry when a user cancels a subscription, storing the reason and comments.

**AJAX Hook Registration:**
- `wp_ajax_add_log`
- `wp_ajax_nopriv_add_log`

**Key Steps:**
1. Calls a custom `addLog` function to save the log data.
2. Returns a JSON success message.

---

#### **7. Quiz Score Retrieval (Stub Function)**

**Function Name:** `get_quiz_score`

**Description:**  
Intended to retrieve and display the current quiz score (functionality not fully implemented).

**AJAX Hook Registration:**
- `wp_ajax_get_quiz_score`
- `wp_ajax_nopriv_get_quiz_score`

**Key Steps:**
1. Outputs the current post ID using `var_dump()`.
2. Lacks proper implementation for returning quiz scores.

---

### **General Notes:**
- **Security Measures:**  
  All functions use security nonces to prevent CSRF attacks.
  
- **Error Handling:**  
  Each function includes checks for input validation and returns JSON responses indicating success or error states.

- **Extensibility:**  
  These functions can be extended by adding more validation, error handling, or integrating additional logic based on project requirements.