### HRi REST API Guidelines (การใช้งาน HRi API)
# เริ่มต้นใช้งาน

### การลงทะเบียนขอรับ API Key 
   ระบบที่ต้องการใช้ HRI APIs สามารถดำเนินการลงทะเบียนขอรับ API Key ตามขั้นตอน ดังนี้
 1. ติดต่อขอลงทะเบียนเพื่อรับ API Key กับทีมผู้พัฒนาระบบ HRi โดยระบุข้อมูลต่างๆ ประกอบด้วย
     * ชื่อระบบ 
     * ชื่อผู้ดูแลระบบ 
     * IP Address ของเครื่องขอใช้บริการ
 2. รับ API Key เพื่อนำไปเรียกใช้ HRi API ([ดูวิธีเรียกใช้ HRi API](#วิธีการเรียกใช้-hri-api))

 [ช่องทางการติดต่อลงทะเบียนขอรับ API Key [MUIT-IDEV](https://muit-idev.mahidol.ac.th/?page_id=686)]

### API Endpoints
   HRi API ต้อง Request ด้วย URL ที่มีรูปแบบดังนี้:<br/>
     `{base_URL}/{odin|titan}/ `

   **Titan API Endpoints:**<br/>
     `{base_URL}/titan/{class}/{versionNo}/{method}  `

   **Odin API Endpoints:**<br/>
     `{base_URL}/odin/{class}/{versionNo}/{method}  `

### วิธีการเรียกใช้ HRi API

วิธีการเรียกใช้ HRi API (โดยใช้ Access Token) มีขั้นตอนดังนี้</br>
1. ใช้ API Key ([ที่ลงทะเบียน](#การลงทะเบียนขอรับ-api-key))  Authorize เพื่อขอ Access Token ผ่าน URL:`https://jwt.mahidol.ac.th/v1/access/API_Key` 

    ##### ตัวอย่าง:

```http
   GET https://jwt.mahidol.ac.th/v1/access/xxxxxxxxx
```
2. ระบุ Access Token ไว้ในส่วน Header ของ URL: HRi APIs เพื่อ Verify การเรียกใช้ข้อมูลจากระบบ HRi

    ##### ตัวอย่าง:
    `การเรียก API สำหรับค้นหาข้อมูลบุคลกร ด้วยชื่อบุคลากรหรือตำแหน่ง:`
```http
   POST /titan/tools/v1/search_person

   Request Header:
      Authorization: Access_Token_Data

   Request body:
   {
      "positionId": "your_position_id",
      "firstName": "your_query_text",
      "lastName": "your_query_text",
      "firstNameEn": "your_query_text",
      "lastNameEn": "your_query_text"
   }
```


**Request API Flow Diagram:**

 ![](https://raw.githubusercontent.com/MUIT-iDev/HRi/master/source/images/HRi%20System%20get%20data%20process-Page-1%20for%20App.jpg)