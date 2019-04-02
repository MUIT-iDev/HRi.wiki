# Image Content: ข้อมูลรูปภาพ

ข้อมูลรูปภาพ ซึ่งประกอบไปด้วย
- รหัสรูปภาพ
- ข้อมูลรูปภาพ

โดยมีรายละเอียดดังนี้

| Name | Description |
| --- | --- |
| id | รหัสของรูปภาพ |
| content | ข้อมูลรูปภาพ ในรูปแบบ data base64 |

<hr />

> # Image Content API<br />
#### API ที่แสดงข้อมูลรูปภาพ
> ## วิธีการร้องขอ
<div width="100%"><table width="100%">
  <tr><td><b>Path</b></td><td><b>/titan/information/v1/image_content</b></td></tr>
  <tr><td><b>Method</b></td><td><b>POST</b></td></tr>
  <tr><td valign="top"><b>Query setting</b></td><td><b>Body: raw, Type: text</b></td></tr>
  <tr>
    <td valign="top"><b>Query data</b></td>
    <td><div style="font-size: 16px">
<pre><code><strong>{ 
    id:</strong> "</strong>your_image_id<strong>"
}</strong></code></pre></div>
    </td>
  </tr>
</table></div>

> ## ตัวอย่างการร้องขอข้อมูล
<div width="100%"><table width="100%">
  <tr><td bgcolor="red"><b>Path</b></td><td>/titan/information/v1/image_content</td></tr>
  <tr><td><b>Method</b></td><td>POST</td></tr>
  <tr><td valign="top"><b>Query setting</b></td><td>Body: raw, Type: text</td></tr>
  <tr>
    <td valign="top"><b>Query data</b></td>
    <td><div style="font-size: 16px">
<pre>{ 
    id: "c25913dc-xxxx-xxxx-xxxx-e49afc833a04"
}</code></pre></div>
    </td>
  </tr>
  <tr>
    <td valign="top"><b>Return data</b></td>
    <td>
<div><pre><code>
{     
    "​<strong>processId</strong>​": "4fcd47f5-xxxx-xxxx-xxxx-270e337dcc0d",
    "<strong>​process</strong>​": "informationControl[image_content]",
    "​<strong>status​</strong>​": true,
    "​<strong>message</strong>​​": null,
    "​<strong>exception​</strong>​": null,
    "<strong>​content​</strong>​": {
        "id": "c25913dc-xxxx-xxxx-xxxx-e49afc833a04",
        "content": "data:image/jpeg;base64,/9j/4AAQSkZJRgABAQAAAQABAAD/2wBDAAEBAQEBAQEBAQEBAQEBAQEBAQEBAQEBAQE....."
    },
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