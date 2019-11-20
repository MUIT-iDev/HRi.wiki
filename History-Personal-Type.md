# History Personal Type: ประวัติข้อมูลประเภทบุคลากร

ประวัติข้อมูลประเภทของบุคลากร ซึ่งประกอบไปด้วย
 - ช่วงวันที่ข้อมูล
 - ประเภทของบุคลากร
 - ประเภทย่อยของบุคลากร

โครงสร้างสำหรับการดึงข้อมูล personal type จะประกอบไปด้วย ประเภทของข้อมูลที่ต้องการ ส่วนของการส่งพารามิเตอร์ personalId ที่เป็นค่า HRi ID ของบุคลากร และฟิลด์ข้อมูลต่างๆ ที่ต้องการ โดยใช้เทคโนโลยี GraphQL ซึ่งผู้ใช้สามารถเลือกได้ว่าต้องการข้อมูลฟิลด์ใดบ้าง โดยมีรายละเอียดดังนี้


| Name | Description |
| --- | --- |
| startDate | วันที่เริ่มใช้ข้อมูลชุดนี้ ในรูปแบบ ปีค.ศ-เดือน-วัน **ตัวอย่าง** 2018-01-31 |
| endDate | วันที่สิ้นสุดการใช้ข้อมูลชุดนี้ ในรูปแบบ ปีค.ศ-เดือน-วัน **ตัวอย่าง** 2018-01-31 |
| group | ประเภทของบุคลากร |
| subGroup | ประเภทย่อยของบุคลากร |
<hr />

> # History Personal type API<br />
#### 
API ที่แสดงรายละเอียดประเภทของบุคลากรทั้งหมด จากประเภทล่าสุดย้อนไป ตามฟิลด์ข้อมูลที่ผู้ใช้ร้องขอ ด้วย HRi ID ของบุคลากร
> ## วิธีการร้องขอ
<div width="100%"><table width="100%">
  <tr><td><b>Path</b></td><td><b>/titan/history/v1/personal_type</b></td></tr>
  <tr><td><b>Method</b></td><td><b>POST</b></td></tr>
  <tr><td><b>Query setting</b></td><td><b>Body: raw, Type: text</b></td></tr>
  <tr>
    <td><b>Query data</b></td>
    <td><div style="font-size: 16px">
<pre><code><strong><i>types</i>(personalId: "​</strong>personal_HRi_id​<strong>") {</strong> 
        startDate
        endDate
        group
	subGroup
<strong>}</strong></code></pre></div>
    </td>
  </tr>
</table></div>

> ## ตัวอย่างการร้องขอข้อมูล
<div width="100%"><table width="100%">
  <tr><td bgcolor="red"><b>Path</b></td><td>/titan/history/v1/personal_type
</td></tr>
  <tr><td><b>Method</b></td><td>POST</td></tr>
  <tr><td><b>Query setting</b></td><td>Body: raw, Type: text</td></tr>
  <tr>
    <td><b>Query data</b></td>
    <td><div style="font-size: 16px">
<pre>types(personalId: "​2exxxxxyieo0bxxxxx") { 
        startDate
        endDate
        group
	subGroup
}</code></pre></div>
    </td>
  </tr>
  <tr>
    <td><b>Return data</b></td>
    <td>
<div><pre><code>
{     
    "​<strong>processId</strong>​": "02f96a0a-xxxx-xxxx-xxxx-d5e8f0ff8ed1",
    "<strong>​process</strong>​":  "informationControl[personal_type]",
    "​<strong>status​</strong>​": true,
    "​<strong>message</strong>​​": null,
    "​<strong>exception​</strong>​": null,
    "<strong>​content​</strong>​": {
        "types": [
            {
                "startDate": "2001-10-01",
                "endDate": "9999-01-01",
                "group": "พนักงานวิทยาลัย",
                "subGroup": "พว.ประจำ-สนับสนุน"
            },
            {
                "startDate": "1998-10-01",
                "endDate": "2001-09-30",
                "group": "พนักงานส่วนงาน",
                "subGroup": "พร.ชั่วคราว-วิชาชีพ"
            }
        ]
    },
    "<strong>​​stepprocess</strong>​​": "",
    "<strong>​​processtime​</strong>​": {
        "Days": 0,
        "Hours": 0,
        "Minutes": 0,
        "Seconds": 1,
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