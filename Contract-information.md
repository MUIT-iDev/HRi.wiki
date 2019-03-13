# Contract Data: ข้อมูลสัญญาของบุคลากร
ข้อมูลสัญญาของบุคลากร ซึ่งประกอบไปด้วย
- ช่วงวันที่
- ประเภทของสัญญา
- วันที่สิ้นสุดสัญญา
- ระยะเวลาทดลองงาน

โครงสร้างสำหรับการดึงข้อมูล contract จะประกอบไปด้วย ประเภทของข้อมูลที่ต้องการ ส่วนของการส่งพารามิเตอร์ personalId ที่เป็นค่า HRi ID ของบุคลากร และฟิลด์ข้อมูลต่างๆ ที่ต้องการ โดยใช้เทคโนโลยี GraphQL ซึ่งผู้ใช้สามารถเลือกได้ว่าต้องการข้อมูลฟิลด์ใดบ้าง โดยมีรายละเอียดดังนี้

| Name | Description |
| --- | --- |
| startDate| วันที่เริ่มต้น |
| endDate|วันที่สิ้นสุด |
| contractType| ประเภทสัญญา |
| validUntil| วันที่สิ้นสุดสัญญา |
| probationaryPeriod| ระยะเวลาทดลองงาน |
| probationaryPeriodUnit| หน่วยเวลาการทดลองงาน |
| probationaryPeriodDate| วันที่สิ้นสุดทดลองงาน |
<hr />

> # Contract information API<br />
#### API ที่แสดงรายละเอียดสัญญาของบุคลากร ตามฟิลด์ข้อมูลที่ผู้ใช้ร้องขอ ด้วย HRi ID ของบุคลากร
> ## วิธีการร้องขอ
<div width="100%"><table width="100%">
  <tr><td><b>Path</b></td><td><b>/titan/information/v1/personal_contract</b></td></tr>
  <tr><td><b>Method</b></td><td><b>POST</b></td></tr>
  <tr><td><b>Query setting</b></td><td><b>Body: raw, Type: text</b></td></tr>
  <tr>
    <td><b>Query data</b></td>
    <td><div style="font-size: 16px">
<pre><code><strong><i>contracts</i>(personalId: "​</strong>personal_HRi_id​<strong>") {</strong> 
        startDate
	endDate
	contractType
	validUntil
	probationaryPeriod
	probationaryPeriodUnit
	probationaryPeriodDate
<strong>}</strong></code></pre></div>
    </td>
  </tr>
</table></div>

> ## ตัวอย่างการร้องขอข้อมูล
<div width="100%"><table width="100%">
  <tr><td bgcolor="red"><b>Path</b></td><td>/titan/information/v1/personal_contract
</td></tr>
  <tr><td><b>Method</b></td><td>POST</td></tr>
  <tr><td><b>Query setting</b></td><td>Body: raw, Type: text</td></tr>
  <tr>
    <td><b>Query data</b></td>
    <td><div style="font-size: 16px">
<pre>contracts(personalId: "​2exxxxxyieo0bxxxxx") { 
        startDate
	endDate
	contractType
	validUntil
	probationaryPeriod
	probationaryPeriodUnit
	probationaryPeriodDate
}</code></pre></div>
    </td>
  </tr>
  <tr>
    <td><b>Return data</b></td>
    <td>
<div><pre><code>
{     
    "​<strong>processId</strong>​": "ab13a4db-xxxx-xxxx-xxxx-9448ee2cc39e",
    "<strong>​process</strong>​": "informationControl[personal_contract]",
    "​<strong>status​</strong>​": true,
    "​<strong>message</strong>​​": null,
    "​<strong>exception​</strong>​": null,
    "<strong>​content​</strong>​": {
           "contracts": [
            {
                "startDate": "2017-10-01",
                "endDate": "9999-12-31",
                "contractType": "ประจำ",
                "validUntil": "2019-09-30",
                "probationaryPeriod": 0,
                "probationaryPeriodUnit": "",
                "probationaryPeriodDate": ""
            },
            {
                "startDate": "2013-12-06",
                "endDate": "9999-12-31",
                "contractType": "ชั่วคราว",
                "validUntil": "2015-09-30",
                "probationaryPeriod": 3,
                "probationaryPeriodUnit": "Months",
                "probationaryPeriodDate": ""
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
        "Milliseconds": 979
    }
}
</code></pre></div>
    </td>
    </td>
  </tr>
</table></div>