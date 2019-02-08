### HRi REST API Guidelines (การใช้งาน HRi API)
# เริ่มต้นใช้งาน

### การลงทะเบียนขอรับ API Key 
   ระบบที่ต้องการใช้ HRI APIs สามารถดำเนินการลงทะเบียนขอรับ API Key ตามขั้นตอน ดังนี้
 1. ติดต่อขอลงทะเบียนเพื่อรับ API Key กับทีมผู้พัฒนาระบบ HRi โดยระบุข้อมูลต่างๆ ประกอบด้วย
     * ชื่อระบบ 
     * ชื่อผู้ดูแลระบบ 
     * IP Address ของเครื่องขอใช้บริการ
 2. รับ API Key เพื่อนำไปเรียกใช้ HRi APIs [(ดูวิธีเรียกใช้ HRi APIs)](#วิธีการเรียกใช้-hri-api) 

 [ช่องทางการติดต่อลงทะเบียนขอรับ API Key [MUIT-IDEV](https://muit-idev.mahidol.ac.th/?page_id=686)]

### API Endpoints
   HRi API ต้อง Request ด้วย URL ที่มีรูปแบบดังนี้:<br/>
     `https://{hri-domain}/{odin/titan}/ `

   **Titan API Endpoints:**<br/>
     `https://{hri-domain}/titan/{class}/{versionNo}/{method}  `

   **Odin API Endpoints:**<br/>
      -

### วิธีการเรียกใช้ HRi API

วิธีการเรียกใช้ HRi API (โดยใช้ Access Token) มีขั้นตอนดังนี้</br>
1. ใช้ API Key ([ที่ลงทะเบียน](#การลงทะเบียนขอรับ-api-key))  Authorize เพื่อขอ Access Token ผ่าน URL: `https://jwt.mahidol.ac.th/v1/access/API_Key` 

    ตัวอย่าง:
 
   `https://jwt.mahidol.ac.th/v1/access/xxxxxxxxxx ` 

2. ระบุ Access Token ไว้ในส่วน Header ของ URL: HRi APIs เพื่อ Verify การเรียกใช้ข้อมูลจากระบบ HRi

**HRI API Flow Diagram:**

 ![](https://raw.githubusercontent.com/MUIT-iDev/HRi/master/source/images/HRi%20System%20get%20data%20process-Page-1%20for%20App.jpg)