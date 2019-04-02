# Image Type: ประเภทของข้อมูลรูปภาพ

ประเภทของข้อมูลรูปภาพ ซึ่งประกอบไปด้วย
- รหัสประเภท
- ชื่อประเภท

โดยมีรายละเอียดดังนี้


| Name | Description |
| --- | --- |
| id| รหัสประเภทของรูปภาพ |
| name| ชื่อประเภทของรูปภาพ |

<hr />

> # Image Type API<br />
#### API ที่แสดงลิสต์รายการข้อมูลประเภทรูปภาพ
> ## วิธีการร้องขอ
<div width="100%"><table width="100%">
  <tr><td><b>Path</b></td><td><b>/titan/masterData/v1/image_type</b></td></tr>
  <tr><td><b>Method</b></td><td><b>POST</b></td></tr>
</table></div>

> ## ตัวอย่างการร้องขอข้อมูล
<div width="100%"><table width="100%">
  <tr><td bgcolor="red"><b>Path</b></td><td>/titan/masterData/v1/image_type</td></tr>
  <tr><td><b>Method</b></td><td>POST</td></tr>
  <tr>
    <td><b>Return data</b></td>
    <td>
<div><pre><code>
{     
    "​<strong>processId</strong>​": "4fcd47f5-xxxx-xxxx-xxxx-270e337dcc0d",
    "<strong>​process</strong>​": "masterControl[image_type]",
    "​<strong>status​</strong>​": true,
    "​<strong>message</strong>​​": null,
    "​<strong>exception​</strong>​": null,
    "<strong>​content​</strong>​": [
        {
            "id": "ba",
            "name": "ทางการ"
        },
        {
            "id": "ca",
            "name": "ไม่ทางการ"
        },
        {
            "id": "da",
            "name": "บัตรขาว"
        }
    ],
    "<strong>​​stepprocess</strong>​​": "",
    "<strong>​​processtime​</strong>​": {
        "Days": 0,
        "Hours": 0,
        "Minutes": 0,
        "Seconds": 0,
        "Milliseconds": 955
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