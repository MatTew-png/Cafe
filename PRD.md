# Product Requirements Document (PRD): Cafe Management System (POS & ERP)

## 1. Project Overview
ระบบบริหารจัดการร้านกาแฟแบบครบวงจรที่ควบรวมระบบขายหน้าร้าน (POS) สำหรับพนักงาน, ระบบสั่งอาหารด้วยตัวเอง (Self-Service Kiosk) สำหรับลูกค้า และระบบหลังบ้าน (ERP) สำหรับบริหารจัดการวัตถุดิบ พนักงาน และบัญชี เป้าหมายเพื่อลดข้อผิดพลาดในการรับออร์เดอร์, เพิ่มความรวดเร็วในการบริการ, และมีข้อมูลสำหรับวิเคราะห์ต้นทุน-กำไรอย่างแม่นยำ

## 2. Target Audience (User Personas)
*   **Customer (ลูกค้า):** ต้องการความรวดเร็ว สั่งออร์เดอร์ง่าย เห็นภาพเมนูชัดเจน และชำระเงินสะดวกผ่าน Kiosk
*   **Cashier (พนักงานรับออร์เดอร์):** ต้องการระบบ POS ที่ทำงานได้ไว คีย์ออร์เดอร์และปรับแต่งเมนู (Add-ons, ระดับความหวาน) ได้เร็วในเวลาเร่งด่วน
*   **Barista / Kitchen Staff (พนักงานชง/พนักงานครัว):** ต้องการดูคิวออร์เดอร์ที่ชัดเจน ไม่สับสนว่าแก้วไหนเป็นของใคร และรู้ว่าต้องเตรียมอะไรก่อน-หลังผ่านจอ KDS
*   **Manager / Owner (ผู้จัดการ/เจ้าของร้าน):** ต้องการดูยอดขายแบบ Real-time, ตรวจสอบสต๊อกวัตถุดิบ, จัดการข้อมูลพนักงาน, ตรวจสอบเวลาเข้า-ออกงาน และดูรายงานสรุปรายรับ-รายจ่าย

## 3. Platform Scope
*   **Counter POS / Kiosk:** พัฒนาเป็น Web Application ที่รองรับการใช้งานบน Tablet/Touch Screen Monitor (สามารถใช้เฟรมเวิร์กที่เก่งเรื่อง UI/UX แพลตฟอร์มข้ามอุปกรณ์ได้)
*   **Back-Office (ERP / Admin Dashboard):** พัฒนาเป็น Web Application สำหรับใช้งานบน Desktop / Laptop เพื่อการจัดการข้อมูลที่สะดวก
*   **Kitchen Display System (KDS):** รันบน Web Browser หรือ Tablet ในพื้นที่ครัว

## 4. Feature Requirements & Prioritization
*การแบ่ง Priority: [P0] = Must have (ต้องมีใน Phase 1), [P1] = Should have (ทำใน Phase 2), [P2] = Nice to have (ทำใน Phase 3)*

### 4.1. Point of Sale (POS) & Kiosk
*   **[P0] Menu Browsing & Selection:** แสดงหมวดหมู่สินค้า ภาพสินค้า และราคา
*   **[P0] Order Customization:** เลือก Options ได้ (เช่น หวาน 50%, เปลี่ยนนมโอ๊ต, เพิ่มช็อต)
*   **[P0] Counter POS System:** หน้าจอสำหรับแคชเชียร์ในการคีย์ออร์เดอร์ และคำนวณเงินทอน
*   **[P1] Self-Service Kiosk Mode:** สลับหน้าจอเป็นโหมดลูกค้าใช้งานเอง (UI ใหญ่ขึ้น เน้นรูปภาพ)
*   **[P1] Dynamic QR Payment:** สร้าง PromptPay QR Code ตามยอดบิลอัตโนมัติ

### 4.2. Back-Office & Inventory (ERP)
*   **[P0] Product Management:** เพิ่ม/ลด/แก้ไข เมนูอาหาร หมวดหมู่ และ Add-ons
*   **[P0] Simple Inventory:** บันทึกจำนวนสต๊อกสินค้าเข้า-ออก
*   **[P1] Bill of Materials (BOM) & Auto-deduct:** ระบบผูกสูตรอาหาร (เช่น ขายลาเต้ 1 แก้ว ระบบตัดเมล็ดกาแฟ 18g, นม 150ml อัตโนมัติ)
*   **[P1] Low Stock Alerts:** แจ้งเตือนเมื่อวัตถุดิบต่ำกว่าเกณฑ์ที่กำหนด

### 4.3. Employee Management & HR (ระบบบริหารบุคคล)
*   **[P0] Role-Based Access Control (RBAC):** กำหนดสิทธิ์ผู้ใช้งาน (Admin, Manager, Cashier)
*   **[P0] Secure Clock-In/Out:** ระบบบันทึกเวลาเข้า-ออกงานด้วย PIN
*   **[P1] Anti-Buddy Punching:** ถ่ายภาพผ่านกล้อง (Webcam/Tablet) ตอนกด PIN เข้างานเพื่อยืนยันตัวตน
*   **[P2] Payroll System:** คำนวณค่ากะ ชั่วโมงการทำงาน และสรุปเงินเดือน

### 4.4. Operations & Customer Experience
*   **[P1] Kitchen Display System (KDS):** หน้าจอแสดงคิวออร์เดอร์ในครัว (แทนการปริ้นท์กระดาษ)
*   **[P1] Queue Calling System:** หน้าจอแสดงหมายเลขคิวที่กำลังเตรียม และคิวที่รับของได้แล้ว
*   **[P2] Dashboard & Analytics:** กราฟสรุปยอดขาย เมนูขายดี และช่วงเวลา Peak hour
*   **[P2] CRM / Loyalty Program:** ระบบสะสมแต้มด้วยเบอร์โทรศัพท์

## 5. Key User Flows (ตัวอย่าง)
**Flow การสั่งอาหารผ่าน Kiosk (Customer Flow):**
1. ลูกค้าแตะหน้าจอเพื่อเริ่มต้น
2. เลือกเมนู -> เลือก Customization (ระดับความหวาน, ท็อปปิ้ง) -> กดใส่ตะกร้า
3. ตรวจสอบออร์เดอร์ -> เลือกชำระเงิน (QR Code)
4. สแกนจ่าย -> ระบบยืนยันการจ่ายเงิน -> รับหมายเลขคิวบนหน้าจอ
5. รอเรียกคิวจากจอ Queue Calling System
6. รับเครื่องดื่ม

**Flow การเตรียมอาหาร (Kitchen Flow):**
1. ออร์เดอร์ใหม่เด้งขึ้นจอ KDS (แยกสีตามสถานะ: รอดำเนินการ)
2. บาริสต้ากดรับออร์เดอร์ (สถานะ: กำลังเตรียม)
3. เมื่อทำเสร็จ บาริสต้ากดปุ่ม "เสร็จสิ้น" 
4. ระบบส่งข้อมูลไปอัปเดตหน้าจอ Queue Calling System ให้ลูกค้ามารับของ

## 6. Non-Functional Requirements
*   **Security:** ข้อมูลรหัสผ่านของพนักงานและลูกค้าต้องถูกเข้ารหัส (Hashed), การเข้าถึง API ต้องใช้ Token-based Authentication
*   **Reliability:** หน้าจอ POS ต้องตอบสนองรวดเร็ว (Latency ต่ำ) เพื่อไม่ให้คิวสะดุด
*   **Responsive UI:** หน้าต่าง Back-office ต้องใช้งานได้ดีทั้งบนหน้าจอคอมพิวเตอร์และแท็บเล็ต
