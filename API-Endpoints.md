# 📚 **BookNest API Endpoints**

This document provides a comprehensive list of API endpoints for managing books and authors in the BookNest library system. Each endpoint is documented with its method, URL, parameters, and response examples.

---

## 🖇️ **Base URL:**
```
http://your-domain/api
```

---

## 📚 **1. Books Endpoints**

### 1.1 **List All Books**
- **Endpoint:** `/books`
- **Method:** `GET`
- **Description:** Retrieves a list of all books available in the library.
- **Response Example:**
```json
[
  {
    "id": 1,
    "title": "The Great Gatsby",
    "author": "F. Scott Fitzgerald",
    "category": "Fiction",
    "available": true
  }
]
```

---

### 1.2 **Get a Single Book**
- **Endpoint:** `/books/{id}`
- **Method:** `GET`
- **Description:** Retrieves details of a single book based on its ID.

---

### 1.3 **Add a New Book**
- **Endpoint:** `/books`
- **Method:** `POST`
- **Request Body Example:**
```json
{
  "title": "To Kill a Mockingbird",
  "author_ids": [1],
  "category_id": 2,
  "year": 1960,
  "description": "A novel about racial inequality."
}
```

---

### 1.4 **Update a Book**
- **Endpoint:** `/books/{id}`
- **Method:** `PUT`

---

### 1.5 **Delete a Book**
- **Endpoint:** `/books/{id}`
- **Method:** `DELETE`

---

### 🔍 **Search Books**
- **Endpoint:** `/books/search`
- **Method:** `GET`

---

## 🖋️ **2. Authors Endpoints**

### 2.1 **List All Authors**
- **Endpoint:** `/authors`
- **Method:** `GET`
- **Description:** Retrieves a list of all authors.
- **Response Example:**
```json
[
  {
    "id": 1,
    "name": "George Orwell",
    "bio": "English novelist and essayist"
  }
]
```

---

### 2.2 **Get a Single Author**
- **Endpoint:** `/authors/{id}`
- **Method:** `GET`
- **Description:** Retrieves details of a single author based on their ID.
- **Response Example:**
```json
{
  "id": 1,
  "name": "George Orwell",
  "bio": "English novelist and essayist"
}
```

- **Error Response:**
```json
{
  "message": "Auteur non trouvé"
}
```

---

### 2.3 **Add a New Author**
- **Endpoint:** `/authors`
- **Method:** `POST`
- **Request Body Example:**
```json
{
  "name": "J.K. Rowling",
  "bio": "British author, best known for the Harry Potter series"
}
```

- **Response Example:**
```json
{
  "message": "Auteur créé avec succès",
  "data": {
    "id": 3,
    "name": "J.K. Rowling"
  }
}
```

---

### 2.4 **Update an Author**
- **Endpoint:** `/authors/{id}`
- **Method:** `PUT`
- **Request Body Example:**
```json
{
  "name": "J.K. Rowling",
  "bio": "British author"
}
```

- **Response Example:**
```json
{
  "message": "Auteur mis à jour avec succès",
  "data": {
    "id": 3,
    "name": "J.K. Rowling"
  }
}
```

---

### 2.5 **Delete an Author**
- **Endpoint:** `/authors/{id}`
- **Method:** `DELETE`
- **Response Example:**
```json
{
  "message": "Auteur supprimé avec succès"
}
```

- **Error Response:**
```json
{
  "message": "Auteur non trouvé"
}
```

---

This documentation should help you understand the API structure. If you need further assistance, just let me know! 😊