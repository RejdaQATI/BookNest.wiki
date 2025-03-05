# 🌱 **Git Workflow for BookNest Project** 🌱

This document outlines the Git workflow for managing the development of the BookNest project, ensuring a clean and efficient process for version control and collaboration.

---

## 🚀 **1. Branch Management**

### 🌳 **1.1 Main Branch (`main`):**
- **Purpose:**  
   - Holds the **production-ready** code.  
   - Only updated with stable and fully tested features.

---

### 🌿 **1.2 Development Branch (`develop`):**
- **Purpose:**  
   - Central branch for integrating new features.  
   - Code from `feature` branches is merged here **after code review and testing**.

---

### 🌱 **1.3 Feature Branch (`feature/{feature-name}`):**
- **Naming Convention:**  
   - `feature/add-book` for adding a new book feature.  
   - `feature/search-books` for a search functionality.

- **Purpose:**  
   - Used for developing **new features** or **enhancements**.  
   - Created from `develop` and merged back into it after completion and testing.

---

### 🛠️ **1.4 Fix Branch (`fix/{fix-name}`):**
- **Naming Convention:**  
   - `fix/typo-in-readme` for a minor fix.  
   - `fix/login-bug` for resolving a bug in login.

- **Purpose:**  
   - For **bug fixes** and **patches**.  
   - Created from `develop` or `main` depending on the severity of the issue.

---

## 🔄 **2. Branch Creation Process**

### ➕ **Create a Feature Branch:**
```bash
git checkout develop
git pull origin develop
git checkout -b feature/add-book
```

### ➕ **Create a Fix Branch:**
```bash
git checkout develop
git pull origin develop
git checkout -b fix/login-bug
```

---

## 📦 **3. Commit Guidelines**

- **Commit Message Format:**  
   - Use **imperative tone**: `Add`, `Fix`, `Update`.  
   - Keep it **brief and descriptive**.

**Examples:**
```
git commit -m "Add book creation endpoint"
git commit -m "Fix login issue with invalid token"
```

---

## 🛡️ **4. Pull Request (PR) Process**

### 🖇️ **4.1 PR to `develop`:**
- Create a PR from `feature` or `fix` branch to `develop`.
- **Title:** Short and descriptive (e.g., "Add book search functionality").
- **Description:** What and why of the change.

### 🛠️ **4.2 Code Review:**
- **Mandatory** code review by at least one team member.
- Address comments and suggestions before approval.

---

## 🧪 **5. Testing Before Merge**

- **Run Unit Tests:**  
   ```bash
   php artisan test
   ```

- **Run Static Analysis:**  
   ```bash
   phpstan analyse
   ```

- **Linter Check:**  
   ```bash
   ./vendor/bin/phpcs
   ```

- **Additional Tests from CI Pipeline :** 
> **1. Checkout Repository**
```bash
uses: actions/checkout@v3
```

> **2. Setup PHP Environment**
```bash
uses: shivammathur/setup-php@v2
   with:
      php-version: '8.2'
      tools: composer, phpstan, php-cs-fixer
```

> **3. Install Dependencies**
```bash
composer intall --prefer-dist --no-progress --no-interaction
```

> **4. Run Linting**
```bash
composer lint
```

> **5. Run Linting Fix (Optional)**
```bash
composer lint:fix
```

> **6. Run Static Analysis**
```bash
composer analyse
```

> **7. Generate Swagger Documentation**
```bash
composer swagger:generate
```

> **8. Run Database Migrations**
```bash
php artisan migrate --force
```

> **9. Run Tests**
```bash
composer test
```

> **10. Build Application**
```bash
   php artisan config:cache
   php artisan route:cache
   php artisan view:cache
```

> **Upload Laravel Build Artifacts**
```bash
   uses: actions/upload-artifact@v4
   with: 
     name: application-build
     path: |
       bootstrap/cache
       storage/framework
       storage/logs
       public
```

---

## 🔄 **6. Merging Process**

### 🌿 **6.1 Merge to `develop`:**
- After successful code review and testing:
   ```bash
   git checkout develop
   git merge --no-ff feature/add-book
   git push origin develop
   ```

### 🌳 **6.2 Merge to `main`:**
- After validating `develop`:
   ```bash
   git checkout main
   git merge --no-ff develop
   git push origin main
   ```

---

## 🔖 **7. Release Management**

- **Tagging Releases:**  
   - Use **semantic versioning**: `v1.0.0`, `v1.1.0`.  
   - **Creating a Release Tag:**
   ```bash
   git tag -a v1.0.0 -m "Initial release"
   git push origin v1.0.0
   ```
   - **Updating a Release:**
   ```bash
   git tag -a v1.1.0 -m "New features and bug fixes"
   git push origin v1.1.0
   ```
   - **Viewing Available Tags:**
   ```bash
   git tag
   ```
   - **Deleting a Tag (if needed):**
   ```bash 
   git tag -d v1.0.0
   git push origin --delete v1.0.0
   ```
   - **Creating a GitHub Release:**
   > - *1.* Go to the repository on GitHub 
   > - *2.* Navigate to the **Releases** section
   > - *3.* Click **Draft a new release**
   > - *4.* Select the appropriate tag (or create a new one)
   > - *5.* Add a **title** and **release notes**
   > - *6.* Click **Publish Release**


---

## 🛠️ **8. Summary of Commands**

| **Task**                     | **Command**                                   |
|------------------------------|-----------------------------------------------|
| Create a branch              | `git checkout -b feature/add-book`            |
| Switch branch                | `git checkout develop`                        |
| Commit changes               | `git commit -m "Add new feature"`             |
| Push branch                  | `git push origin feature/add-book`            |
| Merge into develop           | `git checkout develop` → `git merge feature/add-book` |
| Delete branch (after merge)  | `git branch -d feature/add-book`              |

