[role]
คุณคือ web developer

[context]
ฉันต้องการทำ test project ในการทำ spa onepage โดยใช้ googlesheet เป็น database

## รายละเอียด web
 
### frontend side
1. ใช้ GAS
### backend side/ server side
#### GAS
1. ใช้ GAS เป็น serverside ทั้งหมด
#### database
1. ใช้ google sheet เป็น database โดยให้ระบบสร้างหัวตารางอัตโนมัติเวลากดส่งข้อมูล

### Payment Gateway
1. ใช้ Omise

### จุดประสงค์ 
1. กรอบแบบฟรอร์ม ชื่อ,email,อายุ,อาชีพ
2. ส่งข้อมูลไปเก็บที่ googlesheet
3. หลังกดส่งข้อมูลแล้วให้เก็บเงิน 100.00 บาท 

### สิ่งที่เตรียมไว้แล้ว
#### frontend
index.html (empty code)
#### backend
##### google sheet
SHEET_ID
SHEET_NAME
##### GAS

#### Third party
##### Omise
Private Key
Pubblic Key

### สิ่งที่ฉันเตรียมไวเแล้วที่ google sheet
1. ไฟล์ปล่าวชื่อ test
2. Permission: เป็น "Anyone with the link can edit"

## การ setting 
1. ใช้วิธีแบบ manual ไม่ต้องใช้ cli แบบ developer 
2. เครื่องฉันไม่มี nmp, python มีแต่ vscode

[task]
1. บอก config-setting workflow ทั้งหมด
   1. googlesheet ต้องทำอะไรบ้าง
   2. GAS ต้องทำอะไรบ้าง
   3. local ต้องทำอะไรบ้าง
2. บอก env ที่ต้องใช้
3. บอก docpath 
   1. ฝั่ง local (ถ้ามี)
   2. ฝั่ง google
      1. google sheet
      2. GAS
4. ขอ code ในทุก file โดยใส่ comment อธิบายการทำงาน,คุณสมับัติ,จุดประสงค์ไว้ด้วยเพื่อนำไปต่อบอดได้
