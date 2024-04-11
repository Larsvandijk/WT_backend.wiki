# Endpoints
An overview of all endpoints for the backend describing:
* The action performed by calling this endpoint.
* The input it expects from the front-end.
* The response it sends to the front-end.

## Book

### book/create
This endpoint expects a Post-request.
Calling this endpoint creates a book in the database with the information send along with the request.

It expects an object with the following properties:
* title: String
* description: String
* publishingDate: LocalDate
* imageLink: String
* isbn: String
* authors: List<String>

The response is in the form of a responseDto

## BookCopy

## User
