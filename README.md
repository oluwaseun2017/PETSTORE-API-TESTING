# PETSTORE API TESTING

## Project Overview

This project focuses on API testing of the Swagger Petstore API using Postman.

The objective is to validate the functionality, response status codes, response body, response time, and behavior of the available API endpoints.

## API Under Test

Swagger Petstore API

https://petstore.swagger.io/

## Tools Used

- Postman
- GitHub
- Swagger Petstore API

## Testing Scope

The following API modules were tested:

### Pet
- Add a new pet
- Update an existing pet
- Find pets by status
- Find pets by tags
- Get pet by ID
- Update pet with form data
- Delete pet
- Upload pet image

### Store
- Get store inventory
- Place an order
- Get order by ID
- Delete an order

### User
- Create user
- Create users with list
- Create users with array
- Get user by username
- Update user
- Delete user
- Login
- Logout

## Test Validation

The following validations were performed:

- HTTP status code
- Response format
- Response body
- Required response fields
- Response values
- Successful and negative scenarios
- Response time

## Bugs Identified

### Bug 1: Login API accepts invalid credentials

The Login API accepts an invalid username/password combination and returns HTTP `200 OK` instead of an appropriate error response.

Description

The Login API incorrectly authenticates users when invalid username/password credentials are supplied. Instead of rejecting the authentication attempt with an appropriate error response, the API returns HTTP 200 OK and a successful login message containing a session ID.

This indicates that invalid credentials may be accepted as valid.

Preconditions
Swagger Petstore API is accessible.
Login endpoint is available.
Use a username/password combination that does not belong to an existing user.

Steps to Reproduce

Open the Swagger Petstore collection in Postman.
Navigate to User → Login.
Select Invalid username/password supplied.
Enter an invalid username, for example:
Username: InvalidUser123456
Password: WrongPassword999
Send the request.
Observe the HTTP response and response body.

**Expected Result:**
The API should reject invalid credentials and return an appropriate error status, such as `400 Bad Request`, with an error message indicating invalid credentials.

**Actual Result:**
The API returns:

```json
{
  "code": 200,
  "type": "unknown",
  "message": "logged in user session:1786140518418"
}

The API therefore reports a successful login session despite invalid credentials.

SCREENSHOT/EVIDENCE
<img width="1698" height="982" alt="image" src="https://github.com/user-attachments/assets/564fdffc-2a9b-4aaa-9069-c8311c10d071" />

## Bugs Identified

### Bug 2: Find Pets by Status Returns 200 OK for Invalid Status

Bug Title

Find Pets by Status API returns 200 OK instead of an error when an invalid status value is provided

Module

Pet API – Find Pets by Status
Endpoint

GET /pet/findByStatus

Severity
Medium

Priority
Medium

Bug Type
API Validation / Functional

Environment
API: Swagger Petstore
Tool: Postman
Endpoint: /pet/findByStatus
HTTP Method: GET
Test Scenario: Invalid status value

Description

The Find Pets by Status API does not properly validate the status query parameter.
When an invalid status value such as wisdom is provided, the API returns a successful 200 OK response with an empty response body/array.
According to the API specification, the status parameter is expected to accept predefined values such as:

Steps to Reproduce
1.Open Postman.
2.Navigate to the Find Pets by Status endpoint.
3.Select the GET HTTP method.
4.Use the following endpoint:
GET /pet/findByStatus
5.Add the status query parameter.
6.Enter an invalid status value, for example:
status=wisdom
7.Send the request.
8.Observe the HTTP status code and response body.

Test Request
GET {{baseUrl}}/pet/findByStatus?status=wisdom

Query Parameter
Parameter  	  Value	             Validity
status	      wisdom	        ❌ Invalid

ACTUAL RESULT
The API Return
200 OK
with an empty response array:
JSON []
As shown in the Postman response, the request is treated as successful even though an invalid status value was supplied.

EXPECTED RESULT
The API should validate the status query parameter against the allowed values.
When an invalid value such as wisdom is provided, the API should reject the request and return an appropriate error response, for example:

400 Bad Request
with a meaningful error message such as:
{
  "message": "Invalid status value. Allowed values are: available, pending, sold."
}
SCREENSHOT / EVIDENCE
<img width="1280" height="682" alt="image" src="https://github.com/user-attachments/assets/9b185e75-37d5-4607-90ba-d4f035696a21" />


## Bugs Identified

### Bug 3: Login API Uses GET Method Instead of POST

Bug Title
Login API endpoint is incorrectly configured/documented as GET instead of POST request

Severity
High

Priority
High

Environment
API: Petstore Swagger API
Tool: Postman
Endpoint: /user/login
Request Methods Tested: GET and POST

Description

The Login API endpoint is currently documented and implemented to accept a GET request. However,
a login operation should use a POST request because authentication credentials such as username and password are submitted to the server.
When the /user/login endpoint is called using a POST request in Postman, the API returns a 404 Not Found response,
indicating that the POST method is not supported for the endpoint.
However, when the same endpoint is changed to a GET request, the API returns a 200 OK response.
This indicates that the API is configured to handle login through a GET request instead of the expected POST request.

Preconditions
Access to the Petstore API documentation.
Postman is installed and available.
Valid login credentials are available.

Steps to Reproduce
Open the Petstore Swagger API documentation.
Navigate to the User section.
Locate the Login user endpoint.
Observe that the endpoint is documented with the GET HTTP method.
Open Postman.
Configure a request to the Login endpoint.
Select POST as the HTTP method.
Provide the required login parameters, such as username and password.
Send the request.
Observe the response.
Change the HTTP method from POST to GET.
Send the request again.
Compare both responses.

Actual Result
POST /user/login returns 404 Not Found.
GET /user/login returns 200 OK.
The API therefore does not support login through the POST method.

Expected Result

The Login API should support a POST request for submitting authentication credentials.
A successful POST request with valid credentials should return 200 OK and the appropriate authentication response.
The API documentation should also correctly reflect the supported HTTP method.

Expected API Behavior
Request:
POST /user/login
Example request body:
{
  "username": "testuser",
  "password": "password123"
}
Expected response:
200 OK
The response should contain the appropriate login/authentication information as defined by the API specification.

Actual API Behavior
Using POST:
POST /user/login
Response:
404 Not Found
Using GET:
GET /user/login
Response:
200 OK














