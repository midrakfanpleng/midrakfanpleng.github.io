# Integrity

![1](images/1.jpg)

### Integrity in Security (ความถูกต้องและความครบถ้วนของข้อมูล)

> **"Integrity เป็นหนึ่งในองค์ประกอบหลักของหลักการรักษาความปลอดภัยสารสนเทศ หรือ CIA Triad ซึ่งประกอบด้วย Confidentiality, Integrity และ Availability โดย Integrity มีหน้าที่ป้องกันไม่ให้ข้อมูลถูกแก้ไข เปลี่ยนแปลง หรือลบโดยไม่ได้รับอนุญาต เพื่อให้ข้อมูลมีความถูกต้อง ครบถ้วน และน่าเชื่อถือ"**

---

## 01. Keyword
- **Accuracy :** ความถูกต้องของข้อมูล
- **Completeness :** ความครบถ้วนของข้อมูล
- **Consistency :** ความสอดคล้องของข้อมูล
- **Unauthorized Modification :** การแก้ไขข้อมูลโดยไม่ได้รับอนุญาต
- **Data Protection :** การปกป้องข้อมูล

---

## 02. Definition of Integrity

อ้างอิงจาก CISSP Glossary และ NIST Computer Security Resource Center

**Definition จาก NIST**

> **"Guarding against improper information modification or destruction, and includes ensuring information non-repudiation and authenticity."**

**Integrity หมายถึง การป้องกันไม่ให้ข้อมูลถูกแก้ไข เปลี่ยนแปลง หรือทำลายอย่างไม่เหมาะสมหรือไม่ได้รับอนุญาต รวมถึงการรับรองว่าข้อมูลมีความถูกต้องแท้จริงและสามารถตรวจสอบแหล่งที่มาได้**

**อธิบายเพิ่มเติม**

ในด้าน Cybersecurity หลักการ Integrity ช่วยให้มั่นใจได้ว่าข้อมูลที่ถูกสร้าง จัดเก็บ หรือส่งผ่านระบบเครือข่าย จะยังคงมีความถูกต้องเหมือนเดิม และไม่มีบุคคลที่ไม่ได้รับอนุญาตเข้ามาแก้ไขข้อมูล

---

## 03. คำแปลด้วย GenAI

**AI 1: ChatGPT** : การปกป้องข้อมูลจากการแก้ไขหรือทำลายอย่างไม่ถูกต้องหรือไม่ได้รับอนุญาต รวมถึงการทำให้มั่นใจว่าข้อมูลมีความถูกต้องแท้จริง สามารถยืนยันแหล่งที่มา และไม่สามารถปฏิเสธความรับผิดชอบต่อข้อมูลที่ส่งไปได้

**AI 2: Google Gemini** : การรักษาความถูกต้องและความสมบูรณ์ของข้อมูล โดยป้องกันไม่ให้ข้อมูลถูกเปลี่ยนแปลงหรือถูกทำลายโดยไม่ได้รับอนุญาต รวมถึงการรับรองความน่าเชื่อถือและความแท้จริงของข้อมูล

---

## 04. Integrity Example 

ตัวอย่างการใช้งาน Integrity ในชีวิตประจำวันและระบบเทคโนโลยี

### 1 Online Banking (ระบบธนาคารออนไลน์)

> ป้องกันไม่ให้บุคคลอื่นแก้ไขจำนวนเงินหรือเลขบัญชีระหว่างการทำธุรกรรม เพื่อให้ข้อมูลการโอนเงินถูกต้องตามที่ผู้ใช้ระบุ

### 2 Student Database (ระบบฐานข้อมูลนักศึกษา)

> ป้องกันการแก้ไขคะแนนสอบหรือผลการเรียนโดยไม่ได้รับอนุญาต เพื่อให้ข้อมูลผลการเรียนมีความถูกต้อง

### 3 File Integrity Check (การตรวจสอบความถูกต้องของไฟล์)

> ใช้ Hash เช่น SHA-256 เพื่อตรวจสอบว่าไฟล์ถูกเปลี่ยนแปลงระหว่างการดาวน์โหลดหรือไม่ โดยเปรียบเทียบค่า Hash ของไฟล์

### 4 Medical Records (ระบบเวชระเบียน)

> ป้องกันการแก้ไขประวัติการรักษาและข้อมูลผู้ป่วยโดยไม่ได้รับอนุญาต เพื่อให้แพทย์สามารถใช้ข้อมูลที่ถูกต้องในการรักษา

---

## 05. How Integrity Works

![2](images/2.jpg)

ตัวอย่างการตรวจสอบ Integrity ด้วย Hash Function เช่น SHA-256

### ขั้นตอนการทำงาน

**1.Original Data**: ผู้ส่งสร้างไฟล์ต้นฉบับ

**2.Generate Hash**: ระบบนำไฟล์ไปคำนวณค่า Hash ด้วย SHA-256

**3.Transfer Data**: ส่งไฟล์ไปยังผู้รับ

**4.Verify Hash**: ผู้รับคำนวณค่า Hash ของไฟล์ที่ได้รับอีกครั้ง

**5.Compare Hash**: เปรียบเทียบค่า Hash ทั้งสองชุด

ผลลัพธ์ที่ได้
> **กรณีที่ 1: Hash ตรงกัน**
> 
> ข้อมูลไม่มีการเปลี่ยนแปลงที่ตรวจพบจากการเปรียบเทียบ Hash


> **กรณีที่ 2: Hash ไม่ตรงกัน**
> 
> ข้อมูลอาจถูกเปลี่ยนแปลงหรือเสียหายระหว่างทาง

---

## 06. References

1. [NIST – Computer Security Resource Center (CSRC)](https://csrc.nist.gov/glossary/term/integrity?utm_source=chatgpt.com)
2. [NIST – Data Integrity](https://csrc.nist.gov/glossary/term/data_integrity?utm_source=chatgpt.com)
3. [NIST SP 800-12 Rev. 1 – An Introduction to Information Security](https://nvlpubs.nist.gov/nistpubs/SpecialPublications/NIST.SP.800-12r1.pdf?utm_source=chatgpt.com#page=13)
4. [ISC2 – CISSP Student Glossary](https://www.isc2.org/certifications/cissp/cissp-student-glossary?utm_source=chatgpt.com)

