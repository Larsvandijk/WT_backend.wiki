# Endpoints
An overview of all endpoints for the backend describing:
* The action performed by calling this endpoint.
* The input it expects from the front-end.
* The response it sends to the front-end.

Every response is in the form of a responseDto containing:
* success: boolean. Represents whether the request was a success.
* data: Object. Contains the information returned by the back-end if the request was successful.
* errors: List<String>. A list containing the errors if the request was a failure.
* validationMessage: String. A string message further explaining what happened in the backend.

For each endpoint the form in which the data is send on a successful request is denoted.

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

No data is send back to the front-end only whether the request was successful or not.


## BookCopy

## User


