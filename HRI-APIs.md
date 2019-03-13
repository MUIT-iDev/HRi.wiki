# HRi APIs
 HRI APIs แบ่งเป็นออกเป็น 2 ส่วนตามลักษณะการทำงาน
1. **HRi Titan API** บริการสำหรับเรียกใช้ข้อมูลจากระบบ HRi  
2. **HRi Odin API** บริการสำหรับส่งผ่านข้อมูลต้นทางเข้ามาปรับปรุงในระบบ HRi


## 1 HRi Titan API 
 Odin API ทำหน้าที่ให้บริการแก่ระบบภายนอกในการเรียกใช้ข้อมูลจาก HRi โดย Odin API จำแนกออกตามลักษณะข้อมูลและการนำไปใช้งาน ได้ดังนี้ 
      
- Information
  1. ข้อมูลบุคลากร: Personal Data
    -   [1.1 Personal Information](https://github.com/MUIT-iDev/HRi/wiki/Personal-Information)
    -   [1.2 organization personal information]()
    -   [1.3 personal search]()
    -   [1.4 personal command]()
    -   [1.5 personal id]()
    -   [1.6 personal type]()
    -   [1.7 personal status]()
  2. ข้อมูลโครงสร้างองค์กร: Organization Data
    -   [2.1 organization MU]()
    -   [2.2 organization search]()
    -   [2.3 organization tree]()
    -   [2.4 organization family]()
    -   [2.5 organization faculty]()
    -   [2.6 organization parent]()
    -   [2.7 organization neighbor]()
    -   [2.8 organization child]()
    -   [2.9 organization job]()
  3. ข้อมูลระดับการศึกษา: Education Data
    -   [3.1 education information]()
  4. ข้อมูลการลา: Leave Data
    -   [4.1 leave transaction](https://github.com/MUIT-iDev/HRi/wiki/4.1-leave-transaction)
  5. ข้อมูลเลขที่คำสั่ง: Appointment Data]()
    -   [5.1 appointment transaction](https://github.com/MUIT-iDev/HRi/wiki/5.1-appointment-transaction)
  6. ข้อมูลเหตุการณ์บุคลากร: Action Data
    -   [6.1 action transaction](https://github.com/MUIT-iDev/HRi/wiki/6.1-action-transaction)
  7. ข้อมูลที่อยู่ของบุคลากร: Address Data
    -   [7.1 address information]()
  8. ข้อมูลติดต่อ: Communication Data
    -   [8.1 communication information]()
  9. ข้อมูลครอบครัวของบุคลากร: Family Data
    -   [9.1 family information]()
  10. ข้อมูลวันที่สำคัญของบุคลากร: Important Date Data
    -   [10.1 important date information]()
 11. ข้อมูลสัญญาของบุคลากร: Contract Data
    -   [11.1 contract information]()

## 2 HRi Odin API 
 Titan API ทำหน้าที่ให้บริการแก่ระบบข้อมูลต้นทางในการส่งผ่านข้อมูลที่มีการปรับปรุงเพิ่มเติมเข้ามาในระบบ HRi 
     