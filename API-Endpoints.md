# 📚 BookNest API Endpoints

This document provides a comprehensive list of API endpoints for managing books in the BookNest library system. Each endpoint is documented with its method, URL, parameters, and response examples.

---

## 🖇️ **Base URL:**
```
http://your-domain/api
```

---

## 📚 **1. Books Endpoints**

### 1.1 **List All Books**
- **Endpoint:** `/livres`
- **Method:** `GET`
- **Description:** Retrieves a list of all books available in the library.
- **Response Example:**
```json
[
  {
    "id": 1,
    "title": "The Great Gatsby",
    "author": "F. Scott Fitzgerald",
    "isbn": "9780141182636",
    "category": "Fiction",
    "available": true
  },
  {
    "id": 2,
    "title": "1984",
    "author": "George Orwell",
    "isbn": "9780451524935",
    "category": "Dystopian",
    "available": false
  }
]
```

---

### 1.2 **Get a Single Book**
- **Endpoint:** `/livres/{id}`
- **Method:** `GET`
- **Description:** Retrieves details of a single book based on its ID.
- **Path Parameter:**
   - `id` (integer, required): ID of the book.
- **Response Example:**
```json
{
  "id": 1,
  "title": "The Great Gatsby",
  "author": "F. Scott Fitzgerald",
  "isbn": "9780141182636",
  "category": "Fiction",
  "available": true
}
```

- **Error Response:**
```json
{
  "message": "Livre non trouvé"
}
```

---

### 1.3 **Add a New Book**
- **Endpoint:** `/livres`
- **Method:** `POST`
- **Description:** Creates a new book in the library.
- **Request Body Example:**
```json
{
  "title": "To Kill a Mockingbird",
  "author": "Harper Lee",
  "isbn": "9780061120084",
  "category": "Classic",
  "description": "A novel about the serious issues of rape and racial inequality."
}
```

- **Response Example:**
```json
{
  "message": "Livre créé avec succès",
  "data": {
    "id": 3,
    "title": "To Kill a Mockingbird"
  }
}
```

- **Validation Errors:**
```json
{
  "message": "Validation error",
  "errors": {
    "isbn": ["The isbn has already been taken."]
  }
}
```

---

### 1.4 **Update a Book**
- **Endpoint:** `/livres/{id}`
- **Method:** `PUT`
- **Description:** Updates the information of an existing book.
- **Path Parameter:**
   - `id` (integer, required): ID of the book to update.
- **Request Body Example:**
```json
{
  "title": "To Kill a Mockingbird (Updated Edition)",
  "available": false
}
```

- **Response Example:**
```json
{
  "message": "Livre mis à jour avec succès",
  "data": {
    "id": 3,
    "title": "To Kill a Mockingbird (Updated Edition)",
    "available": false
  }
}
```

- **Error Response:**
```json
{
  "message": "Livre non trouvé"
}
```

---

### 1.5 **Delete a Book**
- **Endpoint:** `/livres/{id}`
- **Method:** `DELETE`
- **Description:** Deletes a book from the library.
- **Path Parameter:**
   - `id` (integer, required): ID of the book to delete.
- **Response Example:**
```json
{
  "message": "Livre supprimé avec succès"
}
```

- **Error Response:**
```json
{
  "message": "Livre non trouvé"
}
```

---

## 🔍 **Search Books**
- **Endpoint:** `/livres/search`
- **Method:** `GET`
- **Description:** Searches books by title or author.
- **Query Parameters:**
   - `title` (string, optional): Title of the book.
   - `author` (string, optional): Author of the book.
- **Example Request:**
```
/livres/search?title=Gatsby&author=Fitzgerald
```

- **Response Example:**
```json
[
  {
    "id": 1,
    "title": "The Great Gatsby",
    "author": "F. Scott Fitzgerald",
    "isbn": "9780141182636",
    "category": "Fiction",
    "available": true
  }
]
```