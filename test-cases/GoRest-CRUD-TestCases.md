# GoRest API – CRUD Test Cases

This document contains detailed test cases for GoRest User API CRUD operations
using Postman.

---

## 🔹 **1. Create User (POST)**
**Endpoint:**  
`POST https://gorest.co.in/public/v2/users`

**Preconditions:**  
- Valid `gorestToken` is available in environment variables.  
- User email must be unique (using {{$timestamp}} ensures uniqueness).

**Test Steps:**  
1. Set method to POST and enter the endpoint.  
2. Add headers:  
   - `Authorization: Bearer {{gorestToken}}`  
   - `Content-Type: application/json`  
   - `Accept: application/json`  
3. Provide valid JSON body with dynamic email.  
4. Send request.

**Expected Result:**  
- Status Code: **201 Created**  
- Response contains:  
  - `id`  
  - `name`  
  - `email`  
  - `status`  
- Save `id` in environment as `userId`.

---

## 🔹 **2. Get User Details (GET)**
**Endpoint:**  
`GET https://gorest.co.in/public/v2/users/{{userId}}`

**Preconditions:**  
- `userId` is saved from POST response.  
- User exists.

**Test Steps:**  
1. Set method to GET and enter the endpoint.  
2. Add header:  
   - `Authorization: Bearer {{gorestToken}}`  
3. Send request.

**Expected Result:**  
- Status Code: **200 OK**  
- Response contains correct user information:  
  - `id` matches saved value  
  - `name`, `email`, `status`, `gender` are correct  

---

## 🔹 **3. Update User (PUT)**
**Endpoint:**  
`PUT https://gorest.co.in/public/v2/users/{{userId}}`

**Preconditions:**  
- `userId` is valid and exists.  
- Valid token available.  
- Updated email must also be unique.

**Test Steps:**  
1. Set method to PUT with the same `userId`.  
2. Add headers:  
   - `Authorization: Bearer {{gorestToken}}`  
   - `Content-Type: application/json`  
   - `Accept: application/json`  
3. Provide updated JSON body.  
4. Send request.

**Expected Result:**  
- Status Code: **200 OK**  
- Response shows updated details:  
  - Updated name  
  - Updated email  
  - Updated status  

---

## 🔹 **4. Delete User (DELETE)**
**Endpoint:**  
`DELETE https://gorest.co.in/public/v2/users/{{userId}}`

**Preconditions:**  
- User exists in GoRest.  
- Valid token available.  

**Test Steps:**  
1. Set method to DELETE and use same userId.  
2. Add header:  
   - `Authorization: Bearer {{gorestToken}}`  
3. Send request.

**Expected Result:**  
- Status Code: **204 No Content**  
- No response body.  
- Remove `userId` from environment.

---

## 🔹 **5. Validate User is Deleted (GET 404)**
**Endpoint:**  
`GET https://gorest.co.in/public/v2/users/{{userId}}`

**Preconditions:**  
- DELETE request successfully executed.  

**Test Steps:**  
1. Send GET request using deleted `userId`.  
2. No authorization required but can still use token.

**Expected Result:**  
- Status Code: **404 Not Found**  
- Response contains message indicating user does not exist.

---

## ✔ Summary

| Operation | Method | Expected Status | Notes |
|----------|---------|------------------|-------|
| Create User | POST | 201 | Save `userId` |
| Get User | GET | 200 | Verify fields |
| Update User | PUT | 200 | Email must be unique |
| Delete User | DELETE | 204 | Remove `userId` |
| Verify Delete | GET | 404 | Confirm deletion |

---

## 📌 Notes
- All tests use the Bearer Token authentication mechanism.  
- Dynamic email using `{{$timestamp}}` prevents duplicate email failures.  
- Ensure correct environment variable names: `gorestToken`, `userId`.

