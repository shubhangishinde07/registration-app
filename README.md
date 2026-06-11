# 📋 Registration App — AWS EC2 + Nginx + MariaDB + PHP

A full-stack web registration form deployed on an **AWS EC2** instance using **Nginx**, **PHP-FPM**, and **MariaDB**. Users can fill out a signup form (name, email, website, comment, gender) and the data gets stored in a MariaDB database — all running on a Linux server in the cloud.

---

## 🏗️ Architecture Overview

```
User Browser
     │
     ▼
AWS EC2 Instance (t3.micro, us-east-1c)
     │
     ▼
Nginx Web Server (port 80)
     │
     ▼
PHP-FPM (processes PHP scripts)
     │
     ▼
MariaDB (stores form submissions in FCT database)
```

---

## 🛠️ Tech Stack

| Layer        | Technology              |
|--------------|-------------------------|
| Cloud        | AWS EC2 (Amazon Linux 2)|
| Web Server   | Nginx                   |
| Backend      | PHP + PHP-FPM           |
| Database     | MariaDB 10.5            |
| Frontend     | HTML5 (plain)           |

---

## 📁 Project Structure

```
/usr/share/nginx/html/
├── signup.html       # Frontend registration form
└── submit.php        # Backend: handles form submission & DB insert
```

---

## 🚀 Implementation Steps

### Step 1 — Launch an EC2 Instance

1. Log in to the **AWS Management Console** and navigate to **EC2 → Instances**.
2. Click **Launch Instances** and configure:
   - **Name:** `Registration-app`
   - **AMI:** Amazon Linux 2
   - **Instance type:** `t3.micro` (Free Tier eligible)
   - **Availability Zone:** `us-east-1c`
   - **Security Group:** Allow inbound traffic on port **22** (SSH) and port **80** (HTTP)
3. Download your `.pem` key pair and launch the instance.
4. Wait for the **Instance state** to show `Running` and the **Status check** to pass.

> **Image 1** shows the EC2 dashboard with the `Registration-app` instance running.

![img 1](img/img1.png)
---

### Step 2 — Connect to the Instance & Install the Stack

SSH into your EC2 instance and install Nginx, MariaDB, and PHP:

```bash
# Update all packages
sudo yum update

# Install Nginx, MariaDB server, and PHP (with PHP-FPM)
sudo yum install nginx mariadb105-server php -y

# Start all three services immediately
sudo systemctl start nginx mariadb php-fpm

# Enable them to auto-start on reboot
sudo systemctl enable nginx mariadb php-fpm

# Verify all services are running
sudo systemctl status nginx mariadb php-fpm
```

> **Image 2** shows the full command history confirming successful installation.

![alt text](img/img2.png)



**Why these packages?**
- `nginx` — serves static HTML and proxies PHP requests
- `mariadb105-server` — the relational database to store form data
- `php` + `php-fpm` — processes PHP scripts; FPM (FastCGI Process Manager) integrates with Nginx

---

### Step 3 — Create the HTML Signup Form

Navigate to Nginx's web root and create the form:

```bash
cd /usr/share/nginx/html/
ls        # Confirm the directory contents
sudo vim signup.html
```

> **Image 3** shows the directory listing and the vim command being run.

![alt text](img/img3.png)

Paste the following HTML into `signup.html`:

```html
<!DOCTYPE html>
<html>
<head>
  <title>Signup Form</title>
</head>
<body>
  <h2>Signup Form</h2>
  <form action="submit.php" method="post">

    <label for="name">Name:</label><br>
    <input type="text" id="name" name="name" required><br><br>

    <label for="email">Email:</label><br>
    <input type="email" id="email" name="email" required><br><br>

    <label for="website">Website:</label><br>
    <input type="url" id="website" name="website"><br><br>

    <label for="comment">Comment:</label><br>
    <textarea id="comment" name="comment" rows="4" cols="50"></textarea><br><br>

    <label>Gender:</label><br>
    <input type="radio" id="female" name="gender" value="female" required>
    <label for="female">Female</label><br>

    <input type="radio" id="male" name="gender" value="male">
    <label for="male">Male</label><br>

    <input type="radio" id="other" name="gender" value="other">
    <label for="other">Other</label><br><br>

    <input type="submit" value="Submit">
  </form>
</body>
</html>
```

Save and exit vim: press `Esc`, then type `:wq` and hit Enter.

> **Image 4** shows the completed signup.html open in vim's INSERT mode.

![alt text](img/img4.png)



---

### Step 4 — Set Up the MariaDB Database

Log into MariaDB as root:

```bash
sudo mysql
```

Run the following SQL commands to set up authentication, create the database, and create the users table:

```sql
-- Set root password
ALTER USER root@localhost IDENTIFIED BY 'root';

-- Create the database
CREATE DATABASE FCT;

-- Switch to the new database
USE FCT;

-- Create the users table
CREATE TABLE users (
    id      INT PRIMARY KEY AUTO_INCREMENT,
    name    VARCHAR(20),
    email   VARCHAR(100),
    website VARCHAR(255),
    gender  VARCHAR(6),
    comment VARCHAR(100)
);

-- Verify the table was created
SHOW TABLES;

-- Inspect the table structure
DESC users;
```

> **Image 6** shows all of the above commands running successfully in the MariaDB monitor.

![alt text](img/img6.png)

**Schema explanation:**
| Column  | Type         | Notes                      |
|---------|--------------|----------------------------|
| id      | INT          | Auto-incrementing primary key |
| name    | VARCHAR(20)  | User's full name           |
| email   | VARCHAR(100) | User's email address       |
| website | VARCHAR(255) | Optional website URL       |
| gender  | VARCHAR(6)   | female / male / other      |
| comment | VARCHAR(100) | Free-text comment          |

---

### Step 5 — Create the PHP Backend (submit.php)

```bash
sudo vim /usr/share/nginx/html/submit.php
```

Paste the following PHP code:

```php
<?php
$servername = "localhost";
$username   = "root";
$password   = "root";
$dbname     = "FCT";

// Create connection
$conn = mysqli_connect($servername, $username, $password, $dbname);

// Check connection
if (!$conn) {
    die("Connection failed: " . mysqli_connect_error());
}

// Sanitize and collect form inputs
$name    = $_POST['name'];
$email   = $_POST['email'];
$website = $_POST['website'];
$comment = $_POST['comment'];
$gender  = $_POST['gender'];

// Insert query
$sql = "INSERT INTO users (name, email, website, comment, gender)
        VALUES ('$name', '$email', '$website', '$comment', '$gender')";
?>

<!DOCTYPE html>
<html>
<head>
  <title>Form Submission Result</title>
</head>
<body>
<?php
if (mysqli_query($conn, $sql)) {
    echo "<h2>✅ New record created successfully!</h2>";
    echo "<h3>Submitted Information:</h3>";
    echo "<ul>";
    echo "<li><strong>Name:</strong> "    . htmlspecialchars($name)    . "</li>";
    echo "<li><strong>Email:</strong> "   . htmlspecialchars($email)   . "</li>";
    echo "<li><strong>Website:</strong> " . htmlspecialchars($website) . "</li>";
    echo "<li><strong>Comment:</strong> " . htmlspecialchars($comment) . "</li>";
    echo "<li><strong>Gender:</strong> "  . htmlspecialchars($gender)  . "</li>";
    echo "</ul>";
} else {
    echo "<h3>❌ Error: " . $sql . "<br>" . mysqli_error($conn) . "</h3>";
}

mysqli_close($conn);
?>
</body>
</html>
```

> **Image 5** shows this file open in vim with the full PHP logic.

![alt text](img/img5.png)
---

### Step 6 — Fix the mysqli Error (PHP MySQL Extension)

When the form was first submitted, the browser showed:

```
Fatal error: Uncaught Error: Call to undefined function mysqli_connect()
in /usr/share/nginx/html/submit.php on line 18
```

> **Image 8** shows this error in the browser.

![alt text](img/img8.png)

**Root cause:** The `php-mysqlnd` (MySQL Native Driver) extension was not installed.

**Fix:**

```bash
# Install the PHP MySQL extension
sudo yum install php-mysqlnd -y

# Restart PHP-FPM to load the new extension
sudo systemctl restart php-fpm

# Also restart Nginx for good measure
sudo systemctl restart nginx
```

After this, the form submission worked correctly.

---

### Step 7 — Test the Application

1. Open a browser and go to: `http://<your-ec2-public-ip>/signup.html`
2. Fill in the form fields (Name, Email, Website, Comment, Gender).
3. Click **Submit**.

> **Image 7** shows the signup form filled out in the browser.

![alt text](img/img7.png)

> **Image 9** shows the success page: "New record created successfully!" with all submitted details.

![alt text](img/img9.png)
---

### Step 8 — Verify Data in the Database

SSH back into the instance and confirm the record was saved:

```bash
sudo mysql -u root -p
```

```sql
USE FCT;
SELECT * FROM users;
```

> **Image 10** confirms the submitted record (Shubhangi Shinde's data) is present in the `users` table.

![alt text](img/img10.png)
---

## ⚠️ Troubleshooting

| Error | Cause | Fix |
|-------|-------|-----|
| `Call to undefined function mysqli_connect()` | PHP MySQL extension missing | `sudo yum install php-mysqlnd -y && sudo systemctl restart php-fpm` |
| Nginx 502 Bad Gateway | PHP-FPM not running | `sudo systemctl start php-fpm` |
| Can't connect to DB | Wrong credentials or MariaDB stopped | Check password, run `sudo systemctl start mariadb` |
| Form not found (404) | File not in `/usr/share/nginx/html/` | Verify file path with `ls /usr/share/nginx/html/` |

---

## 🔐 Security Notes

> This project is for **learning purposes**. Before deploying to production, consider the following improvements:

- Use **prepared statements** (PDO or `mysqli_prepare`) to prevent SQL injection
- Store DB credentials in environment variables, not hardcoded in PHP
- Enable **HTTPS** using Let's Encrypt / AWS Certificate Manager
- Restrict the EC2 Security Group to known IP ranges
- Use a non-root DB user with limited privileges

---


## 👩‍💻 Author

**Shubhangi Shinde**  
Deployed on AWS EC2 | June 2026
