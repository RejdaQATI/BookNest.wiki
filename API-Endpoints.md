# 📚 **BookNest API Endpoints**

Cette documentation fournit une liste complète et mise à jour des endpoints API pour gérer les livres, auteurs et catégories dans le système BookNest. Chaque endpoint est documenté avec sa méthode, URL, paramètres et exemples de réponses.

---

## 🖇️ **Base URL:**
```
http://your-domain/api
```

---

## 📚 **1. Books Endpoints**

---

### 1.1 **List All Books**
- **Endpoint:** `/books`
- **Method:** `GET`
- **Description:** Récupère la liste de tous les livres avec leurs auteurs et catégories.
- **Response Example:**
```json
{
  "success": true,
  "books": [
    {
      "id": 1,
      "title": "The Great Gatsby",
      "authors": [
        {
          "id": 1,
          "name": "F. Scott Fitzgerald"
        }
      ],
      "category": {
        "id": 1,
        "name": "Fiction"
      },
      "year": 1925,
      "description": "A novel set in the Jazz Age.",
      "available": true
    }
  ]
}
```

---

### 1.2 **Get a Single Book**
- **Endpoint:** `/books/{id}`
- **Method:** `GET`
- **Description:** Récupère les détails d'un livre par son ID.
- **Path Parameter:**
   - `id` (integer, required): ID du livre.
- **Response Example:**
```json
{
  "success": true,
  "book": {
    "id": 1,
    "title": "The Great Gatsby",
    "authors": [
      {
        "id": 1,
        "name": "F. Scott Fitzgerald"
      }
    ],
    "category": {
      "id": 1,
      "name": "Fiction"
    },
    "year": 1925,
    "description": "A novel set in the Jazz Age."
  }
}
```

---

### 1.3 **Add a New Book**
- **Endpoint:** `/books`
- **Method:** `POST`
- **Description:** Crée un nouveau livre.
- **Request Body Example:**
```json
{
  "title": "To Kill a Mockingbird",
  "author_ids": [1],
  "year": 1960,
  "category_id": 2,
  "description": "A novel about the serious issues of rape and racial inequality."
}
```

---

### 1.4 **Update a Book**
- **Endpoint:** `/books/{id}`
- **Method:** `PUT`
- **Description:** Met à jour les informations d'un livre existant.
- **Request Body Example:**
```json
{
  "title": "To Kill a Mockingbird (Updated Edition)",
  "author_ids": [1, 2],
  "year": 1960,
  "category_id": 2,
  "description": "An updated edition of the novel."
}
```

---

### 1.5 **Delete a Book**
- **Endpoint:** `/books/{id}`
- **Method:** `DELETE`
- **Description:** Supprime un livre par son ID.
- **Response Example:**
```json
{
  "success": true,
  "message": "Livre supprimé avec succès"
}
```

---

### 🔍 **Search Books**
- **Endpoint:** `/books/search`
- **Method:** `GET`
- **Description:** Recherche des livres par titre ou auteur.
- **Query Parameters:**
   - `title` (string, optional): Titre du livre.
   - `author` (string, optional): Nom de l'auteur.
- **Example Request:**
```
/books/search?title=Gatsby&author=Fitzgerald
```

---

## **2. Authors Endpoints**

---

### 2.1 **List All Authors**
- **Endpoint:** `/authors`
- **Method:** `GET`
- **Description:** Récupère la liste de tous les auteurs.
- **Response Example:**
```json
{
  "success": true,
  "authors": [
    {
      "id": 1,
      "name": "F. Scott Fitzgerald",
      "bio": "American novelist."
    }
  ]
}
```

---

### 2.2 **Get a Single Author**
- **Endpoint:** `/authors/{id}`
- **Method:** `GET`
- **Description:** Récupère les détails d'un auteur par son ID.
- **Response Example:**
```json
{
  "success": true,
  "author": {
    "id": 1,
    "name": "F. Scott Fitzgerald",
    "bio": "American novelist."
  }
}
```

---

### 2.3 **Add a New Author**
- **Endpoint:** `/authors`
- **Method:** `POST`
- **Description:** Crée un nouvel auteur.
- **Request Body Example:**
```json
{
  "name": "George Orwell",
  "bio": "Author of 1984 and Animal Farm."
}
```

---

### 2.4 **Update an Author**
- **Endpoint:** `/authors/{id}`
- **Method:** `PUT`
- **Description:** Met à jour un auteur existant.
- **Request Body Example:**
```json
{
  "name": "G. Orwell",
  "bio": "Updated bio description"
}
```

---

### 2.5 **Delete an Author**
- **Endpoint:** `/authors/{id}`
- **Method:** `DELETE`
- **Description:** Supprime un auteur par son ID.
- **Response Example:**
```json
{
  "success": true,
  "message": "Auteur supprimé avec succès"
}
```

---

## **3. Category Endpoints**

---

### 3.1 **List All Categories**
- **Endpoint:** `/categories`
- **Method:** `GET`
- **Description:** Récupère la liste de toutes les catégories.
- **Response Example:**
```json
{
  "success": true,
  "categories": [
    {
      "id": 1,
      "name": "Fiction",
      "description": "Novels and stories"
    }
  ]
}
```

---

### 3.2 **Get a Single Category**
- **Endpoint:** `/categories/{id}`
- **Method:** `GET`
- **Description:** Récupère les détails d'une catégorie par son ID.
- **Response Example:**
```json
{
  "success": true,
  "category": {
    "id": 1,
    "name": "Fiction",
    "description": "Novels and stories"
  }
}
```

---

### 3.3 **Add a New Category**
- **Endpoint:** `/categories`
- **Method:** `POST`
- **Description:** Crée une nouvelle catégorie.
- **Request Body Example:**
```json
{
  "name": "Science Fiction",
  "description": "Futuristic and speculative stories"
}
```

---

### 3.4 **Update a Category**
- **Endpoint:** `/categories/{id}`
- **Method:** `PUT`
- **Description:** Met à jour une catégorie existante.
- **Request Body Example:**
```json
{
  "name": "Sci-Fi",
  "description": "Updated category description"
}
```

---

### 3.5 **Delete a Category**
- **Endpoint:** `/categories/{id}`
- **Method:** `DELETE`
- **Description:** Supprime une catégorie par son ID.
- **Response Example:**
```json
{
  "success": true,
  "message": "Catégorie supprimée avec succès"
}
```