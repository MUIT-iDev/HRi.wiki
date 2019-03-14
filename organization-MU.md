# Organization Data: ข้อมูลโครงสร้างองค์กร

ข้อมูลโครงสร้างองค์กร ซึ่งประกอบไปด้วย
- ชื่อส่วนงาน
- รหัสส่วนงาน

โครงสร้างสำหรับการดึงข้อมูล organization จะประกอบไปด้วย ประเภทของข้อมูลที่ต้องการ ส่วนของการส่งพารามิเตอร์ organizationId ที่เป็นค่า HRi ID ของส่วนงานนั้น และฟิลด์ข้อมูลต่างๆ ที่ต้องการ โดยใช้เทคโนโลยี GraphQL ซึ่งผู้ใช้สามารถเลือกได้ว่าต้องการข้อมูลฟิลด์ใดบ้าง โดยมีรายละเอียดดังนี้


| Name | Description |
| --- | --- |
| organizationId| รหัสส่วนงาน มีรูปแบบข้อมูลเป็น HRi ID |
| name| ชื่อส่วนงาน |
| fullname_TH| ชื่อเต็มส่วนงาน ภาษาไทย |
| fullname_EN| ชื่อเต็มส่วนงาน ภาษาอังกฤษ |

<hr />

> # organization MU API<br />
#### API ที่แสดงข้อมูลโครงสร้างส่วนงานทั้งหมดที่อยู่ภายใต้มหาวิทยาลัยมหิดล
> ## วิธีการร้องขอ
<div width="100%"><table width="100%">
  <tr><td><b>Path</b></td><td><b>/titan/masterData/v1/organization_mu</b></td></tr>
  <tr><td><b>Method</b></td><td><b>POST</b></td></tr>
</table></div>

> ## ตัวอย่างการร้องขอข้อมูล
<div width="100%"><table width="100%">
  <tr><td bgcolor="red"><b>Path</b></td><td>/titan/masterData/v1/organization_mu</td></tr>
  <tr><td><b>Method</b></td><td>POST</td></tr>
  <tr><td><b>Query setting</b></td><td>Body: raw, Type: text</td></tr>
  <tr>
    <td><b>Query data</b></td>
    <td><div style="font-size: 16px">
    </td>
  </tr>
  <tr>
    <td><b>Return data</b></td>
    <td>
<div><pre><code>
{     
    "​<strong>processId</strong>​": "9f3ccf80-xxxx-xxxx-xxxx-d79dac075cb2",
    "<strong>​process</strong>​": "informationControl[personal_leave]",
    "​<strong>status​</strong>​": true,
    "​<strong>message</strong>​​": null,
    "​<strong>exception​</strong>​": null,
    "<strong>​content​</strong>​": {
        "leaves": [
           {
                "startDate": "2017-05-14",
                "endDate": "2017-06-02",
                "acquireOn": "2017-05-14",
                "leaveType": "ดูงานต่างประเทศ"
            },
            {
                "startDate": "2016-04-02",
                "endDate": "2016-04-29",
                "acquireOn": "2016-04-02",
                "leaveType": "ดูงานต่างประเทศ"
            },
            {
                "startDate": "2014-10-30",
                "endDate": "2014-11-28",
                "acquireOn": "2014-10-31",
                "leaveType": "ลาศึกษาต่างประเทศ"
            },
            {
                "startDate": "2014-04-01",
                "endDate": "2014-06-29",
                "acquireOn": "2014-04-01",
                "leaveType": "ลาศึกษาต่างประเทศ"
            },
            ...
        ]
    },
    "<strong>​​stepprocess</strong>​​": "",
    "<strong>​​processtime​</strong>​": {
        "Days": 0,
        "Hours": 0,
        "Minutes": 0,
        "Seconds": 0,
        "Milliseconds": 822
    }
}
</code></pre></div>
    </td>
    </td>
  </tr>
</table></div>
