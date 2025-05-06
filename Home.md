

---

## 📘 CRUD API for Book Entity

This API allows you to Create, Read, Update, and Delete books from a MongoDB database using PHP.

---

### 🔧 Configuration

Make sure `config.php` connects properly to your MongoDB instance:

```php
<?php
require 'vendor/autoload.php';

$client = new MongoDB\Client("mongodb://localhost:27017");
$collection = $client->library->books;
?>
```

---

## 📌 Endpoints

### 1. 📖 Create a Book

* **URL**: `POST /create.php`
* **Content-Type**: `application/json`
* **Body**:

```json
{
    "title": "The Great Gatsby",
    "author": "F. Scott Fitzgerald",
    "year": 1925,
    "genre": "Classic Fiction"
}
```

* **Response**:

```json
{
    "message": "Book created successfully",
    "id": "681828c23e03b21a2e0d5262"
}
```

---

### 2. 📚 Read All Books

* **URL**: `GET /read.php`
* **Response**:

```json
[
    {
        "_id": "681828c23e03b21a2e0d5262",
        "title": "The Great Gatsby",
        "author": "F. Scott Fitzgerald",
        "year": 1925,
        "genre": "Classic Fiction",
        "created_at": "2025-05-05 02:56:02"
    }
]
```

---

### 3. ✏️ Update a Book

* **URL**: `PUT /update.php`
* **Content-Type**: `application/json`
* **Body**:

```json
{
    "id": "681828c23e03b21a2e0d5262",
    "title": "The Great Gatsby - Revised Edition",
    "year": 1926
}
```

* **Response**:

```json
{
    "message": "Book updated successfully"
}
```

---

### 4. ❌ Delete a Book

* **URL**: `DELETE /delete.php`
* **Content-Type**: `application/json`
* **Body**:

```json
{
    "id": "681828c23e03b21a2e0d5262"
}
```

* **Response**:

```json
{
    "message": "Book deleted successfully"
}
```

---

### ✅ Notes

* Use **Postman** to test each endpoint with proper headers and request types.
* MongoDB must be running locally (`localhost:27017`) unless modified.
* Each book document includes a `created_at` field using `UTCDateTime`.

---


