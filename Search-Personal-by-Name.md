# Search Personal by Name: ค้นหาข้อมูลบุคลากรด้วยชื่อหรือนามสกุล

ข้อมูลบุคลากร ซึ่งประกอบไปด้วย
- ชื่อ-นามสกุล ภาษาไทย
- ชื่อ-นามสกุล ภาษาอังกฤษ
- ชื่อส่วนงาน ภาษาไทย
- ชื่อส่วนงาน ภาษาอังกฤษ

| Name | Description |
| --- | --- |
| personalId | รหัสของบุคลากร มีรูปแบบข้อมูลเป็น string 18 หลัก ประกอบด้วยตัวเลขและตัวอักษรภาษาอังกฤษ |
| firstName | ชื่อ ภาษาไทย |
| lastName | นามสกุล ภาษาไทย |
| firstNameEn | ชื่อ ภาษาอังกฤษ |
| lastNameEn | นามสกุล ภาษาอังกฤษ |
| department | ชื่อส่วนงาน ภาษาไทย |
| departmentEn | ชื่อส่วนงาน ภาษาอังกฤษ |

<hr />

> # Search Personal by Name API<br />
#### API ที่ใช้ค้นหาข้อมูลบุคลากร ด้วยชื่อหรือนามสกุล และแสดงข้อมูลเป็น list ที่ได้จากการค้นหา
> ## วิธีการร้องขอ
<div width="100%"><table width="100%">
  <tr><td><b>Path</b></td><td><b>/titan/tools/v1/search_person_with_department</b></td></tr>
  <tr><td><b>Method</b></td><td><b>POST</b></td></tr>
  <tr><td><b>Query setting</b></td><td><b>Body: raw, Type: text</b></td></tr>
  <tr><td><b>Query data</b></td><td>
  <pre><code><strong>{
   firstName:</strong> "your_query_text",
   <strong>lastName:</strong> "your_query_text"
<strong>}</strong>
  </pre></code></td></tr>
</table></div>

> ## ตัวอย่างการร้องขอข้อมูล
<div width="100%"><table width="100%">
  <tr><td bgolor="red"><b>Path</b></td><td>/titan/tools/v1/search_person_with_department</td></tr>
  <tr><td><b>Method</b></td><td>POST</td></tr>
  <tr><td><b>Query setting</b></td><td>Body: raw, Type: text</td></tr>
  <tr>
    <td><b>Query data</b></td>
    <td><div style="font-size: 16px">
<pre>
{
     firstName: "ก"
}</code></pre></div>
    </td>
  </tr>
  <tr>
    <td><b>Return data</b></td>
    <td>
<div><pre><code>
{     
    "​<strong>processId</strong>​": "3fcfa6d8-xxxx-xxxx-xxxx-5894f5286728",
    "<strong>​process</strong>​": "toolsControl[search_person]",
    "​<strong>status​</strong>​": true,
    "​<strong>message</strong>​​": null,
    "​<strong>exception​</strong>​": null,
    "<strong>​content​</strong>​": [
        {
            "personalId": "xxxxxxuvlxfnxxxxxx",
            "firstName": "กาย",
            "lastName": "มณี",
            "firstNameEn": "KAAY",
            "lastNameEn": "MANEE",
            "department": "คณะสาธารณสุขศาสตร์",
            "departmentEn": "Faculty of Public Health"
        },
        {
            "personalId": "xxxxx5oxxqu68xxxxx",
            "firstName": "เอก",
            "lastName": "วิจัย",
            "firstNameEn": "AKE",
            "lastNameEn": "WIJAI",
            "department": "วิทยาเขตกาญจนบุรี",
            "departmentEn": "Mahidol University, Kanchanaburi Campus"
        },
        {
            "personalId": "xxxxxx27db1jxxxxxx",
            "firstName": "ปกร",
            "lastName": "อกิระ",
            "firstNameEn": "Pakorn",
            "lastNameEn": "Akira",
            "department": "คณะวิศวกรรมศาสตร์",
            "departmentEn": "Faculty of Engineering"
        },
        …..
    ],
    "<strong>​​stepprocess</strong>​​": "",
    "<strong>​​processtime​</strong>​": {
        "Days": 0,
        "Hours": 0,
        "Minutes": 0,
        "Seconds": 0,
        "Milliseconds": 726
    }
}
</code></pre></div>
    </td>
    </td>
  </tr>
</table></div>

> ## รายละเอียดฟิลด์ข้อมูลที่คืนกลับจากระบบ
<div width="100%"><table width="100%">
  <tr><td><b>processId</b></td><td>รหัสการทำงาน</td></tr>
  <tr><td><b>process</b></td><td>ชื่อ interface ฟังก์ชันในการทำงาน</td></tr>
  <tr><td><b>status</b></td><td>สถานะการทำงาน [true: ทำงานถูกต้อง, false: การทำงานผิดพลาด]</td></tr>
  <tr><td><b>message</b></td><td>ข้อความหรือรหัสข้อผิดพลาดจากระบบ</td></tr>
  <tr><td><b>exception</b></td><td>ข้อผิดพลาดที่เกิดขึ้น</td></tr>
  <tr><td><b>content</b></td><td>ข้อมูลที่ร้องขอจากระบบ</td></tr>
  <tr><td><b>stepprocess</b></td><td>ลำดับการทำงานของระบบ</td></tr>
  <tr><td><b>processtime</b></td><td>ระยะเวลาการทำงานของระบบ แยกเป็น จำนวนวัน ชั่วโมง นาที วินาที และมิลลิวินาที</td></tr>
</table>
</div>