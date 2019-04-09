# Search Personal Data by SAP ID: ค้นหาข้อมูลบุคลากรด้วย SAP ID

ข้อมูลบุคลากร ซึ่งประกอบไปด้วย
- ชื่อ-นามสกุล ภาษาไทย
- ชื่อ-นามสกุล ภาษาอังกฤษ
- ตำแหน่ง

การค้นหาข้อมูลบุคลากรด้วยการส่งพารามิเตอร์ที่เป็น SAP ID และรหัสต้นทางของข้อมูล SAP ได้แก่
- MU: SAP ส่วนกลาง (มหิดล ศาลายา)
- DT: SAP คณะทันตแพทยศาสตร์
- RA: SAP คณะแพทยศาสตร์โรงพยาบาลรามาธิบดี
- SI: SAP คณะแพทยศาสตร์ศิริราชพยาบาล
<br />โดยมีรายละเอียดข้อมูลที่ส่งกลับ ดังนี้

| Name | Description |
| --- | --- |
| personalId | รหัสของบุคลากร มีรูปแบบข้อมูลเป็น string 18 หลัก ประกอบด้วยตัวเลขและตัวอักษรภาษาอังกฤษ |
| sapId | รหัสของบุคลากร จากระบบ SAP |
| firstName | ชื่อ ภาษาไทย |
| lastName | นามสกุล ภาษาไทย |
| firstNameEn | ชื่อ ภาษาอังกฤษ |
| lastNameEn | นามสกุล ภาษาอังกฤษ |
| position | ชื่อตำแหน่ง |

<hr />

> # Search Personal Data by SAP ID API<br />
#### API ที่ใช้ค้นหาข้อมูลบุคลากร ด้วย SAP ID และรหัสต้นทางข้อมูล และแสดงข้อมูลเป็น list ที่ได้จากการค้นหา
> ## วิธีการร้องขอ
<div width="100%"><table width="100%">
  <tr><td><b>Path</b></td><td><b>/titan/tools/v1/search_person</b></td></tr>
  <tr><td><b>Method</b></td><td><b>POST</b></td></tr>
  <tr><td><b>Query setting</b></td><td><b>Body: raw, Type: text</b></td></tr>
  <tr><td><b>Query data</b></td><td>
  <pre><code><strong>{
   sapId:</strong> ["sap_id_1", "sap_id_2", ...],
   <strong>source:</strong> "source_code"
<strong>}</strong>
  </pre></code></td></tr>
</table></div>

> ## ตัวอย่างการร้องขอข้อมูล
<div width="100%"><table width="100%">
  <tr><td bgolor="red"><b>Path</b></td><td>/titan/tools/v1/search_person</td></tr>
  <tr><td><b>Method</b></td><td>POST</td></tr>
  <tr><td><b>Query setting</b></td><td>Body: raw, Type: text</td></tr>
  <tr>
    <td><b>Query data</b></td>
    <td><div style="font-size: 16px">
<pre>
{
     sapId: ["0123456789", "0987654321"],
     source: "MU"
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
            "personalId": "xxxxxxf99indxxxxxx",
            "sapId": "0123456789",
            "firstName": "ดวงใจ",
            "lastName": "ภุมริน",
            "firstNameEn": "DONGJAI",
            "lastNameEn": "PUMRIN",
            "position": "อาจารย์"
        },
        {
            "personalId": "xxxxxxr0xv0ixxxxxx",
            "sapId": "0987654321",
            "firstName": "บุษบา",
            "lastName": "รำไพ",
            "firstNameEn": "BUSSABA",
            "lastNameEn": "RUMPAI",
            "position": "ผู้ช่วยศาสตราจารย์"
        }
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