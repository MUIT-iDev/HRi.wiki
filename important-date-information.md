# Important Date Data: ข้อมูลวันที่สำคัญของบุคลากร
ข้อมูลวันที่สำคัญของบุคลากร ซึ่งประกอบไปด้วย
- วันที่
- ประเภทวันที่สำคัญ

โครงสร้างสำหรับการดึงข้อมูล important date จะประกอบไปด้วย ประเภทของข้อมูลที่ต้องการ ส่วนของการส่งพารามิเตอร์ personalId ที่เป็นค่า HRi ID ของบุคลากร และฟิลด์ข้อมูลต่างๆ ที่ต้องการ โดยใช้เทคโนโลยี GraphQL ซึ่งผู้ใช้สามารถเลือกได้ว่าต้องการข้อมูลฟิลด์ใดบ้าง โดยมีรายละเอียดดังนี้

| Name | Description |
| --- | --- |
| startDate| วันที่เริ่มต้น |
| endDate|วันที่สิ้นสุด |
| dateSpecificationType| |
| dateSpecificationContent| |
<hr />

> # important date information API<br />
#### API ที่แสดงรายละเอียดวันที่สำคัญของบุคลากร ตามฟิลด์ข้อมูลที่ผู้ใช้ร้องขอ ด้วย HRi ID ของบุคลากร
> ## วิธีการร้องขอ
<div width="100%"><table width="100%">
  <tr><td><b>Path</b></td><td><b>/titan/information/v1/personal_important_date</b></td></tr>
  <tr><td><b>Method</b></td><td><b>POST</b></td></tr>
  <tr><td><b>Query setting</b></td><td><b>Body: raw, Type: text</b></td></tr>
  <tr>
    <td><b>Query data</b></td>
    <td><div style="font-size: 16px">
<pre><code><strong><i>imptDates</i>(personalId: "​</strong>personal_HRi_id​<strong>") {</strong> 
        startDate
	endDate
	dateSpecificationType
	dateSpecificationContent
<strong>}</strong></code></pre></div>
    </td>
  </tr>
</table></div>

> ## ตัวอย่างการร้องขอข้อมูล
<div width="100%"><table width="100%">
  <tr><td bgcolor="red"><b>Path</b></td><td>/titan/information/v1/personal_important_date

</td></tr>
  <tr><td><b>Method</b></td><td>POST</td></tr>
  <tr><td><b>Query setting</b></td><td>Body: raw, Type: text</td></tr>
  <tr>
    <td><b>Query data</b></td>
    <td><div style="font-size: 16px">
<pre>imptDates(personalId: "​2exxxxxyieo0bxxxxx") { 
        startDate
	endDate
	dateSpecificationType
	dateSpecificationContent
}</code></pre></div>
    </td>
  </tr>
  <tr>
    <td><b>Return data</b></td>
    <td>
<div><pre><code>

</code></pre></div>
    </td>
    </td>
  </tr>
</table></div>