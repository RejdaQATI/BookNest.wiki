# 🛠️ **Project Installation Guide** 🛠️

This guide provides step-by-step instructions to install and set up the BookNest backend on your local machine.

---

## 📝 **1. Prerequisites**

Make sure you have the following tools installed:

- **PHP:** `>= 7.4` or higher  
   ```bash
   php -v
   ```
- **Composer:** PHP package manager  
   ```bash
   composer -V
   ```
- **Node.js and npm:** For managing frontend assets (if needed in future)  
   ```bash
   node -v && npm -v
   ```
- **MySQL:** For database management  
   ```bash
   mysql -V
   ```
- **Git:** To clone repositories  
   ```bash
   git --version
   ```

---

## 📦 **2. Backend Installation**

### ➡️ **2.1 Clone the Repository**

Use Git to clone the BookNest repository:

```bash
git clone https://github.com/RejdaQATI/BookNest.git
cd BookNest
```

---

### ➡️ **2.2 Install PHP Dependencies**

Install the required PHP packages using Composer:

```bash
composer install
```

---

### ➡️ **2.3 Configure Environment Variables**

1. Copy the `.env.example` file to `.env`:

   ```bash
   cp .env.example .env
   ```

2. Open the `.env` file and configure the database settings:

   ```env
   DB_CONNECTION=mysql
   DB_HOST=127.0.0.1
   DB_PORT=3306
   DB_DATABASE=booknest
   DB_USERNAME=root
   DB_PASSWORD=secret
   ```

3. Generate a new application key:

   ```bash
   php artisan key:generate
   ```

---

### ➡️ **2.4 Run Migrations**

Create the necessary database tables:

```bash
php artisan migrate
```

---

### ➡️ **2.5 Seed the Database (Optional)**

Add initial data to the database using seeders:

```bash
php artisan db:seed
```

---

### ➡️ **2.6 Start the Laravel Development Server**

Run the local server to serve the backend:

```bash
php artisan serve
```

The backend should now be available at:  
**[http://localhost:8000](http://localhost:8000)**

---

### 📊 **3. Testing the Installation**

To verify that everything is set up correctly, you can run the following commands:

- **Run Unit Tests:**  
   ```bash
   php artisan test
   ```
- **Run Database Migrations Test:**
   ```bash
   php artisan migrate:fresh --seed
   ```
- **Run Static Analysis:**  
   ```bash
   phpstan analyse
   ```

- **Check Code Style (Linter):**  
   ```bash
   ./vendor/bin/phpcs
   ```

If all tests pass, your installation is successful! ✅

---

### 🔄 **4. Common Issues and Solutions**

- **Missing PHP extensions:**  
   - Error: `Your requirements could not be resolved to an installable set of packages.`  
   - **Solution:** Install required PHP extensions like `pdo_mysql` and `mbstring`:
     ```bash
     sudo apt-get install php-mbstring php-xml php-pdo-mysql
     ```

- **Database connection error:**  
   - Error: `SQLSTATE[HY000] [1045] Access denied for user`  
   - **Solution:** Check your `.env` database credentials.

---

### 🛠️ **5. Useful Commands**

| **Task**                           | **Command**                                 |
|------------------------------------|---------------------------------------------|
| Install dependencies               | `composer install`                          |
| Create database tables             | `php artisan migrate`                       |
| Seed database                      | `php artisan db:seed`                       |
| Run tests                          | `php artisan test`                          |
| Clear cache                        | `php artisan cache:clear`                   |
| Generate application key           | `php artisan key:generate`                  |
| Start development server           | `php artisan serve`                         |

---

### 🛡️ **6. Security Recommendations**

- **Do not expose the `.env` file.**  
- **Change default passwords in `.env`.**  
- **Run `composer install --no-dev` in production.**