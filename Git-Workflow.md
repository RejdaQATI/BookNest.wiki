### 🌱 **Git Workflow for BookNest Project** 🌱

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
   ```bash
   git tag -a v1.0.0 -m "Initial release"
   git push origin v1.0.0
   ```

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

