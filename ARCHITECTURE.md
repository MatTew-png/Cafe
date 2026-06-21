# System Architecture & Tech Stack: Cafe Management System

## 1. System Overview
ระบบ Cafe Management System ถูกออกแบบด้วยสถาปัตยกรรมแบบ Client-Server แยกส่วนระหว่าง Frontend (ผู้ใช้งาน) และ Backend (ประมวลผลและฐานข้อมูล) เพื่อให้ง่ายต่อการดูแลรักษา (Maintainability) และการขยายระบบในอนาคต (Scalability) โดยจะมีการสื่อสารแบบ Real-time สำหรับระบบในครัว (KDS) และระบบเรียกคิว

## 2. Proposed Tech Stack

### 2.1. Frontend (Client Applications)
เพื่อให้สามารถพัฒนาครั้งเดียวแล้วใช้งานได้หลายแพลตฟอร์ม (Web Browser สำหรับ Admin, Tablet สำหรับ POS และ Kiosk) 
* **Core Framework:** Vue.js 3 (Composition API) + TypeScript 
* **UI Framework:** Quasar Framework (ตอบโจทย์การทำ Responsive UI และสามารถ Build ออกมาเป็น SPA, PWA หรือ Desktop/Mobile App ได้ใน Codebase เดียว)
* **State Management:** Pinia
* **Real-time Communication:** Socket.io-client (สำหรับรับข้อมูลคิวและออร์เดอร์แบบ Real-time)

### 2.2. Backend (API & ERP Logic)
ระบบหลังบ้านที่ต้องการโครงสร้างที่แข็งแรง รองรับ Business Logic ที่ซับซ้อน เช่น การตัดสต๊อกแบบ BOM และการจัดการสิทธิ์
* **Core Framework:** NestJS + TypeScript (สถาปัตยกรรมแบบ Module-based ช่วยให้จัดการโค้ด ERP สเกลใหญ่ได้ง่าย)
* **Real-time Server:** Socket.io (Integrate เข้ากับ NestJS Gateways)
* **Authentication:** JWT (JSON Web Token) และ Passport.js
* **File Storage:** จัดเก็บรูปภาพสลิป/รูปพนักงานผ่าน Cloud (เช่น AWS S3 หรือ Supabase Storage) หรือเก็บใน Local Storage สำหรับเฟสแรก

### 2.3. Database
ระบบ POS และ ERP ต้องการความแม่นยำสูงในเรื่องการทำ Transaction (เช่น ตัดเงินพร้อมตัดสต๊อก) จึงเหมาะสมกับฐานข้อมูลแบบ Relational
* **Database Engine:** MySQL
* **ORM (Object-Relational Mapping):** TypeORM หรือ Prisma (เพื่อความสะดวกในการจัดการ Schema และ Type-safety)

---

## 3. System Architecture Diagram (Conceptual)

```text
[ Client Layer ]
  ├── POS Tablet (Quasar)        <-- (REST API) --> 
  ├── Kiosk Screen (Quasar)      <-- (REST API) -->   [ Server Layer ]
  ├── Admin Desktop (Quasar)     <-- (REST API) -->   NestJS API Server
  ├── KDS Screen (Quasar)        <-- (WebSocket) ->   (Handles Logic, Auth, 
  └── Queue Display (Quasar)     <-- (WebSocket) ->    BOM calculations)
                                                             │
                                                             ▼
                                                      [ Data Layer ]
                                                      MySQL Database
```
