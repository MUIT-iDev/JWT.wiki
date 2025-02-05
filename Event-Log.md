# Event Log

# Quick Start

## Topic
* addEventLog

## addEventLog
  * path: {domain}/evlog/v1/add/{systempKey}/{traceId}
  * method: post
  * body:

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

## Correlation ID vs Trace ID ต่างกันอย่างไร?
ในระบบ Distributed Logging หรือ Microservices, เรามักจะใช้ Correlation ID และ Trace ID เพื่อติดตาม Request ข้ามระบบ และ วิเคราะห์ปัญหาได้ง่ายขึ้น แต่ทั้งสองค่ามีบทบาทที่แตกต่างกัน:

### Correlation ID คืออะไร?
* ใช้เพื่อติดตาม Request ทั้งหมดที่เกี่ยวข้องกัน ผ่านหลายระบบ
* ใช้เมื่อ Request หนึ่งมีหลาย Sub-Requests หรือทำงานข้ามหลายบริการ
* ทุก Log ที่เกี่ยวข้องกับ Request เดียวกัน จะใช้ `Correlation ID` เดียวกัน

#### ตัวอย่างการใช้ Correlation ID
1. User กด Checkout (Frontend สร้าง `Correlation ID`)
1. Frontend เรียก API Payment → `Correlation ID` ถูกส่งไปยัง Backend
1. Backend สร้าง Transaction และเรียก External Payment Gateway
1. Payment Gateway ดำเนินการสำเร็จ → ส่ง Response กลับมา
1. Backend ตอบกลับไปยัง Frontend
1. ทุก Log ที่เกิดขึ้นระหว่าง Request นี้จะมี `Correlation ID` เดียวกัน

### Trace ID คืออะไร?
* ใช้เพื่อติดตามการทำงานภายในแต่ละระบบ (Microservices, Database, Queue, etc.)
* มักใช้ร่วมกับ Distributed Tracing Tools เช่น Jaeger, Zipkin, AWS X-Ray
* `Trace ID` ถูกสร้างขึ้นเมื่อมี Request เข้ามา และแต่ละ Service จะมี `Span ID` แยกกัน

#### ตัวอย่างการใช้ Trace ID
1. Frontend เรียก API Payment (สร้าง `Trace ID`)
1. Backend สร้าง Transaction และเรียก Payment Gateway
1. Database บันทึกข้อมูล → สร้าง `Span ID` แยกกัน
1. ทุกระบบสามารถใช้ `Trace ID` เพื่อติดตามได้ว่า Request ใช้เวลาส่วนไหนมากที่สุด

## สรุปความแตกต่างระหว่าง Correlation ID และ Trace ID
คุณสมบัติ | Correlation ID | Trace ID
-- | -- | --
หน้าที่หลัก | ติดตาม Request ทั้งหมด ที่เกี่ยวข้องกัน | ติดตาม Request ภายในระบบเดียวกัน
ใครเป็นคนสร้าง | Frontend หรือ API Gateway | แต่ละ Service สร้างของตัวเอง
ใช้ทำอะไร? | Debug และ Tracking Request ข้ามระบบ | วิเคราะห์ Performance และ Distributed Tracing
อยู่ใน Log อะไร? | API Calls, Business Logic | Database, Internal Service, Queue Processing
สามารถใช้ร่วมกันได้ไหม? | ✅ ใช่ | ✅ ใช่


## ตัวอย่างใช้งานร่วมกัน
Service | Correlation ID | Trace ID
-- | -- | --
Frontend (User Clicks Checkout) | corr-123456 | trace-abc123
API Gateway (Pass Request to Backend) | corr-123456 | trace-def456
Order Service (Create Order) | corr-123456 | trace-ghi789
Payment Service (Process Payment) | corr-123456 | trace-jkl012
Database (Insert Transaction Record) | corr-123456 | trace-mno345

* ทุกระบบมี `Correlation ID` เดียวกัน (`corr-123456`)
* แต่ละระบบสร้าง `Trace ID` ของตัวเอง เพื่อใช้ในการ Tracing ภายใน

## Ref
1. BetterStack - Log Levels Explained https://betterstack.com/community/guides/logging/log-levels-explained
1. Cloudflare - What are Log Levels? https://www.cloudflare.com/learning/performance/what-are-log-levels
1. IBM - Logging Best Practices https://www.ibm.com/docs/en/cloud-pak-system/2.3.3?topic=logging-best-practices
1. BetterStack - Logging for Microservices https://betterstack.com/community/guides/logging/logging-microservices
1. CrowdStrike - Centralized Logging Best Practices https://www.crowdstrike.com/en-us/cybersecurity-101/next-gen-siem/centralized-logging
1. Splunk - Centralized Logging https://www.splunk.com/en_us/blog/learn/centralized-logging.html
1. Elastic Common Schema (ECS) - Standard Logging Fields https://www.elastic.co/guide/en/ecs/current/ecs-field-reference.html
1. AWS - Best Practices for Centralized Logging on AWS https://aws.amazon.com/blogs/mt/best-practices-for-centralized-logging-on-aws
1. Google Cloud - Logging Overview https://cloud.google.com/logging/docs/overview
1. Microsoft Azure - Logging & Monitoring Best Practices https://learn.microsoft.com/en-us/azure/azure-monitor/essentials/logs-overview