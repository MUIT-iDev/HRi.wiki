# Appointment Data: ข้อมูลเลขที่คำสั่ง

ข้อมูลประกาศคำสั่งของบุคลากร ซึ่งประกอบไปด้วย
- ประเภทของคำสั่ง
- เลขที่ประกาศ
- วันที่มีผล

โครงสร้างสำหรับการดึงข้อมูล appointment จะประกอบไปด้วย ส่วนของการส่งพารามิเตอร์ personalId ที่เป็นค่า HRi ID ของบุคลากร และฟิลด์ข้อมูลต่างๆ ที่ต้องการ โดยใช้เทคโนโลยี GraphQL ซึ่งผู้ใช้สามารถเลือกได้ว่าต้องการข้อมูลฟิลด์ใดบ้าง โดยมีรายละเอียดดังนี้


| Name | Description |
| --- | --- |
| dateOfIssue | วันที่ประกาศคำสั่งมีผล |
| referenceNumber | เลขที่ประกาศ |
| referencePoint | ค่าอ้างอิง |
| reason | รายละเอียด |
| appointmentType | ประเภทของคำสั่ง |
| tenureOfOffice | ชนิดของคำสั่ง [คำสั่งใหม่, แก้ไข, ยกเลิก] |
| evaluationType | ระดับการประเมิน |
| reasonType | ประเภทสาเหตุของคำสั่ง |
<hr />

> # appointment transaction API<br />
#### API ที่แสดงรายละเอียดประกาศคำสั่งของบุคลากร ตามฟิลด์ข้อมูลที่ผู้ใช้ร้องขอ ด้วย HRi ID ของบุคลากร
> ## วิธีการร้องขอ
<div width="100%"><table width="100%">
  <tr><td><b>Path</b></td><td><b>/titan/information/v1/personal_appointment</b></td></tr>
  <tr><td><b>Method</b></td><td><b>POST</b></td></tr>
  <tr><td><b>Query setting</b></td><td><b>Body: raw, Type: text</b></td></tr>
  <tr>
    <td><b>Query data</b></td>
    <td><div style="font-size: 16px">
<pre><code><strong><i>appointments</i>(personalId: "​</strong>personal_HRi_id​<strong>") {</strong> 
        dateOfIssue
        referenceNumber
        referencePoint
	reason
	appointmentType
	tenureOfOffice
	evaluationType
	reasonType 
<strong>}</strong></code></pre></div>
    </td>
  </tr>
</table></div>

> ## ตัวอย่างการร้องขอข้อมูล
<div width="100%"><table width="100%">
  <tr><td bgcolor="red"><b>Path</b></td><td>/titan/information/v1/personal_appointment</td></tr>
  <tr><td><b>Method</b></td><td>POST</td></tr>
  <tr><td><b>Query setting</b></td><td>Body: raw, Type: text</td></tr>
  <tr>
    <td><b>Query data</b></td>
    <td><div style="font-size: 16px">
<pre>appointments(personalId: "​2exxxxxyieo0bxxxxx") { 
        dateOfIssue
        referenceNumber
        referencePoint
	reason
	appointmentType
	tenureOfOffice
	evaluationType
	reasonType
}</code></pre></div>
    </td>
  </tr>
  <tr>
    <td><b>Return data</b></td>
    <td>
<div><pre><code>
{     
    "​<strong>processId</strong>​": "13442e37-xxxx-xxxx-xxxx-732bfaf3b08c",
    "<strong>​process</strong>​": "informationControl[personal_appointment]",
    "​<strong>status​</strong>​": true,
    "​<strong>message</strong>​​": null,
    "​<strong>exception​</strong>​": null,
    "<strong>​content​</strong>​": {
        "appointments": [
           {
                "dateOfIssue": "2018-11-15",
                "referenceNumber": "006/2561",
                "referencePoint": "0",
                "reason": "ลาคลอด",
                "appointmentType": "",
                "tenureOfOffice": "อื่นๆ",
                "evaluationType": "",
                "reasonType": ""
            },
            {
                "dateOfIssue": "2018-09-28",
                "referenceNumber": "1235/2561",
                "referencePoint": "0",
                "reason": null,
                "appointmentType": "",
                "tenureOfOffice": "คำสั่งใหม่",
                "evaluationType": "ดีเด่น",
                "reasonType": ""
            },
            {
                "dateOfIssue": "2017-06-20",
                "referenceNumber": "416/2560",
                "referencePoint": "0",
                "reason": "แต่งตั้งหน.คลินิกทันตกรรมจัดฟัน 7เมย60",
                "appointmentType": "",
                "tenureOfOffice": "คำสั่งใหม่",
                "evaluationType": "",
                "reasonType": ""
            },
            ...
        ]
    },
    "<strong>​​stepprocess</strong>​​": "",
    "<strong>​​processtime​</strong>​": {
        "Days": 0,
        "Hours": 0,
        "Minutes": 0,
        "Seconds": 1,
        "Milliseconds": 996
    }
}
</code></pre></div>
    </td>
    </td>
  </tr>
</table></div>

