# Developer Quick Start Guide

| Version | API Version | Last Updated |
|---------|-------------|--------------|
| 1.0 | v1 | July 2026 |

**Estimated completion time:** 10 minutes


**Audience:** Developers integrating with the Project Services API.

## Table of Contents

- Overview
- Prerequisites
- Step 1: Generate an API Key
- Step 2: Authenticate Your Requests
- Step 3: Make Your First API Request
- Step 4: Understand the Response
- Common Errors
- Next Steps

## Overview

The Project Services API enables developers to securely integrate project management capabilities into their applications. Using standard REST endpoints and JSON payloads, you can create, retrieve, update, and manage project resources programmatically.

This guide walks you through the basic steps required to authenticate, make your first API request, and understand the API response. By the end of this guide, you will have a working API request and be ready to explore additional endpoints.

## Prerequisites

Before you begin, ensure you have:

- A Project Services API account
- An API key with access to the Project Services API
- A REST client such as cURL or Postman
- Basic knowledge of HTTP requests and JSON

## Step 1: Generate an API Key

Before making API requests, generate an API key to authenticate your application.

1. Sign in to your Project Services API account.
2. Navigate to the **Developer Settings** page.
3. Create a new API key.
4. Copy the generated key and store it securely.

> **Important**
>
> Treat your API key like a password. Do not embed it directly in source code or commit it to a public repository.

## Step 2: Authenticate Your Requests

Include the API key in the `Authorization` header of every request using the Bearer authentication scheme.

### Example Request Header

```http
Authorization: Bearer YOUR_API_KEY
Content-Type: application/json
```

If the API key is missing or invalid, the server returns a **401 Unauthorized** response.

## Step 3: Make Your First API Request

Create a new project by sending a `POST` request to the `/projects` endpoint.

## API Request Flow

```mermaid
sequenceDiagram
    participant Developer
    participant Application
    participant Project Services API

    Developer->>Application: Submit project details
    Application->>Project Services API: POST /projects
    Project Services API-->>Application: 201 Created
    Application-->>Developer: Project created successfully
```

### Example Request

```bash
curl --request POST https://api.projectservices.com/v1/projects \
  --header "Authorization: Bearer YOUR_API_KEY" \
  --header "Content-Type: application/json" \
  --data '{
    "name": "Office Renovation",
    "owner": "john.doe@example.com",
    "status": "Active"
}'
```

## Step 4: Understand the Response

If the request is successful, the API returns an HTTP `201 Created` status code along with the details of the newly created project.

### Example Response

```json
{
  "id": "prj_10245",
  "name": "Office Renovation",
  "owner": "john.doe@example.com",
  "status": "Active",
  "createdAt": "2026-07-08T09:30:15Z"
}
```

### Response Fields

| Field | Description |
|--------|-------------|
| `id` | Unique identifier assigned to the project. |
| `name` | Name of the project. |
| `owner` | Email address of the project owner. |
| `status` | Current project status. |
| `createdAt` | Timestamp indicating when the project was created. |

A successful response confirms that the project has been created and is available for subsequent API operations.

## Common Errors

The following table lists common errors you may encounter while making API requests.

| HTTP Status | Possible Cause | Resolution |
|-------------|----------------|------------|
| 400 Bad Request | Invalid or missing request parameters | Verify the request body matches the API specification. |
| 401 Unauthorized | Missing or invalid API key | Check that the `Authorization` header contains a valid Bearer token. |
| 403 Forbidden | Insufficient permissions | Ensure your API key has the required access scope. |
| 404 Not Found | Requested resource does not exist | Verify the endpoint URL and resource identifier. |
| 429 Too Many Requests | Rate limit exceeded | Retry the request after the time specified in the response headers. |
| 500 Internal Server Error | Unexpected server-side error | Retry the request later. If the issue persists, contact support with the request ID. |

## Next Steps

Congratulations! You have successfully authenticated with the Project Services API and created your first project.

To continue exploring the API, you can:

- Retrieve project details using the **Get Project** endpoint.
- Update project information using the **Update Project** endpoint.
- Delete projects when they are no longer required.
- Explore the complete API Reference for available endpoints, request parameters, and response models.
- Review the Troubleshooting Guide for solutions to common development and integration issues.

You are now ready to integrate the Project Services API into your application.