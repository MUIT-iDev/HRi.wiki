# Image Information: ข้อมูลรูปภาพของบุคลากร

ข้อมูลรูปภาพของบุคลากร ซึ่งประกอบไปด้วย
 - รหัสบุคลากร
 - MIME types
 - ประเภทของรูปภาพ
 - ขนาดของรูปภาพ
 - นามสกุลของรูปภาพ

โครงสร้างสําหรับการดึงข้อมูล image จะประกอบไปด้วย ส่วนของการส่งพารามิเตอร์ personalId ที่เป็นค่า HRi ID ของบุคลากร และฟิลด์ข้อมูลต่างๆ ที่ต้องการ โดยใช้ เทคโนโลยี GraphQL ซึ่งผู้ใช้สามารถเลือกได้ว่าต้องการข้อมูลฟิลด์ใดบ้าง โดยมีรายละเอียดดังนี้

| Name | Description |
| --- | --- |
| personalId | รหัสของบุคลากร มีรูปแบบข้อมูลเป็น HRi ID |
| imageId | รหัสของรูปภาพ มีรูปแบบข้อมูลเป็น GUID |
| imageType | ประเภทของรูปภาพ |
| mimeType | มาตรฐานการสื่อสารของเอกสาร |
| fileSizeByte | ขนาดของรูปภาพ หน่วยเป็นไบต์ |
| width | ความกว้างของรูปภาพ หน่วยเป็นพิกเซล |
| height | ความสูงของรูปภาพ หน่วยเป็นพิกเซล|
| extension | นามสกุลรูปภาพ |

<hr />

> # Image Information API<br />
#### API ที่แสดงรายละเอียดข้อมูลรูปภาพของบุคลากร ตามฟิลด์ข้อมูลที่ผู้ใช้ร้องขอ ด้วย HRi ID ของบุคลากร
> ## วิธีการร้องขอ
<div width="100%"><table width="100%">
  <tr><td><b>Path</b></td><td><b>/titan/information/v1/image_data</b></td></tr>
  <tr><td><b>Method</b></td><td><b>POST</b></td></tr>
  <tr><td valign="top"><b>Query setting</b></td><td><b>Body: raw, Type: text</b></td></tr>
  <tr>
    <td valign="top"><b>Query data</b></td>
    <td><div style="font-size: 16px">
<pre><code><strong><i>images</i>(personalId: "​</strong>personal_HRi_id​<strong>") {</strong> 
    personalId
    imageId
    imageType
    mimeType
    fileSizeByte
    width
    height
    extension
<strong>}</strong></code></pre></div>
    </td>
  </tr>
</table></div>

> ## ตัวอย่างการร้องขอข้อมูล
<div width="100%"><table width="100%">
  <tr><td><b>Path</b></td><td>/titan/information/v1/image_data</td></tr>
  <tr><td><b>Method</b></td><td>POST</td></tr>
  <tr><td valign="top"><b>Query setting</b></td><td>Body: raw, Type: text</td></tr>
  <tr>
    <td valign="top"><b>Query data</b></td>
    <td><div style="font-size: 16px">
<pre>images(personalId: "​2exxxxxyieo0bxxxxx") { 
    personalId
    imageId
    imageType
    mimeType
    fileSizeByte
    width
    height
    extension
}</code></pre></div>
    </td>
  </tr>
  <tr>
    <td valign="top"><b>Return data</b></td>
    <td>
<div><pre><code>
{     
    "​<strong>processId</strong>​": "4ea3d54a-xxxx-xxxx-xxxx-f2ff821c9be7",
    "<strong>​process</strong>​": "informationControl[image_data]",
    "​<strong>status​</strong>​": true,
    "​<strong>message</strong>​​": null,
    "​<strong>exception​</strong>​": null,
    "<strong>​content​</strong>​": {
        "images": [
            {
                "personalId": "2exxxxxyieo0bxxxxx",
                "imageId": "a02c290e-xxxx-xxxx-xxxx-fc0a77142ef9",
                "imageType": "บัตรขาว",
                "mimeType": "image/jpeg",
                "fileSizeByte": "31460",
                "width": "364",
                "height": "504",
                "extension": "jpg"
            },
            {
                "personalId": "2exxxxxyieo0bxxxxx",
                "imageId": "fd4af040-xxxx-xxxx-xxxx-356cff9f157f",
                "imageType": "ไม่ทางการ",
                "mimeType": "image/jpeg",
                "fileSizeByte": "40831",
                "width": "357",
                "height": "425",
                "extension": "jpg"
            },
            {
                "personalId": "2exxxxxyieo0bxxxxx",
                "imageId": "c25913dc-xxxx-xxxx-xxxx-e49afc833a04",
                "imageType": "ทางการ",
                "mimeType": "image/jpeg",
                "fileSizeByte": "216121",
                "width": "1000",
                "height": "1000",
                "extension": "jpg"
            }
        ]
    },
    "<strong>​​stepprocess</strong>​​": "",
    "<strong>​​processtime​</strong>​": {
        "Days": 0,
        "Hours": 0,
        "Minutes": 0,
        "Seconds": 1,
        "Milliseconds": 397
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