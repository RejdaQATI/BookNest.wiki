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