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

The MarketLink API uses the following Base URL for local development:

`http://localhost:5000/api/v1`

All API requests should use this Base URL followed by the relevant endpoint path.

**Example:**

`POST http://localhost:5000/api/v1/auth/login`

The `/api/v1` prefix identifies the current version of the API.

| Environment | Base URL |
|---|---|
| Local Development | `http://localhost:5000/api/v1` |
| Production | To be confirmed after deployment |

## API Endpoints

API endpoints are specific routes through which applications interact with the backend.

MarketLink provides the following API endpoints:

### Welcome Endpoint

**Endpoint:** `GET /`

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

**Description:** Check whether the MarketLink backend HTTP service is responding.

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

### Authentication Endpoints

The following endpoints handle user registration, verification, login, and account access.

| HTTP Method | Endpoint | Description | Authentication Required |
|---|---|---|---|
| POST | `/auth/request-otp` | Requests an OTP for user verification. | No |
| POST | `/auth/resend-otp` | Requests another OTP. | No |
| POST | `/auth/verify-otp` | Verifies the OTP submitted by the user. | No |
| POST | `/auth/register` | Creates a new user account after OTP verification. | Registration Token |
| POST | `/auth/login` | Authenticates a user using their email or phone number and PIN. | No |
| GET | `/auth/me` | Retrieves information about the authenticated user. | Access Token |
| POST | `/auth/switch-role` | Allows an authenticated user to switch between their assigned roles. | Access Token |

**Note:** All endpoints should be combined with the MarketLink Base URL when making API requests.

**Example:**

`POST http://localhost:5000/api/v1/auth/login`

## Authentication

Authentication is the process of verifying the identity of users before granting them access to certain features of an application.

MarketLink uses token-based authentication to verify users and protect API endpoints.

### Authentication Features

The MarketLink authentication module includes the following features:

- **User Registration:** Users can register using their email address or phone number.
- **User Verification:** Users verify their email address or phone number through a One-Time Password (OTP).
- **PIN-Based Login:** Registered users can log in using their PIN.
- **JWT Authentication:** JSON Web Tokens (JWT) are used to authenticate users and control access to protected endpoints.
- **Role-Based Access:** Access to certain features depends on the user's assigned role.
- **Input Validation:** User inputs are validated to ensure they meet the required format.
- **Secure Credential Hashing:** PINs and OTPs are hashed to protect sensitive information.

### Token Types

MarketLink uses two types of tokens:

**1. Registration Token**

A registration token is issued after successful OTP verification. It is required to complete account registration and is valid for 10 minutes.

**2. Access Token**

An access token is issued after successful login. It is required to access protected API endpoints and is valid for one hour.

### Authorization Header

Requests to protected endpoints must include an access token in the authorization header using the Bearer authentication scheme.

**Example:**

`Authorization: Bearer <your_access_token>`

Account registration requires a registration token instead of an access token.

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

### HTTP Status Codes

HTTP status codes are responses returned by the server to indicate the outcome of an API request.

MarketLink uses the following HTTP status codes:

| Status Code | Name | Description |
|---|---|---|
| 200 | OK | The request was successful. |
| 201 | Created | The request was successful, and a new resource was created. |
| 400 | Bad Request | The request contains invalid or incomplete information. |
| 401 | Unauthorized | Authentication is required or the provided credentials or token are invalid. |
| 403 | Forbidden | The user does not have permission to access the requested resource. |
| 409 | Conflict | The request conflicts with an existing resource or account state. |
| 429 | Too Many Requests | The user has exceeded the allowed number of requests or attempts. |
| 500 | Internal Server Error | An unexpected error occurred on the server. |

**Note:** The API returns these status codes to help developers understand the outcome of their requests and identify errors.

## Error Handling

Error handling describes how the MarketLink API identifies and communicates problems that occur when processing requests.

When an API request fails, the server returns an appropriate HTTP status code and an error message to help developers understand the problem.

### Common API Errors

| HTTP Status Code | Error | Description |
|---|---|---|
| 400 | Bad Request | The request contains invalid or incomplete information. |
| 401 | Unauthorized | The user has provided invalid credentials or an invalid authentication token. |
| 403 | Forbidden | The user does not have permission to perform the requested action. |
| 409 | Conflict | The request conflicts with an existing account or resource. |
| 429 | Too Many Requests | The user has exceeded the allowed request or attempt limit. |
| 500 | Internal Server Error | An unexpected error occurred while processing the request. |

### Error Response

The API returns an error response when a request cannot be processed successfully.

**Note:** The exact error response format and messages depend on the backend implementation.
