# Event Log

## Log Level
`Log Level` เป็นระดับความสำคัญของ Log ซึ่งช่วยให้เราสามารถกรองและจัดลำดับความสำคัญของ Log ได้อย่างมีประสิทธิภาพ โดยทั่วไปมี 6 ระดับหลัก ๆ ดังนี้:
Log Level | ความสำคัญ | คำอธิบาย
-- | -- | --
**TRACE** | 🟢 ต่ำสุด | ใช้สำหรับ Debugging เชิงลึก (เช่น การติดตามการไหลของโค้ดแบบละเอียดมาก)
**DEBUG** | 🟢 ต่ำ | ใช้สำหรับบันทึกข้อมูลที่ใช้ในการพัฒนาและแก้ไขปัญหา (ไม่ควรเปิดใช้ใน Production)
**INFO** | 🟡 ปานกลาง | ใช้สำหรับบันทึกเหตุการณ์ทั่วไปที่เกิดขึ้นในระบบ เช่น `User logged in`, `Payment processed`
**WARN** | 🟠 สูง | ใช้สำหรับเหตุการณ์ที่อาจทำให้เกิดปัญหา แต่ระบบยังสามารถทำงานต่อได้ เช่น `High CPU Usage`, `Slow API Response`
**ERROR** | 🔴 สูงมาก | ใช้สำหรับข้อผิดพลาดที่ทำให้ระบบบางส่วนทำงานล้มเหลว เช่น `Database Connection Failed`, `API Request Timeout`
**FATAL** | 🔴🔴 สูงสุด | ใช้สำหรับข้อผิดพลาดที่ทำให้ระบบล่มโดยสิ้นเชิง เช่น `Out of Memory`, `Service Unavailable`

## หลักการเลือกใช้ Log Level
1. ใช้ `DEBUG` และ `TRACE` สำหรับการพัฒนา (Development Mode เท่านั้น)
1. ใช้ `INFO` สำหรับเหตุการณ์ปกติของระบบที่ควรรู้ (แต่ไม่ใช่ข้อผิดพลาด)
1. ใช้ `WARN` สำหรับเหตุการณ์ที่อาจนำไปสู่ข้อผิดพลาดในอนาคต
1. ใช้ `ERROR` สำหรับข้อผิดพลาดที่ต้องการแก้ไขด่วน (เช่น ระบบล้มเหลวเฉพาะส่วน)
1. ใช้ `FATAL` เมื่อต้องแจ้งเตือนว่าระบบมีปัญหาหนักและต้องหยุดทำงานทันที

## Event Type
`Event Type` คือประเภทของเหตุการณ์ที่เกิดขึ้นในระบบ ซึ่งช่วยให้สามารถจัดหมวดหมู่ของ Log ได้ง่ายขึ้น
Event Type | คำอธิบาย | ตัวอย่าง``
-- | -- | --
**USER_ACTION** | กิจกรรมที่เกิดจากผู้ใช้ | `User clicked checkout`, `User updated profile`
**API_CALL** | การเรียกใช้งาน API (Request & Response) | `POST /api/v1/orders`, `GET /api/v1/products`
**AUTHENTICATION** | การเข้าสู่ระบบหรือออกจากระบบ | `User logged in`, `User failed login attempt`
**DATABASE_QUERY** | การเรียกใช้งานฐานข้อมูล | `SELECT * FROM users WHERE id=1`
**PERFORMANCE_METRIC** | ข้อมูลการวัดผลการทำงานของระบบ | `API response time: 200ms`, `Memory usage: 80%`
**SECURITY_EVENT** | เหตุการณ์ที่เกี่ยวข้องกับความปลอดภัย | `Failed login attempt`, `XSS attack detected`
**SYSTEM_EVENT** | เหตุการณ์ทั่วไปของระบบ | `Server started`, `Cron job executed`
**ERROR_LOG** | ข้อผิดพลาดที่เกิดขึ้นในระบบ | `Payment processing failed`, `Database connection timeout`
**INTEGRATION_EVENT** | การทำงานร่วมกันระหว่างระบบ | `Webhook received from Stripe`, `Third-party API response error`
**AUDIT_LOG** | บันทึกกิจกรรมที่เกี่ยวข้องกับการเปลี่ยนแปลงข้อมูลสำคัญ | `Admin updated user role`, `User deleted record`

## หลักการใช้ Event Type
* **ใช้** `USER_ACTION` สำหรับการกระทำที่ผู้ใช้เป็นผู้ทำ
* **ใช้** `API_CALL` สำหรับการส่งและรับข้อมูลระหว่างระบบ
* **ใช้** `AUTHENTICATION` สำหรับเหตุการณ์เกี่ยวกับการล็อกอิน
* **ใช้** `DATABASE_QUERY` เพื่อตรวจสอบคำสั่งที่ใช้กับฐานข้อมูล
* **ใช้** `PERFORMANCE_METRIC` สำหรับการวัดประสิทธิภาพของระบบ
* **ใช้** `SECURITY_EVENT` สำหรับการแจ้งเตือนที่เกี่ยวกับความปลอดภัย
* **ใช้** `ERROR_LOG` เมื่อต้องการบันทึกข้อผิดพลาด
* **ใช้** `INTEGRATION_EVENT` สำหรับการเชื่อมต่อระหว่างระบบ
* **ใช้** `AUDIT_LOG` สำหรับเหตุการณ์ที่เกี่ยวกับข้อมูลสำคัญ เช่น การแก้ไขสิทธิ์ของผู้ใช้

## หลักการของ Log Level
* **TRACE** – ติดตามโค้ดละเอียดสุด
* **DEBUG** – ใช้ระหว่างพัฒนา
* **INFO** – ใช้กับเหตุการณ์ปกติ
* **WARN** – แจ้งเตือนปัญหาที่อาจเกิดขึ้น
* **ERROR** – แจ้งข้อผิดพลาดที่ต้องแก้ไข
* **FATAL** – แจ้งข้อผิดพลาดที่รุนแรงมาก

## หลักการของ Event Type
* **USER_ACTION** – การกระทำของผู้ใช้
* **API_CALL** – API Request & Response
* **AUTHENTICATION** – การล็อกอิน / ล็อกเอาต์
* **DATABASE_QUERY** – การใช้ฐานข้อมูล
* **SECURITY_EVENT** – ปัญหาด้านความปลอดภัย
* **ERROR_LOG** – ข้อผิดพลาดที่เกิดขึ้นในระบบ

# Quick Start

## Topic
* setEventLog

## setEventLog