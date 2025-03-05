# 📚 **BookNest API Endpoints**

This document provides an updated and comprehensive list of API endpoints for managing books in the BookNest library system. Each endpoint is documented with its method, URL, parameters, and response examples.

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
- **Description:** Retrieves a list of all books along with their authors and categories.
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
- **Description:** Retrieves details of a single book by ID along with authors and category information.
- **Path Parameter:**
   - `id` (integer, required): ID of the book.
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

- **Error Response:**
```json
{
  "success": false,
  "message": "Livre non trouvé"
}
```

---

### 1.3 **Add a New Book**
- **Endpoint:** `/books`
- **Method:** `POST`
- **Description:** Creates a new book and associates it with authors and a category.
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

- **Response Example:**
```json
{
  "success": true,
  "book": {
    "id": 3,
    "title": "To Kill a Mockingbird",
    "authors": [
      {
        "id": 1,
        "name": "Harper Lee"
      }
    ],
    "category": {
      "id": 2,
      "name": "Classic"
    }
  }
}
```

- **Validation Errors:**
```json
{
  "success": false,
  "message": "Validation error",
  "errors": {
    "title": ["The title field is required."]
  }
}
```

---

### 1.4 **Update a Book**
- **Endpoint:** `/books/{id}`
- **Method:** `PUT`
- **Description:** Updates the information of an existing book, including title, authors, category, and description.
- **Path Parameter:**
   - `id` (integer, required): ID of the book to update.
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

- **Response Example:**
```json
{
  "success": true,
  "book": {
    "id": 3,
    "title": "To Kill a Mockingbird (Updated Edition)",
    "authors": [
      {
        "id": 1,
        "name": "Harper Lee"
      },
      {
        "id": 2,
        "name": "Another Author"
      }
    ],
    "category": {
      "id": 2,
      "name": "Classic"
    }
  }
}
```

- **Error Response:**
```json
{
  "success": false,
  "message": "Livre non trouvé"
}
```

---

### 1.5 **Delete a Book**
- **Endpoint:** `/books/{id}`
- **Method:** `DELETE`
- **Description:** Deletes a book from the library and detaches associated authors.
- **Path Parameter:**
   - `id` (integer, required): ID of the book to delete.
- **Response Example:**
```json
{
  "success": true,
  "message": "Livre supprimé avec succès"
}
```

- **Error Response:**
```json
{
  "success": false,
  "message": "Livre non trouvé"
}
```

---

### 🔍 **Search Books**
- **Endpoint:** `/books/search`
- **Method:** `GET`
- **Description:** Searches books by title or author.
- **Query Parameters:**
   - `title` (string, optional): Title of the book.
   - `author` (string, optional): Author of the book.
- **Example Request:**
```
/books/search?title=Gatsby&author=Fitzgerald
```

- **Response Example:**
```json
{
  "success": true,
  "books": [
    {
      "id": 1,
      "title": "The Great Gatsby",
      "author": "F. Scott Fitzgerald",
      "category": "Fiction",
      "available": true
    }
  ]
}
```

---

## **2. Category Endpoints**

---

### 2.1 **List Categories**
- **Endpoint:** `/categories`
- **Method:** `GET`
- **Description:** Retrieves a list of all categories along with the books and authors attached to it.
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

### 2.2 **Show Category**
- **Endpoint:** `/categories/{id}`
- **Method:** `GET`
- **Description:** Retrieves details a single category by ID along with authors and books information.
- **Path Parameter:**
   - `id` (integer, required): ID of the category.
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

- **Error Response:**
```json
{
  "success": false,
  "message": "Catégorie non trouvée"
}
```

---

### 2.3 **Create a New Category**
- **Endpoint:** `/categories`
- **Method:** `POST`
- **Description:** Creates a new category to be later associated to books and therefore, author.
- **Request Body Example:**
```json
{
  "name": "Science Fiction",
  "description": "Futuristic and speculative stories"
}
```

- **Response Example:**
```json
{
  "success": true,
  "category": {
    "id": 2,
    "name": "Science Fiction",
    "description": "Futuristic and speculative stories"
  }
}
```

- **Validation Errors:**
```json
{
  "success": false,
  "message": "Validation error",
  "errors": {
    "name": ["The title field is required."]
  }
}
```

---

### 2.4 **Update a Category**
- **Endpoint:** `/categories/{id}`
- **Method:** `PUT`
- **Description:** Updates the information of an existing category, including books and authors.
- **Path Parameter:**
   - `id` (integer, required): ID of the category to update.
- **Request Body Example:**
```json
{
  "name": "Sci-Fi",
  "description": "Updated category description"
}
```

- **Response Example:**
```json
{
  "success": true,
  "category": {
    "id": 2,
    "name": "Sci-Fi",
    "description": "Updated category description"
  }
}
```

- **Error Response:**
```json
{
  "success": false,
  "message": "Catégorie non trouvé"
}
```

---

### 2.5 **Delete a Category**
- **Endpoint:** `/categories/{id}`
- **Method:** `DELETE`
- **Description:** Deletes a category from the library and detaches associated books and authors.
- **Path Parameter:**
   - `id` (integer, required): ID of the category to delete.
- **Response Example:**
```json
{
  "success": true,
  "message": "Catégorie supprimée avec succès"
}
```

- **Error Response:**
```json
{
  "success": false,
  "message": "Catégorie non trouvée"
}
```

---

## 📚 **3. Authors Endpoints**

---

### 3.1 **List All Authors**
- **Endpoint:** `/authors`
- **Method:** `GET`
- **Description:** Retrieves a list of all authors along with their books and categories.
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
          "name": "J.K. Rowling",
          "bio": "British author, best known for Harry Potter."
        }
      ]
    }
```

---

### 3.2 **Get a Single Author**
- **Endpoint:** `/authors/{id}`
- **Method:** `GET`
- **Description:** Retrieves details of a single author by ID along with their books and category information.
- **Path Parameter:**
   - `id` (integer, required): ID of the author.
- **Response Example:**
```json
{
  "success": true,
  "author": {
    "id": 1,
    "name": "J.K. Rowling",
    "bio": "British author, best known for Harry Potter."
  }
}
```

- **Error Response:**
```json
{
  "success": false,
  "message": "Auteur non trouvé"
}
```

---

### 3.3 **Add a New Author**
- **Endpoint:** `/authors`
- **Method:** `POST`
- **Description:** Creates a new author.
- **Request Body Example:**
```json
{
  "name": "George Orwell",
  "bio": "Author of 1984 and Animal Farm."
}
```

- **Response Example:**
```json
{
  "success": true,
  "author": {
    "id": 2,
    "name": "George Orwell",
    "bio": "Author of 1984 and Animal Farm."
  }
}
```

- **Validation Errors:**
```json
{
  "success": false,
  "message": "Validation error",
  "errors": {
    "title": ["The name field is required."]
  }
}
```

---

### 3.4 **Update an Author**
- **Endpoint:** `/authors/{id}`
- **Method:** `PUT`
- **Description:** Updates the information of an existing author, including books and category.
- **Path Parameter:**
   - `id` (integer, required): ID of the author to update.
- **Request Body Example:**
```json
{
  "name": "G. Orwell",
  "bio": "Updated bio description"
}
```

- **Response Example:**
```json
{
  "success": true,
  "book": {
    "id": 2,
    "name": "G. Orwell",
    "bio": "Updated bio description"
  }
}
```

- **Error Response:**
```json
{
  "success": false,
  "message": "Auteur non trouvé"
}
```

---

### 3.5 **Delete an Author**
- **Endpoint:** `/authors/{id}`
- **Method:** `DELETE`
- **Description:** Deletes an author from the library and detaches associated books.
- **Path Parameter:**
   - `id` (integer, required): ID of the author to delete.
- **Response Example:**
```json
{
  "success": true,
  "message": "Auteur supprimé avec succès"
}
```

- **Error Response:**
```json
{
  "success": false,
  "message": "Auteur non trouvé"
}
```

---

### 🔍 **Search Authors**
- **Endpoint:** `/authors/search`
- **Method:** `GET`
- **Description:** Searches authors by name or book.
- **Query Parameters:**
   - `author` (string, optional): Name of the author.
   - `book` (string, optional): Title of the book.
- **Example Request:**
```
/authors/search?title=Gatsby&author=Fitzgerald
```

- **Response Example:**
```json
{
  "success": true,
  "authors": [
    {
      "id": 1,
      "title": "The Great Gatsby",
      "author": "F. Scott Fitzgerald",
      "category": "Fiction",
      "available": true
    }
  ]
}
```

---