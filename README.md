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
- Successful scenarios
- Negative scenarios
- Response time

## Test Execution

The complete Swagger Petstore Postman collection was executed using the Postman Collection Runner.

### Test Execution Results

| Metric | Result |
|---|---:|
| Total Tests | 130 |
| Passed | 98 |
| Failed | 32 |
| Skipped | 0 |
| Errors | 0 |
| Average Response Time | 739 ms |
| Execution Duration | 19.24 seconds |

### Test Result Summary

The collection execution produced:


- 130 total test assertions
- 98 passed tests
- 32 failed tests
- 0 skipped tests
- 0 execution errors

The failed tests were reviewed to determine whether they were caused by API behavior, test data, unavailable resources, or incorrect test assertions.

Some failures were related to resources that were no longer available, such as previously created Pet, Order, and User records returning `404 Not Found`.

Confirmed API defects were documented separately as GitHub Issues.

## Bugs Identified

During testing, three API issues were identified and documented in GitHub Issues.

| Bug | Title | Severity | Priority | Status |
|---|---|---|---|---|
| Bug #1 | Login API returns 200 OK for invalid credentials | High | High | Open |
| Bug #2 | Find Pets by Status returns 200 OK for invalid status | Medium | Medium | Open |
| Bug #3 | Login API uses GET method instead of POST | High | High | Open |

### Bug #1 – Login API Returns 200 OK for Invalid Credentials

The Login API accepts an invalid username and password combination and returns `200 OK` with a successful login session response instead of rejecting the authentication attempt.

**Expected:** Invalid credentials should be rejected with an appropriate error response.

**Actual:** The API returns `200 OK` and a login session message.

Full reproduction steps, evidence, expected result, and actual result are documented in GitHub Issue #1.

### Bug #2 – Find Pets by Status Returns 200 OK for Invalid Status

The Find Pets by Status API accepts an invalid status value and returns `200 OK` with an empty array instead of rejecting the invalid parameter.

**Expected:** The API should validate the status value and return an appropriate error response for invalid values.

**Actual:** The API returns `200 OK` with an empty array.

Full reproduction steps, evidence, expected result, and actual result are documented in GitHub Issue #2.

### Bug #3 – Login API Uses GET Method Instead of POST

The Login API is configured to use the `GET` method instead of the expected `POST` method for submitting authentication credentials.

**Expected:** The Login API should support `POST` for authentication requests.

**Actual:** `POST /user/login` returns `404 Not Found`, while `GET /user/login` returns `200 OK`.

Full reproduction steps, evidence, expected result, and actual result are documented in GitHub Issue #3.

## Repository Contents

This repository contains:

- Postman API test collection
- Automated API test scripts
- Test assertions
- API test execution results
- Documentation of identified API defects

## Test Approach

The following approach was used during testing:

1. Imported the Swagger Petstore API collection into Postman.
2. Reviewed the available Pet, Store, and User endpoints.
3. Executed positive and negative test scenarios.
4. Added assertions for response status codes.
5. Validated response body and required fields.
6. Validated response values.
7. Validated response format.
8. Validated response time.
9. Executed the complete collection using the Postman Collection Runner.
10. Reviewed failed test results.
11. Investigated unexpected API behavior.
12. Documented confirmed defects as GitHub Issues.

## Conclusion

The Swagger Petstore API was tested across the Pet, Store, and User modules using Postman.

A total of 130 automated test assertions were executed, with 98 passing and 32 failing.

The failed tests were reviewed and the confirmed API defects were documented separately in GitHub Issues.

This project demonstrates API functional testing, negative testing, response validation, assertion writing, test automation using Postman, test execution using the Collection Runner, and defect reporting using GitHub.
