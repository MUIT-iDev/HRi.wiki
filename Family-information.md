# Family Data: ข้อมูลครอบครัวของบุคลากร

ข้อมูลครอบครัวของบุคลากร ซึ่งประกอบไปด้วย
- ประเภทของสมาชิกในครอบครัว
- ชื่อ-สกุล
- วันเกิด
- เชื้อชาติ
- อาชีพ

โครงสร้างสำหรับการดึงข้อมูล family จะประกอบไปด้วย ประเภทของข้อมูลที่ต้องการ ส่วนของการส่งพารามิเตอร์ personalId ที่เป็นค่า HRi ID ของบุคลากร และฟิลด์ข้อมูลต่างๆ ที่ต้องการ โดยใช้เทคโนโลยี GraphQL ซึ่งผู้ใช้สามารถเลือกได้ว่าต้องการข้อมูลฟิลด์ใดบ้าง โดยมีรายละเอียดดังนี้


| Name | Description |
| --- | --- |
| familyType|  |
| title| |
| firthName| |
| lastName| |
| birthDate| |
| birthCountry| |
| birthPlace| |
| nationality| |
| nationalitySecond| |
| nationalityThird| |
| employer| |
| jobTitle| |
<hr />

> # Family information API<br />
#### API ที่แสดงรายละเอียดครอบครัวของบุคลากร ตามฟิลด์ข้อมูลที่ผู้ใช้ร้องขอ ด้วย HRi ID ของบุคลากร
> ## วิธีการร้องขอ
<div width="100%"><table width="100%">
  <tr><td><b>Path</b></td><td><b>/titan/information/v1/personal_family</b></td></tr>
  <tr><td><b>Method</b></td><td><b>POST</b></td></tr>
  <tr><td><b>Query setting</b></td><td><b>Body: raw, Type: text</b></td></tr>
  <tr>
    <td><b>Query data</b></td>
    <td><div style="font-size: 16px">
<pre><code><strong><i>families</i>(personalId: "​</strong>personal_HRi_id​<strong>") {</strong> 
        familyType
	title
	firthName
	lastName
	birthDate
	birthCountry
	birthPlace
	nationality
	nationalitySecond
	nationalityThird
	employer
	jobTitle
<strong>}</strong></code></pre></div>
    </td>
  </tr>
</table></div>

> ## ตัวอย่างการร้องขอข้อมูล
<div width="100%"><table width="100%">
  <tr><td bgcolor="red"><b>Path</b></td><td>/titan/information/v1/personal_family
</td></tr>
  <tr><td><b>Method</b></td><td>POST</td></tr>
  <tr><td><b>Query setting</b></td><td>Body: raw, Type: text</td></tr>
  <tr>
    <td><b>Query data</b></td>
    <td><div style="font-size: 16px">
<pre>families(personalId: "​2exxxxxyieo0bxxxxx") { 
        familyType
	title
	firthName
	lastName
	birthDate
	birthCountry
	birthPlace
	nationality
	nationalitySecond
	nationalityThird
	employer
	jobTitle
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