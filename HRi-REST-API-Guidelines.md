# Table of contents
### [Getting Started](https://github.com/MUIT-iDev/HRi/wiki/Getting-Started)
### [HRi APIs](https://github.com/MUIT-iDev/HRi/wiki/HRI-APIs)
* [Titan API](https://github.com/MUIT-iDev/HRi/wiki/HRI-APIs)
* [Odin API](https://github.com/MUIT-iDev/HRi/wiki/HRI-APIs)

-------------
### HRi REST API Guidelines (การใช้งาน HRi API)
# เริ่มต้นใช้งาน

### การลงทะเบียนขอรับ API Key
   ระบบที่ต้องการใช้ HRI API สามารถดำเนินขอรับ API Key การตามขั้นตอน ดังนี้
 1. ติดต่อขอลงทะเบียนเพื่อรับ API Key กับทีมผู้พัฒนาระบบ HRi โดยระบุข้อมูลต่างๆ สำหรับลงทะเบียน ดังนี้
     * ชื่อระบบ 
     * ชื่อผู้ดูแลระบบ 
     * IP Address ของเครื่องขอใช้บริการ

 2. ช่องทางการติดต่อ [MUIT-IDEV](https://muit-idev.mahidol.ac.th/?page_id=686)

### API Endpoints
   HRi API ต้อง Request ด้วย URL ที่มีรูปแบบดังนี้:<br/>
     `https://hri-i.mahidol.ac.th/{odin/titan}/ `

   **Titan API Endpoints:**<br/>
     `https://hri-i.mahidol.ac.th/titan/{class}/{versionNo}/{method}  `

   **Odin API Endpoints:**<br/>
      -

### วิธีการเรียกใช้ HRi API (โดยใช้ Access Token) 
1. ใช้ API Key ในการ Authorize เพื่อขอ Access Token ผ่าน URL: `https://jwt.mahidol.ac.th/v1/access/API_Key`

    ตัวอย่าง:
 
   `https://jwt.mahidol.ac.th/v1/access/xxxxxxxxxx ` 

2. ระบุ Access Token ไว้ในส่วน Header ของ URL: HRi APIs เพื่อ Verify การเรียกใช้ข้อมูลจากระบบ HRi

**HRI API Flow Diagram:**

 ![](https://raw.githubusercontent.com/MUIT-iDev/HRi/master/source/images/HRi%20System%20get%20data%20process-Page-1%20for%20App.jpg)

# HRi APIs
 HRI APIs แบ่งเป็นออกเป็น 2 ส่วนตามลักษณะการทำงาน
1. **HRi Odin API** ส่วนของการเรียกใช้ข้อมูลจากระบบ HRi  
2. **HRi Titan API** ส่วนของการส่งผ่านข้อมูลต้นทางเข้ามาปรับปรุงในระบบ HRi


## 1 HRi Odin API 
 ทำหน้าที่ให้บริการแก่ระบบภายนอกในการเรียกใช้ข้อมูลจาก HRi โดย Odin API จำแนกออกตามลักษณะข้อมูลและการนำไปใช้งาน ได้ดังนี้ 
      
      1.1 Information

      1.2 MasterData

      1.3 Tool

## 2 HRi Titan API 
 ทำหน้าที่ให้บริการแก่ระบบข้อมูลต้นทางในการส่งผ่านข้อมูลที่มีการปรับปรุงเพิ่มเติมเข้ามาในระบบ HRi 
     

   