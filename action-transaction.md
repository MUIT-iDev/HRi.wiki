# Action Data: ข้อมูลเหตุการณ์บุคลากร

ข้อมูลเหตุการณ์ของบุคลากร ซึ่งประกอบไปด้วย
 - ช่วงวันที่
 - ประเภทของเหตุการณ์

โครงสร้างสำหรับการดึงข้อมูล action จะประกอบไปด้วย ประเภทของข้อมูลที่ต้องการ ส่วนของการส่งพารามิเตอร์ personalId ที่เป็นค่า HRi ID ของบุคลากร และฟิลด์ข้อมูลต่างๆ ที่ต้องการ โดยใช้เทคโนโลยี GraphQL ซึ่งผู้ใช้สามารถเลือกได้ว่าต้องการข้อมูลฟิลด์ใดบ้าง โดยมีรายละเอียดดังนี้

| Name | Description |
| --- | --- |
| startDate | วันที่เริ่มต้น |
| endDate | วันที่สิ้นสุด |
| actionType | ประเภทของเหตุการณ์ |
| actionSubType | ประเภทย่อยของเหตุการณ์ |
<hr />

> # action transaction API<br />
#### API ที่แสดงรายละเอียดเหตุการณ์ของบุคลากร ตามฟิลด์ข้อมูลที่ผู้ใช้ร้องขอ ด้วย HRi ID ของบุคลากร
> ## วิธีการร้องขอ
<div width="100%"><table width="100%">
  <tr><td><b>Path</b></td><td><b>/titan/information/v1/personal_action</b></td></tr>
  <tr><td><b>Method</b></td><td><b>POST</b></td></tr>
  <tr><td><b>Query setting</b></td><td><b>Body: raw, Type: text</b></td></tr>
  <tr>
    <td><b>Query data</b></td>
    <td><div style="font-size: 16px">
<pre><code><strong><i>actions</i>(personalId: "​</strong>personal_HRi_id​<strong>") {</strong> 
        startDate
	endDate
	actionType
	actionSubType
<strong>}</strong></code></pre></div>
    </td>
  </tr>
</table></div>

> ## ตัวอย่างการร้องขอข้อมูล
<div width="100%"><table width="100%">
  <tr><td bgcolor="red"><b>Path</b></td><td>/titan/information/v1/personal_action</td></tr>
  <tr><td><b>Method</b></td><td>POST</td></tr>
  <tr><td><b>Query setting</b></td><td>Body: raw, Type: text</td></tr>
  <tr>
    <td><b>Query data</b></td>
    <td><div style="font-size: 16px">
<pre>actions(personalId: "​2exxxxxyieo0bxxxxx") { 
        startDate
	endDate
	actionType
	actionSubType
}</code></pre></div>
    </td>
  </tr>
  <tr>
    <td><b>Return data</b></td>
    <td>
<div><pre><code>
{     
    "​<strong>processId</strong>​": "464526b7-xxxx-xxxx-xxxx-f36e26c1f47a",
    "<strong>​process</strong>​": "actionControl[personal_action]",
    "​<strong>status​</strong>​": true,
    "​<strong>message</strong>​​": null,
    "​<strong>exception​</strong>​": null,
    "<strong>​content​</strong>​": {
       "actions": [
            {
                "startDate": "2015-10-01",
                "endDate": "2016-09-30",
                "actionType": "เลื่อนเงินเดือน/ค่าจ้างประจำปี",
                "actionSubType": "กรณีปกติ"
            },
            {
                "startDate": "2014-10-01",
                "endDate": "2015-03-18",
                "actionType": "จ้างต่อ",
                "actionSubType": "ครบสัญญาจ้าง"
            },
            {
                "startDate": "2013-01-01",
                "endDate": "2013-09-30",
                "actionType": "แต่งตั้ง (บริหาร/วิชาการ/ชนก.)",
                "actionSubType": "ผู้บริหารระดับต้น"
            },
            {
                "startDate": "2012-01-01",
                "endDate": "2012-09-30",
                "actionType": "ปรับบัญชีเงินเดือน/ค่าจ้าง",
                "actionSubType": "ปรับตามมติ สภามหาวิทยาลัย"
            },
            {
                "startDate": "2011-10-01",
                "endDate": "2011-12-31",
                "actionType": "เลื่อนเงินเดือน/ค่าจ้างประจำปี",
                "actionSubType": "กรณีปกติ"
            },
            {
                "startDate": "2010-09-01",
                "endDate": "2010-09-30",
                "actionType": "โอนข้อมูลเข้าระบบ",
                "actionSubType": null
            },
            {
                "startDate": "1999-12-22",
                "endDate": "2010-08-31",
                "actionType": "บรรจุและแต่งตั้ง",
                "actionSubType": "บรรจุใหม่"
            }
        ]
    },
    "<strong>​​stepprocess</strong>​​": "",
    "<strong>​​processtime​</strong>​": {
        "Days": 0,
        "Hours": 0,
        "Minutes": 0,
        "Seconds": 1,
        "Milliseconds": 259
    }
}
</code></pre></div>
    </td>
    </td>
  </tr>
</table></div>