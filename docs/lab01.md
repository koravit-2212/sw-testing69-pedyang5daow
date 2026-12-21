# นักสืบ Software Failure

ระบบที่เลือก CrowdStrike Falcon sensor ปี 2024

## 1 เกิดอะไรขึ้น

วันที่ 19 กรกฎาคม 2024 เวลา 04:09 UTC บริษัท CrowdStrike ปล่อยไฟล์อัปเดตชื่อ Channel File 291 ...

## 2 ผลกระทบ

Microsoft ประเมินว่ามี Windows ได้รับผลกระทบราว 8.5 ล้านเครื่อง ...

## 3 Error, Defect และ Failure
Error: พนักงานดูแลระบบทำงานผิดพลาด ลงโปรแกรม RLP ไปแค่ 7 จาก 8 เซิร์ฟเวอร์ของบริษัท

Defect: มีโค้ดเก่าที่ชื่อ Power Peg ที่ไม่ได้ใช้งานแล้วหลงเหลืออยู่ในระบบ 

Failure: ระบบซื้อขายหุ้นเกิดความผิดปกติ โดยมีการส่งคำสั่งซื้อขายหุ้นออกไปจำนวนมาก ทั้งที่ไม่ได้เป็นความต้องการของผู้ใช้งาน

## 4 หลุดจากขั้นไหนของ V-Model

ข้อบกพร่องหลักเกิดที่ขั้น *High Level Design* ซึ่งเป็นขั้นออกแบบสถาปัตยกรรมของแพลตฟอร์ม Proteo4UK ที่ต้องรันบน data centre 2 แห่งพร้อมกัน และกระจายโหลดระหว่างสองแห่ง
FCA ระบุว่าสาเหตุโดยตรงของปัญหาส่วนใหญ่มาจากการตั้งค่าระบบ (configuration) ความจุ (capacity) และโค้ด [7] รายงานของ Slaughter and May ชี้ว่าการตั้งค่า data centre ทั้งสองแห่งเป็นสาเหตุสำคัญที่ทำให้ลูกค้าเดือดร้อน [8] และ IBM พบปัญหาการกระจายโหลดข้าม data centre (global load balancing) [9]
ปัญหาเหล่านี้เป็นเรื่องการออกแบบระดับระบบและโครงสร้างพื้นฐาน ไม่ได้อยู่ในฟังก์ชันใดฟังก์ชันหนึ่ง จึงจัดอยู่ในขั้น High Level Design
ข้อบกพร่องรองอยู่ที่ขั้น *Low Level Design / Coding* เพราะ FCA ระบุว่ามีปัญหาด้านโค้ดร่วมด้วย [7]

(หัวข้อ 3 ถึง 5 เขียนต่อในรูปแบบเดียวกัน)

## แหล่งอ้างอิง

- CrowdStrike. (2024). External Technical Root Cause Analysis - Channel File 291.
- Financial Conduct Authority. (2022, 20 ธ.ค.). Final Notice: TSB Bank plc [หนังสือแจ้งคำสั่งลงโทษ]. https://fs-cp.org.uk/publication/final-notices/tsb-bank-plc-2022.pdf
- Tech Monitor. (2019). Slaughter and May‘s TSB report [ข่าว]. https://www.techmonitor.ai/leadership/digital-transformation/slaughter-and-may-tsb
- The Register. (2018, 21 มิ.ย.). Test Systems Better, IBM tells UK IT meltdown bank TSB [ข่าว]. https://www.theregister.com/2018/06/21/tsb_slammed_testing_it_meltdown_ibm/


## การใช้ AI

ใช้ AI ช่วยค้นหาชื่อรายงานต้นทาง และช่วยอธิบายศัพท์ out-of-bounds read ...
