Welcome to the stacked wiki!

DB Schema
![Library](https://github.com/user-attachments/assets/c248d800-cbd4-4a84-929a-4bb301d09ee0)

## User Authentication/Authorization

### All endpoints that require authentication

All endpoints that require a current user to be logged in.

- Request: endpoints that require authentication
- Error Response: Require authentication
  - Status Code: 401
  - Headers:
    - Content-Type: application/json
    - Body:
  
        ```json
            {
                "message": "Authentication required"
            }
        ```

### All endpoints that require authorization

All endpoints that require authentication and the current user does not have the correct role(s) or permission(s).

- Request: endpoints that require proper authorization
- Error Response: Requires proper authorization
  - Status Code: 403
  - Headers:
    - Content-Type: application/json
    - Body:

        ```json
            {
                "message": "Forbidden"
            }
        ```

### Get the Current User

Returns the information about the current user that is logged in.

Require Authentication: false

- Request 
  - Mehod: GET
  - Route path: /api/session
  - Body: none

- Successful response when there is a logged in user:
  - Status Code: 200
  - Headers:
    - Content-Type: application/json
    - Body:

        ```json
            {
                "user": {
                    "id": 1,
                    "first_name": "Demo",
                    "last_name": "Lition",
                    "username": "Demolition",
                    "email": "demo@aa.io",
                    "tier": "Basic",
                    "is_admin": "False",
                    "avatar_id": 1
                }
            }
        ```

- Successful response when there is no logged in user:
  - Status Code: 200
  - Headers: 
    - Content-Type: application/json
    - Body:

        ```json
            {
                "user": null
            }
        ```

### Log In a User

Logs in a current user with valid credentials and returns the current user's information.

- Require Authentication: false
- Request
  - Method: POST
  - Route path: /api/session
  - Headers:
    - Content-Type: application/json
  - Body:

        ```json
            {
                "credential": "demo@aa.io",
                "password": "password"
            }
        ```
- Successful Response
  - Status Code: 200
  - Headers:
    - Content-Type: application/json
  - Body:

        ```json
            {
                "user": {
                    "id": 1,
                    "first_name": "Demo",
                    "last_name": "Lition",
                    "email": "demo@aa.io",
                    "username": "Demo-lition",
                    "tier": "Basic",
                    "is_admin": "false",
                    "avatar_id": 1
                }
            }
        ```

- Error Response: Invalid credentials
  - Status Code: 401
  - Headers:
    - Content-Type: application/json
  - Body:

        ```json
            {
                "message": "Invalid credentials"
            }
        ```

- Error Response: Body validation errors
  - Status Code: 400
  - Headers:
    - Content-Type: application/json
  - Body:

        ```json
            {
                "message": "Bad Request",
                "errors": {
                    "credential": "Email or username is required",
                    "password": "Password is required"
                }
            }
        ```

## Users

### Sign Up a User

Creates a new user, logs them in as the current user, and returns the current user's information.

- Require Authentication: false
- Request
  - Method: POST
  - Route path: /api/users
  - Headers:
    - Content-Type: application/json
  - Body:

        ```json
            {
                "first_name": "Demo",
                "last_name": "Lition",
                "email": "demo@aa.io",
                "username": "Demo-lition",
                "password": "password",
                "tier": "Basic"
            }
        ```
- Successful Response: 
  - Status Code: 201
  - Headers:
    - Content-Type: application/json
  - Body:

        ```json
            {
                "user": {
                    "id": 1,
                    "first_name": "Demo",
                    "last_name": "Lition",
                    "email": "demo@aa.io",
                    "username": "Demo-lition",
                    "tier": "Basic",
                    "is_admin": "false",
                    "avatar_id": 1
                }
            }
        ```
- Error response: User already exists with the specified email or username
  - Status Code: 500
  - Headers:
    - Content-Type: application/json
  - Body:

        ```json
            {
                "message": "User already exists",
                "errors": {
                    "email": "User with that email already exists",
                    "username": "User with that username already exists"
                }
            }
        ```
- Error response: Body validation errors
  - Status Code: 400
  - Headers:
    - Content-Type: application/json
  - Body:

        ```json
            {
                "message": "Bad Request",
                "errors": {
                    "email": "Invalid email",
                    "username": "Username is required",
                    "first_name": "First Name is required",
                    "last_name": "Last Name is required",
                }
            }
        ```

### Get all Users

Returns all the users.

- Require Authentication: true
- Request
  - Method: GET
  - Route path: /api/users
  - Body: none
- Successful Response
  - Status Code: 200
  - Headers:
    - Content-Type: application/json
  - Body:

        ```json
            {
                "Users": [
                    {
                        "id": 1,
                        "first_name": "Demo",
                        "last_name": "Lition",
                        "username": "Demo-lition",
                        "email": "demo@aa.io",
                        "tier": "Basic",
                        "is_admin": "false"
                    },
                    {
                        "id": 2,
                        "first_name": "Some",
                        "last_name": "Body",
                        "username": "SomeBody",
                        "email": "somebody@aa.io",
                        "tier": "Basic",
                        "is_admin": "false"
                    },
                    {
                        "id": 3,
                        "first_name": "No",
                        "last_name": "Body",
                        "username": "NoBody",
                        "email": "nobody@aa.io",
                        "tier": "Premium",
                        "is_admin": "false"
                    }
                ]
            }
        ```

### Update a User

Updates and returns an existing user.

- Require Authentication: true
- Require proper authorization: User profile must belong to the current user
- Request
  - Method: PUT
  - Route path: /api/users/:user_id
  - Headers:
    - Content-Type: application/json
  - Body:

        ```json
            {
                "first_name": "Demo",
                "last_name": "Lition",
                "email": "demo@aa.io",
                "username": "Demo-lition",
                "tier": "Premium",
                "is_admin": "false",
                "avatar_id": 2
            }
        ```
- Successful Response
  - Status Code: 200
  - Headers:
    - Content-Type: application/json
  - Body:

        ```json
            {
                "first_name": "Demo",
                "last_name": "Lition",
                "email": "demo@aa.io",
                "username": "Demo-lition",
                "tier": "Premium",
                "is_admin": "false",
                "avatar_id": 2
            }
        ```
- Error response: Body validation errors
  - Status Code: 400
  - Headers:
    - Content-Type: application/json
  - Body:

        ```json
            {
                "message": "Bad Request",
                "errors": {
                    "first_name": "First Name is required",
                    "last_name": "Last Name is required",
                    "email": "Email is required",
                    "username": "Username is required",
                    "tier": "Tier is required"
                }
            }
        ```
- Error response: Couldn't find a User with the specified id
  - Status Code: 404
  - Headers:
    - Content-Type: application/json
  - Body:

        ```json
            {
                "message": "User couldn't be found"
            }
        ```

### Delete a User

Deletes an existing user.

- Require Authentication: true
- Require proper authorization: Current user must be an admin
- Request
  - Method: DELETE
  - Route path: /api/users
  - Body: none
- Successful Response
  - Status Code: 200
  - Headers:
    - Content-Type: application/json
  - Body:

        ```json
            {
                "message": "Successfully deleted"
            }
        ```
- Error response: Couldn't find a User with the specified id
  - Status Code: 404
  - Headers:
    - Content-Type: application/json
  - Body:

        ```json
            {
                "message": "User couldn't be found"
            }
        ```

## Books

### Get all Books

Returns all the books.

- Require Authentication: false
- Request
  - Method: GET
  - Route path: /api/books/
  - Body: none
- Successful Response
  - Status Code: 200
  - Headers:
    - Content-Type: application/json
  - Body:

        ```json
            {
                "Books": [
                    {
                        "id": 1,
                        "title": "The Great Gatsby",
                        "author": "F. Scott Fitzgerald",
                        "description": "A novel about the American dream, love, and tragedy.",
                        "genre": "Fiction",
                        "cover_image": "https://example.com/images/great-gatsby.jpg",
                        "total_copies": 10,
                        "available_copies": 4,
                        "published_year": 1925,
                        "created_at": "2025-01-01T12:00:00Z",
                        "updated_at": "2025-01-06T15:00:00Z"
                    },
                    {
                        "id": 2,
                        "title": "To Kill a Mockingbird",
                        "author": "Harper Lee",
                        "description": "A story of racial injustice and moral growth in the Deep South.",
                        "genre": "Fiction",
                        "cover_image": "https://example.com/images/to-kill-a-mockingbird.jpg",
                        "total_copies": 15,
                        "available_copies": 9,
                        "published_year": 1960,
                        "created_at": "2025-01-02T14:00:00Z",
                        "updated_at": "2025-01-05T10:00:00Z"
                    },
                    {
                        "id": 3,
                        "title": "Sapiens: A Brief History of Humankind",
                        "author": "Yuval Noah Harari",
                        "description": "A deep dive into the history and evolution of humanity.",
                        "genre": "Non-Fiction",
                        "cover_image": "https://example.com/images/sapiens.jpg",
                        "total_copies": 8,
                        "available_copies": 2,
                        "published_year": 2011,
                        "created_at": "2025-01-03T11:30:00Z",
                        "updated_at": "2025-01-06T09:45:00Z"
                    }
                ],
                "total_books": 3
            }
        ```

### Get all Books borrowed by the Current User

Returns all the books borrowed by the current user.

- Require Authentication: true
- Request
  - Method: GET
  - Route path: /api/books/current
  - Body: none
- Successful Response
  - Status Code: 200
  - Headers:
    - Content-Type: application/json
  - Body:

        ```json
            {
                "Books": [
                    {
                        "id": 3,
                        "title": "Sapiens: A Brief History of Humankind",
                        "author": "Yuval Noah Harari",
                        "description": "A deep dive into the history and evolution of humanity.",
                        "genre": "Non-Fiction",
                        "cover_image": "https://example.com/images/sapiens.jpg",
                        "published_year": 2011,
                        "Borrowing_Transactions": {
                            "borrow_date": "2025-01-10",
                            "due_date": "2025-01-24"
                        }
                    }
                ]
            }
        ```

### Get details of a Book from an id

Returns the details of a book specified by its id.

- Require Authentication: false
- Request
  - Method: GET
  - Route path: /api/books/:book_id
  - Body: none
- Successful Response
  - Status Code: 200
  - Headers:
    - Content-Type: application/json
  - Body:

        ```json
            {
                "Books": [
                    {
                        "id": 1,
                        "title": "The Great Gatsby",
                        "author": "F. Scott Fitzgerald",
                        "description": "A novel about the American dream, love, and tragedy.",
                        "genre": "Fiction",
                        "cover_image": "https://example.com/images/great-gatsby.jpg",
                        "total_copies": 10,
                        "available_copies": 4,
                        "published_year": 1925,
                        "created_at": "2025-01-01T12:00:00Z",
                        "updated_at": "2025-01-06T15:00:00Z",
                        "avg_rating": 3.0,
                        "num_reviews": 3
                    },
                ]
            }
        ```
- Error response: Couldn't find a Book with the specified id
  - Status Code: 404
  - Headers:
    - Content-Type: application/json
  - Body:

        ```json
            {
                "message": "Book couldn't be found"
            }
        ```

### Create a Book

Creates and returns a new book.

- Requires Authentication: true
- Request
  - Method: POST
  - Route path: /api/books
  - Headers:
    - Content-Type: application/json
  - Body:

        ```json
            {
                "title": "The Great Gatsby",
                "author": "F. Scott Fitzgerald",
                "description": "A novel about the American dream, love, and tragedy.",
                "genre": "Fiction",
                "cover_image": "https://example.com/images/great-gatsby.jpg",
                "total_copies": 10,
                "available_copies": 4,
                "published_year": 1925
            }
        ```
- Successful Response
  - Status Code: 201
  - Headers:
    - Content-Type: application/json
  - Body:

        ```json
            {
                "id": 1,
                "title": "The Great Gatsby",
                "author": "F. Scott Fitzgerald",
                "description": "A novel about the American dream, love, and tragedy.",
                "genre": "Fiction",
                "cover_image": "https://example.com/images/great-gatsby.jpg",
                "total_copies": 10,
                "available_copies": 4,
                "published_year": 1925,
                "created_at": "2025-01-01T12:00:00Z",
                "updated_at": "2025-01-06T15:00:00Z",   
            }
        ```
- Error response: Body validation errors
  - Status Code: 400
  - Headers:
    - Content-Type: application/json
  - Body:

        ```json
            {
                "message": "Bad Request",
                "errors": {
                    "title": "Title is required",
                    "author": "Author is required",
                    "description": "Description is required",
                    "genre": "Genre is required",
                    "cover_image": "Cover is required",
                    "total_copies": "Total copies is required",
                    "available_copies": "Available copies is required",
                    "published_year": "Published year is required"
                }
            }

### Edit a Book

Updates and returns an existing Bok.

- Require Authentication: true
- Require proper authorization: User must be admin.
- Request
  - Method: PUT
  - Route path: /api/books/:book_id
  - Headers:
    - Content-Type: application/json
  - Body:

        ```json
            {
                "title": "To Kill a Mockingbird",
                "author": "Harper Lee",
                "description": "A story of racial injustice and moral growth in the Deep South.",
                "genre": "Fiction",
                "cover_image": "https://example.com/images/to-kill-a-mockingbird.jpg",
                "total_copies": 15,
                "available_copies": 9,
                "published_year": 1960,
            }
        ```
- Successful Response
  - Status Code: 200
  - Headers:
    - Content-Type: application/json
  - Body:

        ```json
            {
                "id": 1,
                "title": "To Kill a Mockingbird",
                "author": "Harper Lee",
                "description": "A story of racial injustice and moral growth in the Deep South.",
                "genre": "Fiction",
                "cover_image": "https://example.com/images/to-kill-a-mockingbird.jpg",
                "total_copies": 15,
                "available_copies": 9,
                "published_year": 1960,
                "created_at": "2025-01-01T12:00:00Z",
                "updated_at": "2025-01-06T15:00:00Z",   
            }
        ```
- Error response: Body validation errors
  - Status Code: 400
  - Headers:
    - Content-Type: application/json
  - Body:

        ```json
            {
                "message": "Bad Request",
                "errors": {
                    "title": "Title is required",
                    "author": "Author is required",
                    "description": "Description is required",
                    "genre": "Genre is required",
                    "cover_image": "Cover is required",
                    "total_copies": "Total copies is required",
                    "available_copies": "Available copies is required",
                    "published_year": "Published year is required"
                }
            }
        ```
- Error response: Couldn't find a Book with the specified ID
  - Status Code: 404
  - Headers:
    - Content-Type: application/json
  - Body:

        ```json
            {
                "message": "Book couldn't be found"
            }
        ```

### Delete a Book

Deletes an existing Book

- Require Authentication: true
- Require proper authorization: User must be admin
- Request
  - Method: DELETE
  - Route path: /api/books/:book_id
  - Body: none
- Successful Response
  - Status Code: 200
  - Headers:
    - Content-Type: application/json
  - Body:

        ```json
            {
                "message": "Successfully deleted"
            }
        ```
- Error response: Couldn't find a Book with the specified ID
  - Status Code: 404
  - Headers:
    - Content-Type: application/json
  - Body:

        ```json
            {
                "message": "Book couldn't be found"
            }
        ```

## Reviews

### Create a Review for a Book based on the Book's id

Create and return a new review for a restuarant specified by id.

- Require Authentication: true
- Request
  - Method: POST
  - Route path: /api/books/:book_id/reviews
  - Headers:
    - Content-Type: application/json
  - Body:

        ```json
            {
                "review_text": "This is a wonderful book!",
                "stars": 5
            }
        ```
- Successful Response
  - Status Code: 201
  - Headers:
    - Content-Type: application/json
  - Body:

        ```json
            {
                "id": 1,
                "user_id": 1,
                "book_id": 1,
                "review_text": "This is a wonderful book!",
                "stars": 5,
                "created_at": "2025-01-10 20:39:36",
                "updated_at": "2025-01-10 20:39:36"
            }
        ```
- Error response: Body validation errors
  - Status Code: 400
  - Headers:
    - Content-Type: application/json
  - Body:

        ```json
            {
                "message": "Bad Request",
                "errors": {
                    "review_text": "Review text is required",
                    "stars": "Stars must be an integer from 1 to 5"
                }
            }
        ```
- Error response: Couldn't find a Book with the specified ID
  - Status Code: 404
  - Headers:
    - Content-Type: application/json
  - Body:

        ```json
            {
                "message": "Book couldn't be found"
            }
        ```
- Error response: Review from the current user already exists for the Book
  - Status Code: 500
  - Headers:
    - Content-Type: application/json
  - Body:

        ```json
            {
                "message": "User already has a review for this book"
            }
        ```

### Edit a Review

Update and return an existing review

- Require Authentication: true
- Require proper authorization: Review must belong to the current user
- Request
  - Method: PUT
  - Route path: /api/reviews/:review_id
  - Headers:
    - Content-Type: application/json
  - Body:

        ```json
            {
                "review": "This book is boring.",
                "stars": 2
            }
        ```
- Successful Response
  - Status Code: 200
  - Headers:
    - Content-Type: application/json
  - Body:

        ```json
            {
                "id": 1,
                "user_id": 1,
                "book_id": 1,
                "review_text": "This book is boring.",
                "stars": 2,
                "created_at": "2025-01-10 20:39:36",
                "updated_at": "2025-01-12 20:20:20"
            }
        ```
- Error response: Body validation errors
  - Status Code: 400
  - Headers:
    - Content-Type: application/json
  - Body:

        ```json
            {
                "message": "Bad Request",
                "errors": {
                    "review_text": "Review text is required",
                    "stars": "Stars must be an integer from 1 to 5"
                }
            }
        ```
- Error response: Couldn't find a Review with the specified ID
  - Status Code: 404
  - Headers:
    - Content-Type: application/json
  - Body:

        ```json
            {
                "message": "Review couldn't be found"
            }
        ```

### Delete a Review

Delete an existing review.

- Require Authentication: true
- Require proper authorization: Review must belong to the current user
- Request
  - Method: DELETE
  - Route path: /api/reviews/:review_id
  - Body: none
- Successful Response
  - Status Code: 200
  - Headers:
    - Content-Type: application/json
  - Body:

        ```json
            {
                "message": "Successfully deleted"
            }
        ```
- Error response: Couldn't find a Review with the specified ID
  - Status Code: 404
  - Headers:
    - Content-Type: application/json
  - Body:

        ```json
            {
                "message": "Review couldn't be found"
            }
        ```

## Borrowing Transactions

### Get all borrowing transactions.

Return all the borrowing transactions.

- Require Authentication: true
- Require proper authorization: User must be admin
- Request
  - Method: GET
  - Route path: /api/borrowing_transactions
  - Body: none
- Successful Response
  - Status Code: 200
  - Headers:
    - Content-Type: application/json
  - Body:

        ```json
            {
                "id": 1,
                "user_id": 1,
                "book_id": 2,
                "borrow_date": "2025-01-10",
                "due_date": "2025-01-24",
                "return_date": null,
                "status": "ONTIME"
            },
            {
                "id": 2,
                "user_id": 1,
                "book_id": 1,
                "borrow_date": "2025-01-01",
                "due_date": "2025-01-05",
                "return_date": null,
                "status": "OVERDUE"
            }
        ```

### Get all of the Current User's Borrowing Transactions

Return all the borrowing transactions that the current user has made.

- Require Authentication: true
- Request
  - Method: GET
  - Route path: /api/borrowing_transactions/current
  - Body: none
- Successful Response
  - Status Code: 200
  - Headers:
    - Content-Type: application/json
  - Body:

        ```json
            {
                "Booking_Transactions": [
                    {
                        "id": 1,
                        "user_id": 1,
                        "book_id": 2,
                        "borrow_date": "2025-01-10",
                        "due_date": "2025-01-24",
                        "return_date": null,
                        "status": "ONTIME"
                    },
                    {
                        "id": 2,
                        "user_id": 1,
                        "book_id": 1,
                        "borrow_date": "2025-01-01",
                        "due_date": "2025-01-05",
                        "return_date": null,
                        "status": "OVERDUE"
                    }
                ]
            }
        ```

### Create a Booking Transaction based on the Book's ID

Create and return a new booking transaction from a book specified by ID.

- Require Authentication: true
- Request
  - Method: POST
  - Route path: /api/books/:book_id/booking_transactions
  - Headers:
    - Content-Type: application/json
  - Body:

        ```json
            {
                "borrow_date": "2025-01-15"
            }
        ```
- Successful Response
  - Status Code: 201
  - Headers:
    - Content-Type: application/json
  - Body:

        ```json
            {
                "id": 1,
                "user_id": 1,
                "book_id": 2,
                "borrow_date": "2025-01-15",
                "due_date": "2025-01-29",
                "return_date": null,
                "status": "ONTIME"
            }
        ```
- Error response: Body validation errors
  - Status Code: 400
  - Headers:
    - Content-Type: application/json
  - Body:

        ```json
            {
                "message": "Bad Request",
                "errors": {
                    "borrow_date": "Date is required"
                }
            }
        ```
- Error response: Couldn't find a Book with the specified ID
  - Status Code: 404
  - Headers:
    - Content-Type: application/json
  - Body:

        ```json
            {
                "message": "Book couldn't be found"
            }
        ```
- Error response: User limit
  - Status Code: 403
  - Headers:
    - Content-Type: application/json
  - Body:

        ```json
            {
                "message": "User has too many unreturned books",
                "errors": {
                    "tier": "Please upgrade your membership or return books you are currently borrowing"
                }
            }
        ```

### Edit a Booking Transaction

Update and return an existing reservation.

- Require Authentication: true
- Require proper authorization: User must be admin
- Request
  - Method: PUT
  - Route path: /api/booking_transactions/:booking_transaction_id
  - Headers:
    - Content-Type:
    - application/json
  - Body:

        ```json
            {
                "user_id": 1,
                "book_id": 2,
                "borrow_date": "2025-01-15",
                "due_date": "2025-01-29",
                "return_date": null,
                "status": "ONTIME"
            }
        ```
- Successful Response
  - Status Code: 200
  - Headers:
    - Content-Type: application/json
  - Body:

        ```json
            {
                "id": 1,
                "user_id": 1,
                "book_id": 2,
                "borrow_date": "2025-01-15",
                "due_date": "2025-01-29",
                "return_date": null,
                "status": "ONTIME"
            }
        ```
- Error response: Body validation errors
  - Status Code: 400
  - Headers:
    - Content-Type: application/json
  - Body:

        ```json
            {
                "message": "Bad Request",
                "errors": {
                    "user_id": "User is required",
                    "book_id": "Book is required",
                    "borrow_date": "Date is required",
                    "due_date": "Date is required",
                    "status": "Status is required"
                }
            }
        ```
- Error response: Couldn't find a Booking Transaction with the specified ID
  - Status Code: 404
  - Headers:
    - Content-Type: application/json
  - Body:

        ```json
            {
                "message": "Booking Transaction couldn't be found"
            }
        ```

### Delete a Booking Transaction

Delete an existing booking transaction

- Require Authentication: true
- Require proper authorization: User must be admin
- Request
  - Method: DELETE
  - Route path: /api/booking_transactions/:booking_transaction_id
  - Body: none
- Successful Response
  - Status Code: 200
  - Headers:
    - Content-Type: application/json
  - Body:

        ```json
            {
                "message": "Successfully deleted"
            }
        ```
- Error response: Couldn't find a booking transaction with the specified ID
  - Status Code: 404
  - Headers:
    - Content-Type: application/json
  - Body:

        ```json
            {
                "message": "Booking transaction couldn't be found"
            }
        ```

## Avatars

### Get all Avatars

Return all the Avatars available for users.

- Require Authentication: true
- Request
  - Method: GET
  - Route path: /api/avatars
  - Body: none
- Successful Response
  - Status Code: 200
  - Headers:
    - Content-Type: application/json
  - Body:

        ```json
            {
                "Avatars": [
                    {
                        "id": 1,
                        "avatar_image": "some.url",
                        "description": "Some description of the avatar"
                    },
                    {
                        "id": 2,
                        "avatar_image": "some.url",
                        "description": "Some description of the avatar"
                    },
                    {
                        "id": 3,
                        "avatar_image": "some.url",
                        "description": "Some description of the avatar"
                    },
                    {
                        "id": 4,
                        "avatar_image": "some.url",
                        "description": "Some description of the avatar"
                    }
                ]
            }
        ```

### Add Query Filters to Get All Books

Return Books filtered by query parameters.

- Require Authentication: false
- Request
  - Method: GET
  - Route path: /api/books
  - Query Parameters
    - page: integer, minimum: 1, default: 1
    - size: integer, minimum: 1, maximum: 10, default: 10
    - author: string
    - genre: string
    - published_year: integer
  - Body: none
- Successful Response
  - Status Code: 200
  - Headers:
    - Content-Type: application/json
  - Body:

        ```json
            {
                "Books": [
                    {
                        "id": 1,
                        "title": "The Great Gatsby",
                        "author": "F. Scott Fitzgerald",
                        "description": "A novel about the American dream, love, and tragedy.",
                        "genre": "Fiction",
                        "cover_image": "https://example.com/images/great-gatsby.jpg",
                        "total_copies": 10,
                        "available_copies": 4,
                        "published_year": 1925,
                        "created_at": "2025-01-01T12:00:00Z",
                        "updated_at": "2025-01-06T15:00:00Z"
                    },
                    {
                        "id": 2,
                        "title": "To Kill a Mockingbird",
                        "author": "Harper Lee",
                        "description": "A story of racial injustice and moral growth in the Deep South.",
                        "genre": "Fiction",
                        "cover_image": "https://example.com/images/to-kill-a-mockingbird.jpg",
                        "total_copies": 15,
                        "available_copies": 9,
                        "published_year": 1960,
                        "created_at": "2025-01-02T14:00:00Z",
                        "updated_at": "2025-01-05T10:00:00Z"
                    },
                    {
                        "id": 3,
                        "title": "Sapiens: A Brief History of Humankind",
                        "author": "Yuval Noah Harari",
                        "description": "A deep dive into the history and evolution of humanity.",
                        "genre": "Non-Fiction",
                        "cover_image": "https://example.com/images/sapiens.jpg",
                        "total_copies": 8,
                        "available_copies": 2,
                        "published_year": 2011,
                        "created_at": "2025-01-03T11:30:00Z",
                        "updated_at": "2025-01-06T09:45:00Z"
                    }
                ],
                "page": 2,
                "size": 10
            }
        ```
- Error response: Query parameters validation errors
  - Status Code: 400
  - Headers:
    - Content-Type: application/json
  - Body:

        ```json
            {
                "message": "Bad Request",
                "errors": {
                    "page": "Page must be greater than or equal to 1",
                    "size": "Size must be between 1 and 10",
                }
            }
        ```
    
