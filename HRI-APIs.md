# HRi APIs
 HRI APIs แบ่งเป็นออกเป็น 2 ส่วนตามลักษณะการทำงาน
1. **HRi Titan API** บริการสำหรับเรียกใช้ข้อมูลจากระบบ HRi  
2. **HRi Odin API** บริการสำหรับส่งผ่านข้อมูลต้นทางเข้ามาปรับปรุงในระบบ HRi


## 1 HRi Titan API 
 Titan API ทำหน้าที่ให้บริการแก่ระบบภายนอกในการเรียกใช้ข้อมูลจาก HRi โดย Titan API จำแนกออกตามลักษณะข้อมูลและการนำไปใช้งาน ได้ดังนี้ 
      
- Information
  - [ข้อมูลบุคลากร `Personal Information`](https://github.com/MUIT-iDev/HRi/wiki/Personal-Information)
  - [ข้อมูลบุคลากร `Personal Information v.2`](https://github.com/MUIT-iDev/HRi/wiki/Personal-Information-v.2)
  - [ประเภทบุคลากร `Personal Type`](https://github.com/MUIT-iDev/HRi/wiki/Personal-Type)
  - [ข้อมูลบุคลากร ภายใต้ส่วนงาน `Organization Personal Information`](https://github.com/MUIT-iDev/HRi/wiki/Organization-Personal-Information)
  - [ประวัติการศึกษา `Education Information`](https://github.com/MUIT-iDev/HRi/wiki/Education-information)
  - [ประวัติการลา `Leave Information`](https://github.com/MUIT-iDev/HRi/wiki/leave-transaction)
  - [Appointment Information](https://github.com/MUIT-iDev/HRi/wiki/appointment-transaction)
  - [Action Information](https://github.com/MUIT-iDev/HRi/wiki/action-transaction)
  - [ข้อมูลที่อยู่ของบุคลากร `Address Information`](https://github.com/MUIT-iDev/HRi/wiki/address-information)
  - [Communication Information](https://github.com/MUIT-iDev/HRi/wiki/communication-information)
  - [ข้อมูลครอบครัว `Family Information`](https://github.com/MUIT-iDev/HRi/wiki/family-information)
  - [Important date Information](https://github.com/MUIT-iDev/HRi/wiki/important-date-information)
  - [Contract Information](https://github.com/MUIT-iDev/HRi/wiki/contract-information)
  - [ข้อมูลรูปภาพ `Image Information`](https://github.com/MUIT-iDev/HRi/wiki/Image-Information)
  - [รูปภาพของบุคลากร `Image Content`](https://github.com/MUIT-iDev/HRi/wiki/Image-Content)
  - [รูปภาพของบุคลากร `Image Content by Image ID`](https://github.com/MUIT-iDev/HRi/wiki/Image-Content-by-Image-ID)
  - [รูปภาพของบุคลากร `Image Preview by Image ID`](https://github.com/MUIT-iDev/HRi/wiki/Image-Preview-by-Image-ID)
- Master Data
  - [Title]()
  - [Organization MU](https://github.com/MUIT-iDev/HRi/wiki/Organization-MU)
  - [Organization Tree](https://github.com/MUIT-iDev/HRi/wiki/Organization-tree)
  - [Organization Family](https://github.com/MUIT-iDev/HRi/wiki/Organization-family)
  - [Organization Faculty](https://github.com/MUIT-iDev/HRi/wiki/Organization-Faculty-Master-Data)
  - [Organization Parent](https://github.com/MUIT-iDev/HRi/wiki/Organization-Parent-Master-Data)
  - [Organization Neighbor](https://github.com/MUIT-iDev/HRi/wiki/Organization-Neighbor-Master-Data)
  - [Organization Child](https://github.com/MUIT-iDev/HRi/wiki/Organization-Child-Master-Data)
  - [Organization Job](https://github.com/MUIT-iDev/HRi/wiki/Organization-Job-Master-Data)
  - [ประเภทของรูปภาพ `Image Type`](https://github.com/MUIT-iDev/HRi/wiki/Image-Type)
- Tools
  - [ค้นหาข้อมูลบุคลากรด้วย SAP ID `Search Person by SAP ID`](https://github.com/MUIT-iDev/HRi/wiki/Search-Person-by-SAP-ID)
  - [ค้นหาข้อมูลบุคลากรด้วย HRi ID `Search Person by ID`](https://github.com/MUIT-iDev/HRi/wiki/Search-Person-by-ID)
  - [ค้นหาข้อมูลบุคลากรด้วยชื่อหรือตำแหน่ง `Search Person by Name or Position Code`](https://github.com/MUIT-iDev/HRi/wiki/Search-Personal-by-Name-or-Position)
  - [ค้นหาข้อมูลบุคลากรด้วยชื่อ-สกุล `Search Person Data with Department`](https://github.com/MUIT-iDev/HRi/wiki/Search-Personal-by-Name)
  - [ค้นหาส่วนงานด้วยชื่อ `Search Organization`](https://github.com/MUIT-iDev/HRi/wiki/Organization-search)

- History
  - [History Personal Information](https://github.com/MUIT-iDev/HRi/wiki/History-Personal-Information)
  - [History Personal Type](https://github.com/MUIT-iDev/HRi/wiki/History-Personal-Type)


## 2 HRi Odin API 
 Odin API ทำหน้าที่ให้บริการแก่ระบบข้อมูลต้นทางในการส่งผ่านข้อมูลที่มีการปรับปรุงเพิ่มเติมเข้ามาในระบบ HRi

- [นำเข้าข้อมูลรูปภาพ `Image Information`](https://github.com/MUIT-iDev/HRi/wiki/Save-Image-Information)
     