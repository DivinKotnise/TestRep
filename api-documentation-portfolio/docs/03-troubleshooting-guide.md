# Developer Troubleshooting Guide

| Version | Last Updated |
|---------|--------------|
| 1.0 | July 2026 |

**Audience:** Developers integrating with the Project Services API

**Estimated reading time:** 10 minutes

---

## Table of Contents

- [Overview](#overview)
- [Authentication Issues](#authentication-issues)
  - [401 Unauthorized](#401-unauthorized)
  - [403 Forbidden](#403-forbidden)
- [Request Validation Errors](#request-validation-errors)
  - [400 Bad Request](#400-bad-request)
- [Resource Errors](#resource-errors)
  - [404 Not Found](#404-not-found)
- [Rate Limiting](#rate-limiting)
  - [429 Too Many Requests](#429-too-many-requests)
- [Server Errors](#server-errors)
  - [500 Internal Server Error](#500-internal-server-error)
- [Debugging Checklist](#debugging-checklist)
- [Best Practices](#best-practices)
- [When to Contact Support](#when-to-contact-support)

---

## Overview

This guide helps developers diagnose and resolve common issues encountered while integrating with the Project Services API. Each troubleshooting topic includes the symptoms, possible causes, recommended resolution, and verification steps.

---

# Authentication Issues

## 401 Unauthorized

### Symptoms

- API request returns **401 Unauthorized**
- Request is rejected before processing

### Possible Causes

- Missing API key
- Invalid API key
- Expired API key
- Incorrect Authorization header format

### Resolution

- Verify that the `Authorization` header is included.
- Confirm the API key is valid.
- Ensure the header uses the Bearer authentication scheme.

Example:

```http
Authorization: Bearer YOUR_API_KEY
```

### Verify

Retry the request. A successful request should return **200 OK** or **201 Created**.

---

## 403 Forbidden

### Symptoms

The request is authenticated but access is denied.

### Possible Causes

- Insufficient API permissions
- Attempting to access a restricted resource

### Resolution

- Verify that the API key has the required permissions.
- Confirm your account has access to the requested resource.

---

# Request Validation Errors

## 400 Bad Request

### Symptoms

The API rejects the request immediately.

### Possible Causes

- Missing required fields
- Invalid JSON syntax
- Incorrect data types

### Resolution

Validate the request body before sending.

Incorrect

```json
{
  "name":
}
```

Correct

```json
{
  "name":"Office Renovation"
}
```

### Verify

Validate the JSON and resend the request.

---

# Resource Errors

## 404 Not Found

### Symptoms

The requested project cannot be found.

### Possible Causes

- Incorrect project ID
- Resource has already been deleted
- Incorrect endpoint URL

### Resolution

- Verify the project identifier.
- Check the endpoint URL.
- Confirm the project exists.

---

# Rate Limiting

## 429 Too Many Requests

### Symptoms

API requests begin failing after repeated calls.

### Possible Causes

The application exceeded the allowed request rate.

### Resolution

- Read the `Retry-After` response header.
- Wait before retrying.
- Implement exponential backoff.
- Avoid sending unnecessary duplicate requests.

### Best Practice

Cache frequently requested data whenever possible.

---

# Server Errors

## 500 Internal Server Error

### Symptoms

The server returns an unexpected error.

### Possible Causes

- Temporary server issue
- Unexpected backend failure

### Resolution

- Retry the request after a short delay.
- Record the request ID.
- Contact support if the problem continues.

---

# Debugging Checklist

Before contacting support, verify the following:

- API key is valid
- Authorization header is present
- Endpoint URL is correct
- HTTP method is correct
- JSON payload is valid
- Required fields are included
- Resource identifier exists
- Network connectivity is available
- Rate limits have not been exceeded

---

# Best Practices

Follow these recommendations to reduce integration issues:

- Store API keys securely.
- Validate input before sending requests.
- Handle HTTP status codes appropriately.
- Log request IDs for troubleshooting.
- Implement retry logic for transient failures.
- Respect API rate limits.

---

# When to Contact Support

Contact support if:

- Authentication continues to fail after verifying credentials.
- A server error persists after multiple retries.
- API responses differ from the documented behavior.
- You encounter unexpected errors that cannot be reproduced consistently.

When reporting an issue, include:

- Request ID
- Timestamp
- Endpoint
- HTTP method
- Status code
- Error message