# 🛠️ **Test Plan: GESTION DES AUTEURS ET DES LIVRES** 🛠️

This document outlines the test plan for verifying the functionality of the Book and Author Management modules in the BookNest backend. It includes test objectives, scope, test cases, execution details, success criteria, and conclusions.

---

## 📋 **1. Objective**

To verify that the API requests for managing books and authors work correctly and can:
- Display all books and authors.
- Display a single book or author.
- Add new books and authors.
- Update existing books and authors.
- Delete books and authors.

---

## 📌 **2. Scope**

### ✔️ **Tested:**
- **Books:**
   - Display all books (`GET /api/books`)
   - Display a single book (`GET /api/books/{id}`)
   - Add a new book (`POST /api/books`)
   - Update a book (`PUT /api/books/{id}`)
   - Delete a book (`DELETE /api/books/{id}`)
- **Authors:**
   - Display all authors (`GET /api/authors`)
   - Display a single author (`GET /api/authors/{id}`)
   - Add a new author (`POST /api/authors`)
   - Update an author (`PUT /api/authors/{id}`)
   - Delete an author (`DELETE /api/authors/{id}`)

### ❌ **Not Tested:**
- Other functionalities of the site.

---

## 🧪 **3. Test Cases**

| **ID**   | **Description**                            | **Steps**                                                      | **Expected Result**                                           |
|----------|--------------------------------------------|----------------------------------------------------------------|---------------------------------------------------------------|
| **TC001** | Display all books                          | Perform a `GET` request to `/api/books`                         | A list of books is returned with status `200 OK`.              |
| **TC002** | Display a single book                      | Perform a `GET` request to `/api/books/{id}`                    | Book details are returned if ID exists, with status `200 OK`.  |
| **TC003** | Add a new book                             | Perform a `POST` request with valid data to `/api/books`        | Book is added with status `201 Created`.                       |
| **TC004** | Update a book                              | Perform a `PUT` request to `/api/books/{id}`                    | Book is updated with status `200 OK`.                          |
| **TC005** | Delete a book                              | Perform a `DELETE` request to `/api/books/{id}`                 | Book is deleted with status `200 OK`.                          |
| **TC006** | Display all authors                        | Perform a `GET` request to `/api/authors`                       | A list of authors is returned with status `200 OK`.            |
| **TC007** | Display a single author                    | Perform a `GET` request to `/api/authors/{id}`                  | Author details are returned if ID exists, with status `200 OK`.|
| **TC008** | Add a new author                           | Perform a `POST` request with valid data to `/api/authors`      | Author is added with status `201 Created`.                     |
| **TC009** | Update an author                           | Perform a `PUT` request to `/api/authors/{id}`                  | Author is updated with status `200 OK`.                        |
| **TC010** | Delete an author                           | Perform a `DELETE` request to `/api/authors/{id}`               | Author is deleted with status `200 OK`.                        |
| **TC011** | Add a book with missing required data      | Perform a `POST` request without title to `/api/books`          | Error message with status `400 Bad Request`.                   |
| **TC012** | Update a non-existing book or author       | Perform a `PUT` request to non-existing ID                      | Error message `Not Found` with status `404 Not Found`.         |
| **TC013** | Delete a non-existing book or author       | Perform a `DELETE` request to non-existing ID                   | Error message `Not Found` with status `404 Not Found`.         |
| **TC014** | Display all categories       | Perform a `GET` request to /api/categories                   | A list of categories is returned with status `200 OK`.         |
| **TC015** | Display a single category       | Perform a `GET` request to /api/categories/{id}                   | Category details are returned if ID exists, with status `200 OK`.         |
| **TC016** | Add a new category       | Perform a `POST` request with valid date to /api/categories                   | Category is added with status `201 Created`.         |
| **TC017** | Update a category       | Perform a `PUT` request to /api/categories/{id}                   | Category is updated with status `200 OK`.         |
| **TC018** | Delete a category       | Perform a `DELETE` request to /api/categories/{id}                   | Category is deleted with status `200 OK`.         |
| **TC019** | Add a category with missing required data       | Perform a `POST` request without name to /api/categories                   | Error message with status `400 Bad Request`.         |
| **TC020** | Update a non-existing category       | Perform a `PUT` request to non-existing ID                   | Error message `Not Found` with status `404 Not Found`.         |
| **TC021** | Delete a non-existing category       | Perform a `DELETE` request to non-existing ID                   | Error message `Not Found` with status `404 Not Found`.         |

---

## 🛠️ **4. Execution**

- **Execution Type:** Manual testing using Postman or cURL.  
- **Results:** Record pass/fail status and error messages directly in the test cases table above.

---

### 🖥️ **4.1 Example Test Execution (Using Postman)**

**Test Case ID:** TC008 - Add a new author  
**Method:** `POST`  
**Endpoint:** `/api/authors`  
**Request Body Example:**
```json
{
  "name": "J.K. Rowling",
  "bio": "British author, best known for the Harry Potter series"
}
```

**Expected Response:**
- **Status Code:** `201 Created`  
- **Body Example:**
```json
{
  "success": true,
  "author": {
    "id": 4,
    "name": "J.K. Rowling",
    "bio": "British author, best known for the Harry Potter series"
  }
}
```

---

### 🖥️ **4.2 Example Test Execution (Using cURL)**

**Test Case ID:** TC010 - Delete an author  
**Command:**
```bash
curl -X DELETE http://localhost:8000/api/authors/4
```

**Expected Response:**
- **Status Code:** `200 OK`  
- **Body:**
```json
{
  "success": true,
  "message": "Auteur supprimé avec succès"
}
```

---

## ✅ **5. Success Criteria**

- All test cases pass without errors.
- Error messages are clear and relevant:
   - **400 Bad Request:** For invalid input.  
   - **404 Not Found:** For non-existing resources.  
   - **500 Internal Server Error:** For unexpected failures.

---

## ❌ **6. Failure Criteria**

- Any test case fails.
- Inconsistent or unclear error messages.
- Invalid data accepted without proper validation.

---

## 🏁 **7. Conclusion**

- **If all tests pass:**  
   - The backend API for book and author management is functional and ready for deployment.

- **If issues are found:**  
   - They must be documented and fixed before deployment.