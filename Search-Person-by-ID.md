# Search Personal Data by ID: ค้นหาข้อมูลบุคลากรด้วย ID

ข้อมูลบุคลากร ซึ่งประกอบไปด้วย
- รหัสบุคลากร

การค้นหาข้อมูลบุคลากรด้วยการส่งพารามิเตอร์ที่เป็นลิสต์ของ ID และรหัสต้นทางของข้อมูล SAP ได้แก่
- MU: SAP ส่วนกลาง (มหิดล ศาลายา)
- DT: SAP คณะทันตแพทยศาสตร์
- RA: SAP คณะแพทยศาสตร์โรงพยาบาลรามาธิบดี
- SI: SAP คณะแพทยศาสตร์ศิริราชพยาบาล
<br />โดยมีรายละเอียดข้อมูลที่ส่งกลับ ดังนี้

| Name | Description |
| --- | --- |
| refNo | เลขที่อ้างอิงชุดข้อมูล |
| personalId | รหัสของบุคลากร มีรูปแบบข้อมูลเป็น string 18 หลัก ประกอบด้วยตัวเลขและตัวอักษรภาษาอังกฤษ |

<hr />

> # Search Personal Data by ID API<br />
#### API ที่ใช้ค้นหาข้อมูลบุคลากร ด้วย ID ในรูปแบบต่างๆ พร้อมกับเลขที่อ้างอิงชุดข้อมูล และแสดงข้อมูลเป็น list ที่ได้จากการค้นหา
> ## วิธีการร้องขอ
<div width="100%"><table width="100%">
  <tr><td><b>Path</b></td><td><b>/titan/tools/v1/find_staff</b></td></tr>
  <tr><td><b>Method</b></td><td><b>POST</b></td></tr>
  <tr><td><b>Query setting</b></td><td><b>Body: raw, Type: text</b></td></tr>
  <tr><td><b>Query data</b></td><td>
  <pre><code><strong>{
   people: [</strong>
      {
         <strong>pid:</strong> ["personal_id", .....],
         <strong>sap:</strong> [
            { 
               <strong>id:</strong> "sap_id",
               <strong>source:</strong> "source_code"
            },
            .....
         ],
         <strong>passport:</strong> ["passport", .....],
         <strong>refNo:</strong> "reference_no"
      },
      .....
   <strong>]
}</strong></code></pre></td></tr>
</table></div>

> ## ตัวอย่างการร้องขอข้อมูล
<div width="100%"><table width="100%">
  <tr><td bgolor="red"><b>Path</b></td><td>/titan/tools/v1/find_staff</td></tr>
  <tr><td><b>Method</b></td><td>POST</td></tr>
  <tr><td><b>Query setting</b></td><td>Body: raw, Type: text</td></tr>
  <tr>
    <td><b>Query data</b></td>
    <td><div style="font-size: 16px">
<pre>
{
   people: [
      {
         pid: ["1-2345-6789-01-2"],
         refNo: "1"
      },
      {
         sap: [
            { 
               id: "12345678",
               source: "MU"
            },
         ],
         refNo: "2"
      }
   ]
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
            "refNo": "1",
            "personalId": [
                "xxxxxxtkf3itxxxxxx"
            ]
        },
        {
            "refNo": "2",
            "personalId": [
                "xxxxxx5tsuzbxxxxxx"
            ]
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