# Leave Data: ข้อมูลการลา

ข้อมูลการลาของบุคลากร ซึ่งประกอบไปด้วย
ประเภทของการลา
ช่วงวันที่ที่ลา
วันที่มีผล
โครงสร้างสำหรับการดึงข้อมูล leave จะประกอบไปด้วย ส่วนของการส่งพารามิเตอร์ personalId ที่เป็นค่า HRi ID ของบุคลากร และฟิลด์ข้อมูลต่างๆ ที่ต้องการ โดยใช้เทคโนโลยี GraphQL ซึ่งผู้ใช้สามารถเลือกได้ว่าต้องการข้อมูลฟิลด์ใดบ้าง โดยมีรายละเอียดดังนี้


| Name | Description |
| --- | --- |
| startDate | วันที่เริ่มต้นลา |
| endDate | วันที่สิ้นสุดการลา |
| acquireOn | วันที่มีผล |
| leaveType | ประเภทของการลา |

<hr />

> # 4.1 leave transaction API<br />
#### API ที่แสดงรายละเอียดการลา ตามฟิลด์ข้อมูลที่ผู้ใช้ร้องขอ ด้วย HRi ID ของบุคลากร
> ## วิธีการร้องขอ
<div width="100%"><table width="100%">
  <tr><td><b>Path</b></td><td><b>/titan/information/v1/personal_leave</b></td></tr>
  <tr><td><b>Method</b></td><td><b>POST</b></td></tr>
  <tr><td><b>Query setting</b></td><td><b>Body: raw, Type: text</b></td></tr>
  <tr>
    <td><b>Query data</b></td>
    <td><div style="font-size: 16px">
<pre><code><strong><i>leaves</i>(personalId: "​</strong>personal_HRi_id​<strong>") {</strong> 
        startDate
	endDate
	acquireOn
	leaveType
    } 
<strong>}</strong></code></pre></div>
    </td>
  </tr>
</table></div>

> ## ตัวอย่างการร้องขอข้อมูล
<div width="100%"><table width="100%">
  <tr><td bgcolor="red"><b>Path</b></td><td>/titan/information/v1/personal_leave</td></tr>
  <tr><td><b>Method</b></td><td>POST</td></tr>
  <tr><td><b>Query setting</b></td><td>Body: raw, Type: text</td></tr>
  <tr>
    <td><b>Query data</b></td>
    <td><div style="font-size: 16px">
<pre>personal(personalId: "​2exxxxxyieo0bxxxxx") { 
        startDate
	endDate
	acquireOn
	leaveType
    } 
}</code></pre></div>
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


   





