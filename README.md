# The Silent Server (Backend Debugging Assignment)

This API is intentionally broken. Your task is to debug it and complete the authentication flow.

## Setup

1. Install dependencies:
   ```bash
   npm install
   ```

2. Start the server:
   ```bash
   npm start
   ```
   Server runs at: `http://localhost:3000`

## Assignment Objective

The goal is to fix the broken authentication endpoints so that a user can:
1.  **Login** to get a session ID and OTP.
2.  **Verify the OTP** to get a valid session cookie.
3.  **Exchange the Session** for a JWT Access Token.
4.  **Access Protected Routes** using the token.

You will need to use your browser's developer tools, network inspection, and server logs to debug.

---

## Tasks & Verification

### Task 1: Fix Login
**Endpoint:** `POST /auth/login`
The server should generate a session and log an OTP to the console.

**Test Command:**
```bash
curl -X POST http://localhost:3000/auth/login \
  -H "Content-Type: application/json" \
  -d '{"email":"<YOUR_EMAIL@example.com>","password":"password123"}'
```
**Expected Outcome:**
- Server logs the OTP (e.g., `[OTP] Session abc12345 generated`).
- Response contains `loginSessionId`.

### Task 2: Fix OTP Verification
**Endpoint:** `POST /auth/verify-otp`
The server fails to verify the OTP correctly. You need to find out why.
*Hint: Check data types and how cookies are set.*

**Test Command:**
(Replace `<loginSessionId>` and `<otp>` with values from Task 1)
```bash
curl -c cookies.txt -X POST http://localhost:3000/auth/verify-otp \
  -H "Content-Type: application/json" \
  -d '{"loginSessionId":"<loginSessionId>","otp":"<otp_from_logs>"}'
```
**Expected Outcome:**
- `cookies.txt` is created containing a session cookie.
- Response says "OTP verified".

### Task 3: Fix Token Generation
**Endpoint:** `POST /auth/token`
This endpoint is supposed to issue a JWT, but it has a bug in how it reads the session.

**Test Command:**
```bash
# Uses the cookie captured in Task 2
curl -b cookies.txt -X POST http://localhost:3000/auth/token
```
**Expected Outcome:**
- Response contains `{ "access_token": "..." }`.

### Task 4: Fix Protected Route Access
**Endpoint:** `GET /protected`
Ensure the middleware correctly validates the token.

**Test Command:**
```bash
# Replace <jwt> with the token from Task 3
curl -H "Authorization: Bearer <jwt>" http://localhost:3000/protected
```
**Expected Outcome:**
- Response: `{ "message": "Access granted", "user": ... }`

---


## Expected Output

After fixing the bugs, you should be able to run the following sequence successfully:

1.  **Login**: Receive a `loginSessionId` and see an OTP in the server logs.
2.  **Verify OTP**: Receive a session cookie (`session_token`).
3.  **Get Token**: Exchange the session cookie for a JWT (`access_token`).
4.  **Access Protected Route**: Use the JWT to get a 200 OK response with user details and a **unique Success Flag**.

**Important**: You must use **your own email address** when testing the login flow. The success flag is generated based on the email you use.




## Submission

To submit your assignment:

1.  Push your code to a **Public GitHub Repository**.
2.  Add a file named `output.txt` in your repository.
    *   This file must contain the terminal output of all 4 test commands (Login, Verify OTP, Get Token, Access Protected Route).
    *   Ensure the final command's output showing the `success_flag` is clearly visible in this file.
3.  Share the link to your repository.


---

## Debugging Fixes Implemented

During the debugging process, several issues were identified and fixed to make the authentication flow work correctly.

### 1. Logger Middleware Issue

The request logger middleware did not call `next()`, which prevented requests from reaching the route handlers.

**Fix:** Added `next()` at the end of the middleware function.

### 2. OTP Verification Handling

Verified that the OTP comparison works correctly and ensured the session expiration logic functions as expected.

### 3. Token Generation Bug

The `/auth/token` endpoint was incorrectly reading session data.
The fix was to correctly retrieve the session using the `session_token` cookie.

### 4. Authentication Middleware Issue

The authentication middleware validated the JWT but did not call `next()`, which prevented access to the protected route.

**Fix:** Added `next()` after successful JWT verification.

---

## Final Result

After fixing these issues, the authentication flow works correctly:

1. **Login** generates a `loginSessionId` and OTP.
2. **OTP verification** validates the OTP and sets a session cookie.
3. **Token generation** exchanges the session cookie for a JWT access token.
4. **Protected route access** validates the JWT and returns a success response.

The final successful execution, including the **success_flag**, is recorded in the `output.txt` file.

