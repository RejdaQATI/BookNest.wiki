# 🗂️ **Database Schema** 🗂️

This document provides a detailed overview of the database schema for the Book Module of the BookNest project. It includes table definitions, relationships, and SQL examples for each table.

---

## 🛠️ **1. Database Overview**

- **Database Type:** MySQL  
- **Tables:**  
   - `books` (Stores book information)  
   - `categories` (Stores book categories)  
   - `authors` (Stores author details)  
   - `book_author` (Pivot table for many-to-many relationship)  

---

## 📚 **2. Tables Structure**

### 🏷️ **2.1 `books` Table**

**Description:** Contains information about each book available in the library.

| **Column**            | **Type**               | **Constraints**                       |
|-----------------------|------------------------|---------------------------------------|
| `id`                  | BIGINT (Primary Key)   | AUTO_INCREMENT                       |
| `title`               | VARCHAR(255)           | NOT NULL                             |
| `isbn`                | VARCHAR(13)            | UNIQUE, NOT NULL                     |
| `category_id`         | BIGINT (Foreign Key)   | NULL, References `categories(id)`    |
| `description`         | TEXT                   | NULL                                 |
| `available`           | BOOLEAN                | DEFAULT TRUE                         |
| `publication_date`    | DATE                   | NULL                                 |
| `created_at`          | TIMESTAMP              | DEFAULT CURRENT_TIMESTAMP            |
| `updated_at`          | TIMESTAMP              | DEFAULT CURRENT_TIMESTAMP ON UPDATE  |

---

**SQL Example for `books` Table:**
```sql
CREATE TABLE books (
    id BIGINT PRIMARY KEY AUTO_INCREMENT,
    title VARCHAR(255) NOT NULL,
    isbn VARCHAR(13) UNIQUE NOT NULL,
    category_id BIGINT NULL,
    description TEXT NULL,
    available BOOLEAN DEFAULT TRUE,
    publication_date DATE NULL,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP,
    FOREIGN KEY (category_id) REFERENCES categories(id) ON DELETE SET NULL
);
```

---

### 🏷️ **2.2 `categories` Table**

**Description:** Stores different categories for books.

| **Column**        | **Type**                | **Constraints**                      |
|-------------------|-------------------------|--------------------------------------|
| `id`              | BIGINT (Primary Key)    | AUTO_INCREMENT                      |
| `name`            | VARCHAR(100)            | NOT NULL                            |
| `created_at`      | TIMESTAMP               | DEFAULT CURRENT_TIMESTAMP           |
| `updated_at`      | TIMESTAMP               | DEFAULT CURRENT_TIMESTAMP ON UPDATE |

---

**SQL Example for `categories` Table:**
```sql
CREATE TABLE categories (
    id BIGINT PRIMARY KEY AUTO_INCREMENT,
    name VARCHAR(100) NOT NULL,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP
);
```

---

### 🏷️ **2.3 `authors` Table**

**Description:** Contains information about book authors.

| **Column**        | **Type**                | **Constraints**                      |
|-------------------|-------------------------|--------------------------------------|
| `id`              | BIGINT (Primary Key)    | AUTO_INCREMENT                      |
| `name`            | VARCHAR(255)            | NOT NULL                            |
| `bio`             | TEXT                    | NULL                                |
| `created_at`      | TIMESTAMP               | DEFAULT CURRENT_TIMESTAMP           |
| `updated_at`      | TIMESTAMP               | DEFAULT CURRENT_TIMESTAMP ON UPDATE |

---

**SQL Example for `authors` Table:**
```sql
CREATE TABLE authors (
    id BIGINT PRIMARY KEY AUTO_INCREMENT,
    name VARCHAR(255) NOT NULL,
    bio TEXT NULL,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP
);
```

---

### 🏷️ **2.4 `book_author` (Pivot Table)**

**Description:** Manages the many-to-many relationship between books and authors.

| **Column**        | **Type**                | **Constraints**                      |
|-------------------|-------------------------|--------------------------------------|
| `book_id`         | BIGINT                  | FOREIGN KEY references `books(id)`  |
| `author_id`       | BIGINT                  | FOREIGN KEY references `authors(id)`|
| `PRIMARY KEY`     | (`book_id`, `author_id`)|                                      |

---

**SQL Example for `book_author` Table:**
```sql
CREATE TABLE book_author (
    book_id BIGINT,
    author_id BIGINT,
    PRIMARY KEY (book_id, author_id),
    FOREIGN KEY (book_id) REFERENCES books(id) ON DELETE CASCADE,
    FOREIGN KEY (author_id) REFERENCES authors(id) ON DELETE CASCADE
);
```

---

## 🔗 **3. Relationships**

- **One-to-Many:** `categories` ➡ `books`  
- **Many-to-Many:** `books` ⬌ `authors` (via `book_author`)

---

## 📊 **4. ERD (Entity-Relationship Diagram)**

> Use a tool like **dbdiagram.io** or **MySQL Workbench** to generate a visual ERD based on the SQL schema above.

**Main Relationships:**
- `books` ↔ `categories` (One-to-Many)
- `books` ↔ `authors` (Many-to-Many via `book_author`)

---

## 🛠️ **5. Indexing Strategy**

- **Indexes on:**
   - `isbn` in `books` for quick lookup.
   - Foreign keys (`category_id`, `author_id`).

**SQL Example for Index:**
```sql
CREATE INDEX idx_isbn ON books(isbn);
```

---

## 📦 **6. Example Queries**

**1. Retrieve all books with category names:**
```sql
SELECT b.title, c.name AS category
FROM books b
LEFT JOIN categories c ON b.category_id = c.id;
```

**2. Find books by a specific author:**
```sql
SELECT b.title
FROM books b
INNER JOIN book_author ba ON b.id = ba.book_id
INNER JOIN authors a ON a.id = ba.author_id
WHERE a.name = 'George Orwell';
```

---

## 🛡️ **7. Constraints and Best Practices**

- **Foreign Key Constraints:** Ensure referential integrity.
- **Not NULL Constraints:** Prevent missing critical information (e.g., `title`, `isbn`).
- **Indexing:** On frequently searched fields like `isbn` and `title`.

---

## 🛠️ **8. Database Backup Strategy**

- **Backup Frequency:** Daily.
- **Method:** `mysqldump` command.

**Backup Command Example:**
```bash
mysqldump -u root -p booknest > booknest_backup.sql
```