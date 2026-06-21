# API Documentation: Cafe Management System

## 1. General Information
* **Base URL (Development):** `http://localhost:3000/api/v1`
* **Base URL (Production):** `https://api.yourcafe.com/v1`
* **Content-Type:** `application/json`
* **Authentication:** ใช้ JWT (JSON Web Token) ส่งผ่าน Header `Authorization: Bearer <token>`

---

## 2. Standard Response Format
API ทุกตัวจะส่ง Response กลับมาในรูปแบบมาตรฐานเดียวกัน เพื่อให้ Frontend จัดการ Error และ Data ได้ง่าย

**Success Response (2xx):**
```json
{
  "success": true,
  "message": "Operation successful",
  "data": { }
}
```
