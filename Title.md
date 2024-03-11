# Title: คำนำหน้าชื่อบุคลากร

ข้อมูลคำนำหน้าชื่อของบุคลากร ซึ่งประกอบไปด้วย
- id ของคำนำหน้าชื่อ
- คำนำหน้าชื่อ

โครงสร้างสำหรับการดึงข้อมูล title จะประกอบไปด้วย ประเภทของคำนำหน้าชื่อ โดยมีรายละเอียดดังนี้
- **Z** : คํานําหน้าชื่อ ตําแหน่งทางวิชาการ
- **S** : คํานําหน้าชื่อ ทางทหาร
- **V** : คํานําหน้าชื่อ วิชาชีพ
- **T** : คํานําหน้าชื่อ ราชทินนาม
- **-** : คํานําหน้าชื่อ สามัญ

| Name | Description |
| --- | --- |
| id | id ของคำนำหน้าชื่อ |
| name | คำนำหน้าชื่อ |
<hr />

> # Title API<br />
#### 
API ที่แสดงคำนำหน้าชื่อของบุคลากร ตามประเภทที่ผู้ใช้ร้องขอ ด้วย [Z, S, V, T, -]
> ## วิธีการร้องขอ
<div width="100%"><table width="100%">
  <tr><td><b>Path</b></td><td><b>/titan/masterData/v1/title</b></td></tr>
  <tr><td><b>Method</b></td><td><b>POST</b></td></tr>
  <tr><td><b>Query setting</b></td><td><b>Body: raw, Type: text</b></td></tr>
  <tr>
    <td><b>Query data</b></td>
    <td><div style="font-size: 16px">
<pre><code><strong>{</strong> 
        group: {string}
<strong>}</strong></code></pre></div>
    </td>
  </tr>
</table></div>

> ## ตัวอย่างการร้องขอข้อมูล
<div width="100%"><table width="100%">
  <tr><td bgcolor="red"><b>Path</b></td><td>/titan/masterData/v1/title
</td></tr>
  <tr><td><b>Method</b></td><td>POST</td></tr>
  <tr><td><b>Query setting</b></td><td>Body: raw, Type: text</td></tr>
  <tr>
    <td><b>Query data</b></td>
    <td><div style="font-size: 16px">
<pre>{
    group: "-"
}</pre></div>
    </td>
  </tr>
  <tr>
    <td><b>Return data</b></td>
    <td>
<div><pre><code>
{     
    "​<strong>processId</strong>​": "02f96a0a-xxxx-xxxx-xxxx-d5e8f0ff8ed1",
    "<strong>​process</strong>​":  "masterControl[title]",
    "​<strong>status​</strong>​": true,
    "​<strong>message</strong>​​": null,
    "​<strong>exception​</strong>​": null,
    "<strong>​content​</strong>​": [
        {
            "id": "ok",
            "name": "H.R.H"
        },
        ...
    ],
    "<strong>​​stepprocess</strong>​​": "",
    "<strong>​​processtime​</strong>​": {
        "Days": 0,
        "Hours": 0,
        "Minutes": 0,
        "Seconds": 0,
        "Milliseconds": 464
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