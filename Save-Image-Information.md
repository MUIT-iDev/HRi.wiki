# Image Information: ปรับปรุงข้อมูลรูปภาพของบุคลากร

การส่งผ่านข้อมูลรูปภาพของบุคลากรที่มีการปรับปรุงเพิ่มเติม โดยระบุแหล่งของต้นทางด้วย token id ที่ทางผู้ดูแลระบบ HRi สร้างให้ และรายการข้อมูลที่ต้องการปรับปรุง โดยมีรายละเอียดฟิลด์ข้อมูล ดังนี้

| Name | Description |
| --- | --- |
| token | รหัสของแหล่งข้อมูลต้นทางที่ทางผู้ดูแลระบบ HRi สร้างให้ |
| data | รายการข้อมูลที่ต้องการปรับปรุง โดยโครงสร้างเป็นลิสต์รายการ และรายละเอียดข้อมูลที่จะส่ง |
| personalId | <i>ข้อมูลภายในลิสต์รายการ</i> มีรูปแบบข้อมูลเป็น string 18 หลัก ประกอบด้วยตัวเลขและตัวอักษรภาษาอังกฤษ |
| imageTypeId | <i>ข้อมูลภายในลิสต์รายการ</i> รหัสประเภทของรูปภาพ |
| mimeType | <i>ข้อมูลภายในลิสต์รายการ</i> มาตรฐานการสื่อสารของเอกสาร |
| fileSizeByte | <i>ข้อมูลภายในลิสต์รายการ</i> ขนาดของรูปภาพ หน่วยเป็นไบต์ |
| width | <i>ข้อมูลภายในลิสต์รายการ</i> ความกว้างของรูปภาพ หน่วยเป็นพิกเซล |
| height | <i>ข้อมูลภายในลิสต์รายการ</i> ความสูงของรูปภาพ หน่วยเป็นพิกเซล |
| extension | <i>ข้อมูลภายในลิสต์รายการ</i> นามสกุลรูปภาพ |
| content | <i>ข้อมูลภายในลิสต์รายการ</i> ไบนาลี่ของรูปภาพที่ได้จากการเข้ารหัสแบบ base64 มีรูปแบบเป็น data:image_mime_type;base64,image_base64 |

<hr />

> # Save Image Information API<br />
#### API ที่ใช้นำเข้าข้อมูลรูปภาพของบุคลากรที่มีการปรับปรุง เข้าสู่ระบบ HRi และแสดงผลลัพธ์ที่ได้กลับไปยังผู้ใช้งาน
> ## วิธีการนำเข้า
<div width="100%"><table width="100%">
  <tr><td><b>Path</b></td><td><b>/odin/image/v1/setData</b></td></tr>
  <tr><td><b>Method</b></td><td><b>POST</b></td></tr>
  <tr><td><b>Query setting</b></td><td><b>Body: raw, Type: text</b></td></tr>
  <tr><td><b>Query data</b></td><td>
  <pre><code><strong>{
   token:</strong> "your_system_token"
   <strong>data: [</strong>
      {
         <strong>personalId:</strong> "personal_HRi_id",
         <strong>imageTypeId:</strong> "image_type_code",
         <strong>mimeType:</strong> "image_mime_type",
         <strong>fileSizeByte:</strong> "image_file_size",
         <strong>width:</strong> "image_width",
         <strong>height:</strong> "image_height",
         <strong>extension:</strong> "image_file_extension",
         <strong>content:</strong> "data:image_mime_type;base64,image_base64"
      },
      .....
<strong>   ]
}</strong>
  </pre></code></td></tr>
</table></div>

> ## ตัวอย่างการนำเข้าข้อมูล
<div width="100%"><table width="100%">
  <tr><td bgolor="red"><b>Path</b></td><td>/odin/image/v1/setData</td></tr>
  <tr><td><b>Method</b></td><td>POST</td></tr>
  <tr><td><b>Query setting</b></td><td>Body: raw, Type: text</td></tr>
  <tr>
    <td><b>Query data</b></td>
    <td><div style="font-size: 16px">
<pre>
{
   token: "8d1xxx-xxxx-xxa9235c",
   data: [
      {
         personalId: "2exxxxxyieo0bxxxxx",
         imageTypeId: "ca",
         mimeType: "image/jpeg",
         fileSizeByte: "40831",
         width: "357",
         height: "425",
         extension: "jpg",
         content: "data:image/jpeg;base64,/9j/4AAQSkZJRgABAQAAAQABAA...."
      },
      {
         personalId: "2exxxxxyieo0bxxxxx",
         imageTypeId: "ba",
         mimeType: "image/jpeg",
         fileSizeByte: "56789",
         width: "700",
         height: "1000",
         extension: "jpg",
         content: "data:image/jpeg;base64,/9j/2luZyBJSkcgSlBFRyB2...."
      },
      .....
   ]
}</code></pre></div>
    </td>
  </tr>
  <tr>
    <td><b>Return data</b></td>
    <td>
<div><pre><code>
{
    "processId": "8c4dfb86-xxxx-xxxx-xxxx-4e4366d66492",
    "process": "imageControl[setData]",
    "status": true,
    "message": null,
    "exception": null,
    "content": [
        {
            "personalId": "2exxxxxyieo0bxxxxx",
            "imageId": "1cc2e4c3-xxxx-xxxx-xxxx-0148f1d439ac",
            "imageTypeId": "ca"
        },
        {
            "personalId": "2exxxxxyieo0bxxxxx",
            "imageId": "722e01a9-xxxx-xxxx-xxxx-16930456473f",
            "imageTypeId": "ba"
        }
    ],
    "stepprocess": "",
    "processtime": {
        "Days": 0,
        "Hours": 0,
        "Minutes": 0,
        "Seconds": 1,
        "Milliseconds": 604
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
  <tr><td><b>content</b></td><td>ข้อมูลที่ได้จากการนำเข้าระบบ</td></tr>
  <tr><td><b>stepprocess</b></td><td>ลำดับการทำงานของระบบ</td></tr>
  <tr><td><b>processtime</b></td><td>ระยะเวลาการทำงานของระบบ แยกเป็น จำนวนวัน ชั่วโมง นาที วินาที และมิลลิวินาที</td></tr>
</table>
</div>