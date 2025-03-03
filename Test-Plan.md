# 🛠️ **Test Plan: GESTION DES LIVRES** 🛠️

This document outlines the test plan for verifying the functionality of the Book Management module in the BookNest backend. It includes test objectives, scope, test cases, execution details, success criteria, and conclusions.

---

## 📋 **1. Objective**

To verify that the API requests for managing books work correctly and can:
- Display all books.
- Display a single book.
- Add new books.
- Update existing books.
- Delete books.

---

## 📌 **2. Scope**

### ✔️ **Tested:**
- Display all books (`GET /api/books`)
- Display a single book (`GET /api/books/{id}`)
- Add a new book (`POST /api/books`)
- Update a book (`PUT /api/books/{id}`)
- Delete a book (`DELETE /api/books/{id}`)

### ❌ **Not Tested:**
- Other functionalities of the site.

---

## 🧪 **3. Test Cases**

| **ID**   | **Description**                      | **Steps**                                                    | **Expected Result**                                         |
|----------|--------------------------------------|--------------------------------------------------------------|--------------------------------------------------------------|
| **TC001** | Display all books                    | Perform a `GET` request to `/api/books`                       | A list of books is returned with status `200 OK`.             |
| **TC002** | Display a single book                | Perform a `GET` request to `/api/books/{id}`                  | Book details are returned if ID exists, with status `200 OK`. |
| **TC003** | Add a new book                       | Perform a `POST` request with valid data to `/api/books`      | The book is added to the database with status `201 Created`.  |
| **TC004** | Update a book                        | Perform a `PUT` request with valid ID to `/api/books/{id}`    | The book information is updated with status `200 OK`.         |
| **TC005** | Delete a book                        | Perform a `DELETE` request to `/api/books/{id}`               | The book is deleted with status `204 No Content`.             |
| **TC006** | Add a book with missing required data| Perform a `POST` request without title to `/api/books`        | Error message with status `400 Bad Request`.                  |
| **TC007** | Update a non-existing book           | Perform a `PUT` request to `/api/books/9999`                  | Error message `Book not found` with status `404 Not Found`.   |
| **TC008** | Delete a non-existing book           | Perform a `DELETE` request to `/api/books/9999`               | Error message `Book not found` with status `404 Not Found`.   |

---

## 🛠️ **4. Execution**

- **Execution Type:** Manual testing using Postman or cURL.  
- **Results:** Record pass/fail status and error messages directly in the test cases table above.

---

### 🖥️ **4.1 Example Test Execution (Using Postman)**

**Test Case ID:** TC003 - Add a new book  
**Method:** `POST`  
**Endpoint:** `/api/books`  
**Request Body Example:**
```json
{
  "title": "To Kill a Mockingbird",
  "author": "Harper Lee",
  "isbn": "9780061120084",
  "category": "Classic",
  "description": "A novel about moral growth and racism."
}
```

**Expected Response:**
- **Status Code:** `201 Created`  
- **Body Example:**
```json
{
  "message": "Book created successfully",
  "data": {
    "id": 10,
    "title": "To Kill a Mockingbird"
  }
}
```

---

### 🖥️ **4.2 Example Test Execution (Using cURL)**

**Test Case ID:** TC005 - Delete a book  
**Command:**
```bash
curl -X DELETE http://localhost:8000/api/books/10
```

**Expected Response:**
- **Status Code:** `204 No Content`  
- **Body:** *(empty)*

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
   - The backend API for book management is functional and ready for deployment.

- **If issues are found:**  
   - They must be documented and fixed before deployment.