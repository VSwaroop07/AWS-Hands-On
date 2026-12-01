# LAMP Stack on AWS EC2: Dynamic Web App with PHP and MySQL

A hands-on project that deploys a complete **LAMP stack** (Linux, Apache, MySQL/MariaDB, PHP) on AWS EC2 and builds a small dynamic web app on top of it: an HTML form that saves data to a database and displays it back instantly.

The setup is done on **two operating systems side by side** (Ubuntu and Amazon Linux 2023) to show that the steps are identical and only the package and service names differ.

![AWS EC2](https://img.shields.io/badge/AWS-EC2-orange?logo=amazonaws)
![Linux](https://img.shields.io/badge/OS-Ubuntu%20%7C%20Amazon%20Linux%202023-blue?logo=linux)
![Apache](https://img.shields.io/badge/Web%20Server-Apache-red?logo=apache)
![PHP](https://img.shields.io/badge/Language-PHP-777BB4?logo=php)
![MySQL](https://img.shields.io/badge/Database-MySQL%20%2F%20MariaDB-4479A1?logo=mysql)

---

## Table of contents

- [What is the LAMP stack?](#what-is-the-lamp-stack)
- [Architecture](#architecture)
- [What this project demonstrates](#what-this-project-demonstrates)
- [Prerequisites](#prerequisites)
- [Setup guide](#setup-guide)
  - [Step 1: Launch the EC2 instances](#step-1-launch-the-ec2-instances)
  - [Step 2: Install LAMP](#step-2-install-lamp)
  - [Step 3: Verify Apache](#step-3-verify-apache)
  - [Step 4: Test PHP](#step-4-test-php)
  - [Step 5: Set up the database](#step-5-set-up-the-database)
  - [Step 6: Connect PHP to the database](#step-6-connect-php-to-the-database)
  - [Step 7: Web page with a GUI form](#step-7-web-page-with-a-gui-form)
- [Project structure](#project-structure)
- [Security notes](#security-notes)
- [Troubleshooting](#troubleshooting)
- [Possible improvements](#possible-improvements)

---

## What is the LAMP stack?

LAMP is an open-source software bundle used to build, host, and run dynamic websites and web applications.

| Layer | Component | Role |
|-------|-----------|------|
| **L** | Linux | The operating system that forms the base of the server environment |
| **A** | Apache | The HTTP web server that receives browser requests and serves web files |
| **M** | MySQL / MariaDB | The relational database that stores and retrieves application data |
| **P** | PHP | The server-side language that runs the logic, queries the database, and generates dynamic HTML |

### How it works

1. A user's browser sends an HTTP request to the server.
2. Apache receives the request on Linux and passes any `.php` scripts to PHP.
3. PHP executes the code, reads or writes data in MySQL, and builds the response (HTML).
4. Apache sends the finished page back to the browser.

## Architecture

```
Browser → Apache (web server) → PHP (logic) → MySQL/MariaDB (database)
          └──────────── all on one EC2 instance, on Linux ────────────┘
```

## What this project demonstrates

- Launching and securing EC2 instances (Ubuntu and Amazon Linux 2023)
- Installing and starting the full LAMP stack from the command line
- How Apache hands `.php` files to PHP
- Core SQL: create a database, create a table, insert rows, select rows
- Creating a dedicated, limited database user for the application
- Connecting PHP to MySQL using `mysqli`
- Saving form data safely with **prepared statements** and escaping output with `htmlspecialchars()`

## Prerequisites

- An AWS account
- Basic comfort with a terminal and SSH
- An SSH key pair for your EC2 instances

---

## Setup guide

### Step 1: Launch the EC2 instances

Launch **two instances**, one Ubuntu and one Amazon Linux 2023, and repeat the steps on both.

**Security group inbound rules**

| Port | Protocol | Purpose |
|------|----------|---------|
| 22 | TCP | SSH |
| 80 | TCP | HTTP |

**Login users differ by OS**

| OS | SSH user |
|----|----------|
| Ubuntu | `ubuntu` |
| Amazon Linux 2023 | `ec2-user` |

Connect over SSH and confirm you can use `sudo`:

```bash
ssh -i your-key.pem ubuntu@<public-ip>      # Ubuntu
ssh -i your-key.pem ec2-user@<public-ip>    # Amazon Linux
sudo su
```

### Step 2: Install LAMP

The steps are identical on both systems. Only the names change.

| Task | Ubuntu | Amazon Linux 2023 |
|------|--------|-------------------|
| Update | `sudo apt update` | `sudo dnf update -y` |
| Apache | `sudo apt install -y apache2` | `sudo dnf install -y httpd` |
| PHP | `sudo apt install -y php libapache2-mod-php php-mysql` | `sudo dnf install -y php php-mysqlnd` |
| Database | `sudo apt install -y mysql-server` | `sudo dnf install -y mariadb105-server` |
| Start services | `sudo systemctl enable --now apache2 mysql` | `sudo systemctl enable --now httpd mariadb` |

### Step 3: Verify Apache

Open `http://<public-ip>` in your browser. You should see the default Apache page. If it does not load, check that port 80 is open in the security group and that the service is running:

```bash
sudo systemctl status apache2   # Ubuntu
sudo systemctl status httpd     # Amazon Linux
```

### Step 4: Test PHP

```bash
echo "<?php phpinfo(); ?>" | sudo tee /var/www/html/info.php
```

Open `http://<public-ip>/info.php`. Apache saw a `.php` file, handed it to PHP, and PHP returned HTML.

**Then delete the file**, because it exposes server details:

```bash
sudo rm /var/www/html/info.php
```

### Step 5: Set up the database

Enter the database shell:

```bash
sudo mysql
```

Create a database, a table, and some rows:

```sql
CREATE DATABASE demo;
USE demo;
CREATE TABLE students (id INT PRIMARY KEY AUTO_INCREMENT, name VARCHAR(50));
INSERT INTO students (name) VALUES ('Rahul'), ('Priya');
SELECT * FROM students;
```

> **Analogy:** database = a spreadsheet file, table = a sheet, row = a record.

Create a dedicated user for PHP to connect with:

```sql
CREATE USER 'appuser'@'localhost' IDENTIFIED BY 'Pass@123';
GRANT ALL ON demo.* TO 'appuser'@'localhost';
FLUSH PRIVILEGES;
EXIT;
```

### Step 6: Connect PHP to the database

Create `/var/www/html/index.php`:

```bash
sudo nano /var/www/html/index.php
```

```php
<?php
$conn = new mysqli("localhost", "appuser", "Pass@123", "demo");
if ($conn->connect_error) { die("Connection failed"); }
$result = $conn->query("SELECT name FROM students");
while ($row = $result->fetch_assoc()) {
    echo $row['name'] . "<br>";
}
?>
```

The page does just three things: **connect, query, print**.

Open `http://<public-ip>/` and you should see `Rahul` and `Priya`. Insert a new row in MySQL, refresh the page, and it appears. That is the whole stack working end to end.

### Step 7: Web page with a GUI form

Create `/var/www/html/form.php`:

```bash
sudo nano /var/www/html/form.php
```

```php
<?php
$conn = new mysqli("localhost", "appuser", "Pass@123", "demo");
if ($conn->connect_error) { die("Connection failed"); }

$message = "";

if ($_SERVER["REQUEST_METHOD"] == "POST") {
    $name = trim($_POST["name"]);

    if ($name != "") {
        $stmt = $conn->prepare("INSERT INTO students (name) VALUES (?)");
        $stmt->bind_param("s", $name);
        $stmt->execute();
        $message = "Saved: " . htmlspecialchars($name);
    } else {
        $message = "Please enter a name.";
    }
}
?>
<!DOCTYPE html>
<html>
<head><title>Student Form</title></head>
<body>
    <h2>Add a Student</h2>

    <form method="POST" action="form.php">
        <input type="text" name="name" placeholder="Enter name">
        <button type="submit">Submit</button>
    </form>

    <p><?php echo $message; ?></p>

    <h3>All Students</h3>
    <?php
    $result = $conn->query("SELECT id, name FROM students");
    while ($row = $result->fetch_assoc()) {
        echo $row["id"] . " - " . htmlspecialchars($row["name"]) . "<br>";
    }
    ?>
</body>
</html>
```

Open `http://<public-ip>/form.php`, type a name, and submit. It appears in the list right away.

**Verify in the database:**

```bash
sudo mysql -e "SELECT * FROM demo.students;"
```

This confirms the front end and the database are connected.

<!-- Add screenshots here, e.g.:
![Form page](screenshots/form.png)
-->

---

## Project structure

```
/var/www/html/
├── index.php     # Connects to MySQL and prints all student names
└── form.php      # HTML form + insert + list (front end to database)
```

Database: `demo` → table `students` (`id`, `name`)

## Security notes

This project is a learning demo. Before using anything like it in production:

- **Change the database password.** `Pass@123` is for demonstration only. Never commit real credentials to GitHub; use environment variables or a config file outside the web root.
- **Delete `info.php`** after testing, since `phpinfo()` reveals server details.
- **Restrict SSH (port 22)** in the security group to your own IP instead of `0.0.0.0/0`.
- **Use HTTPS.** Port 80 sends data in plain text; add a certificate (for example with Let's Encrypt) and open port 443.
- **Use least privilege.** Grant the app user only the permissions it needs rather than `ALL`.
- The form uses **prepared statements** to prevent SQL injection and `htmlspecialchars()` to prevent XSS. Keep doing this for any new input.

## Troubleshooting

| Problem | Likely fix |
|---------|-----------|
| Page does not load in the browser | Open port 80 in the security group; check the web server is running |
| PHP file downloads or shows raw code | PHP is not installed or Apache was not restarted: `sudo systemctl restart apache2` / `httpd` |
| `Connection failed` | Check the DB service is running and the username, password, and database name match Step 5 |
| `Access denied for user 'appuser'` | Re-run the `CREATE USER` and `GRANT` commands, then `FLUSH PRIVILEGES;` |

## Possible improvements

- Add delete and edit functionality (full CRUD)
- Move database credentials into a separate config file or environment variables
- Add HTTPS with a free certificate
- Put the database on Amazon RDS and the app behind a load balancer
- Automate the setup with a shell script, user data, or Terraform

---

## Author

Swaroop Vyawahare
[GitHub](https://github.com/vswaroop07) · [LinkedIn](https://www.linkedin.com/in/swaroop-vyawahare)

## License

This project is open source and available under the [MIT License](LICENSE).
