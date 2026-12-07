# MarketLink API Documentation 

## Introduction 

MarketLink is a platform designed to connect retailers and wholesalers, allowing retailers to compare product prices, place orders and arrange deliveries. 

This document provides technical information about the MarketLink Backend API, including its endpoints, request formats, authentication requirements and API usage.

The API follows the REST architectural style and uses JSON for data exchange between the frontend and backend applications.

**API Version:** v1

**Base URL (Local Development):** `http://localhost:5000`

**API Version Prefix:** `/api/v1`

## Backend Technology Stack 

The MarketLink backend is built using the following technologies:

| Technology | purpose |
|---|---|
| Node.js | JavaScript runtime environment for running the backend. |
| Express.js | Framework used to build the backend API. |
| MongoDB | Database used for storing application data. |
| Mongoose | Tool used to interact with MongoDB. |

## Base URL 

The base URL is the main address used to access the MarketLink Backend API.

**Local Development Base URL:** 

`/api/v1`

All versioned API endpoints use the `/api/v1` prefix. 

**Note:** The deployed API base URL has not yet been confirmed.

## API Endpoints 

API endpoints are specific routes through which applications interact with the backend.

MarketLink currently has the following initial endpoints:

### Welcome Endpoints 

**Endpoints:** `GET /`

**Description:** Returns a welcome message for the MarketLink API.

**Authentication:** Not required.

**Request Body:** None. 

**Expected Response Status:** `200 OK`

**Example Response:** 

```json
{
  "success": true,
  "message": "Welcome to MarketLink API"
}
```

### Health Check Endpoint 

**EndPoint:** `GET /api/v1/health`

**Description:** Check whether the MsrketLink backend HTTP service is responding.

**Authentication:** Not required.

**Request Body:** None.

**Expected Response Status:** `200 OK`

**Example Response:**

```json
{
  "success": true,
  "message": "MarketLink backend is running"
}
```

## Authentication 

Authentication is the process of verifying the identity of users before granting them access to certain features of an application.

The MarketLink backend authentication module is currently in development.

### Planned Authentication Features 

The following authentication features are planned for MarketLink:

- **User Registration:** Users will be able to register using their email address or phone number.
- **User Verification:** A verification process will be implemented to confirm user details.
- **PIN-Based Login:** Users will be able to log in using a PIN.
- **JWT Authentication:** JSON Web Tokens (JWT) will be used for user authentication.
- **Role-Based Access:** Access to certain features will depend on the user's assigned role.
- **Input Validation:** User inputs will be checked to ensure they meet the required format.
- **Secure Credential Hashing:** User credentials will be securely hashed to protect sensitive information.

- ### Authentication Status 


The authentication module is still under development. Exact endpoint routes, request and response formats, error responses and verification procedures have not yet been finalised.

This section will be updated when the backend authentication module is completed and tested.

## Request and Response Examples

This section provides examples of API requests and their corresponding responses.

### Welcome Endpoint

**HTTP Method:** GET

**Endpoint:** `/`

**Request:**

```http
GET / HTTP/1.1
Host: localhost:5000
```

**Response:**

```json
{
  "success": true,
  "message": "Welcome to MarketLink API"
}
```

### Health Check Endpoint

**HTTP Method:** GET

**Endpoint:** `/api/v1/health`

**Request:**

```http
GET /api/v1/health HTTP/1.1
Host: localhost:5000
```

**Response:**

```json
{
  "success": true,
  "message": "MarketLink backend is running"
}
```

Both endpoints do not require authentication or a request body.

## HTTP Status Codes

HTTP status codes indicate the result of a request sent to the MarketLink Backend API.

The following HTTP status code has been confirmed for the initial API endpoints:

| Status Code | Meaning | Description |
|---|---|---|
| 200 OK | Success | Indicates that the request was successfully processed. |

### Status Code Usage

- **200 OK:** Returned when the welcome endpoint or health check endpoint responds successfully.

Additional status codes will be documented as more API endpoints are implemented and tested.

## Error Handling 
