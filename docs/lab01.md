# นักสืบ Software Failure

ระบบที่เลือก: TSB Bank (สหราชอาณาจักร) การย้ายระบบ core banking ไปแพลตฟอร์ม Proteo4UK, 2018

## 1 เกิดอะไรขึ้น

TSB Bank ธนาคารในสหราชอาณาจักร ย้ายระบบ core banking จากระบบเดิมที่ Lloyds Banking Group ดูแลอยู่ ไปยังแพลตฟอร์มใหม่ชื่อ Proteo4UK ของ Sabadell ซึ่งเป็นบริษัทแม่
การย้ายทำในช่วง 20–22 เม.ย. 2018 โดยย้ายข้อมูลลูกค้า ระบบงานองค์กร และบริการลูกค้าส่วนใหญ่ไปพร้อมกันในครั้งเดียว
หลังระบบใหม่เปิดใช้งานวันที่ 22 เม.ย. 2018 ก็เกิดความล้มเหลวทางเทคนิคทันที ลูกค้าใช้บริการไม่ได้ทั้งที่สาขา ทางโทรศัพท์ อินเทอร์เน็ต และแอปมือถือ 
ปัญหาบางส่วนยืดเยื้อหลายเดือน TSB กลับมาให้บริการได้ตามปกติในเดือน ธ.ค. 2018 
ต่อมา FCA และ PRA ซึ่งเป็นหน่วยงานกำกับดูแลการเงินของสหราชอาณาจักร สอบสวนและประกาศลงโทษปรับ TSB ในเดือน ธ.ค. 2022 

| วันที่ | เหตุการณ์ |
|---|---|---|
| 20–22 เม.ย. 2018 | ย้ายข้อมูลและระบบงานไปแพลตฟอร์ม Proteo4UK | 
| 22 เม.ย. 2018 | ระบบใหม่เปิดใช้งาน และเริ่มเกิดปัญหาทันที | 
| ธ.ค. 2018 | TSB กลับมาให้บริการได้ตามปกติ | 
| ธ.ค. 2022 | FCA และ PRA ประกาศปรับ TSB | 

## 2 ผลกระทบ

Microsoft ประเมินว่ามี Windows ได้รับผลกระทบราว 8.5 ล้านเครื่อง ...

## 3 Error, Defect และ Failure
Error: พนักงานดูแลระบบทำงานผิดพลาด ลงโปรแกรม RLP ไปแค่ 7 จาก 8 เซิร์ฟเวอร์ของบริษัท

Defect: มีโค้ดเก่าที่ชื่อ Power Peg ที่ไม่ได้ใช้งานแล้วหลงเหลืออยู่ในระบบ 

Failure: ระบบซื้อขายหุ้นเกิดความผิดปกติ โดยมีการส่งคำสั่งซื้อขายหุ้นออกไปจำนวนมาก ทั้งที่ไม่ได้เป็นความต้องการของผู้ใช้งาน

## 4 หลุดจากขั้นไหนของ V-Model

ข้อบกพร่องหลักเกิดที่ขั้น *High Level Design* ซึ่งเป็นขั้นออกแบบสถาปัตยกรรมของแพลตฟอร์ม Proteo4UK ที่ต้องรันบน data centre 2 แห่งพร้อมกัน และกระจายโหลดระหว่างสองแห่ง
FCA ระบุว่าสาเหตุโดยตรงของปัญหาส่วนใหญ่มาจากการตั้งค่าระบบ (configuration) ความจุ (capacity) และโค้ด  รายงานของ Slaughter and May ชี้ว่าการตั้งค่า data centre ทั้งสองแห่งเป็นสาเหตุสำคัญที่ทำให้ลูกค้าเดือดร้อน และ IBM พบปัญหาการกระจายโหลดข้าม data centre (global load balancing) 
ปัญหาเหล่านี้เป็นเรื่องการออกแบบระดับระบบและโครงสร้างพื้นฐาน ไม่ได้อยู่ในฟังก์ชันใดฟังก์ชันหนึ่ง จึงจัดอยู่ในขั้น High Level Design
ข้อบกพร่องรองอยู่ที่ขั้น *Low Level Design / Coding* เพราะ FCA ระบุว่ามีปัญหาด้านโค้ดร่วมด้วย 

(หัวข้อ 3 ถึง 5 เขียนต่อในรูปแบบเดียวกัน)



## แหล่งอ้างอิง

- Financial Conduct Authority. (2022). *TSB fined £48.65m for operational resilience failings* [ข่าวประชาสัมพันธ์]. https://www.fca.org.uk/news/press-releases/tsb-fined-4865m-operational-resilience-failings
- Computer Weekly. (2022). *TSB hit with huge fine after IT migration disaster* [ข่าว]. https://www.computerweekly.com/news/252528519/TSB-hit-with-huge-fine-after-IT-migration-disaster
- Mishcon de Reya. (2023, 27 ม.ค.). *Following a joint investigation the PRA and FCA have fined TSB Bank £48m following its 2018 IT meltdown* [บทความ]. https://www.mishcon.com/news/following-a-joint-investigation-the-pra-and-fca-have-fined-tsb-bank-48m-following-its-2018-it-meltdown
- Bank of England. (2022, ธ.ค.). *TSB fined for operational resilience failings* [ข่าวประชาสัมพันธ์]. https://www.bankofengland.co.uk/news/2022/december/tsb-fined-for-operational-resilience-failings
- Tech Monitor. (2019). Slaughter and May‘s TSB report [ข่าว]. https://www.techmonitor.ai/leadership/digital-transformation/slaughter-and-may-tsb
- The Register. (2018, 21 มิ.ย.). Test Systems Better, IBM tells UK IT meltdown bank TSB [ข่าว]. https://www.theregister.com/2018/06/21/tsb_slammed_testing_it_meltdown_ibm/

## การใช้ AI

กลุ่มใช้ AI ช่วยเสนอรายชื่อเหตุการณ์ให้เลือก ค้นหาแหล่งอ้างอิงเกี่ยวกับ TSB Bank
